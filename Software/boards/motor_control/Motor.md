# Communication Protocol

`CANopen` is a more sophisticated communication protocol based on CAN

This article covers the features of the protocol that we use. If you want to learn more about the protocol:
* [Get CiA 301 from the entire specification](https://www.can-cia.org/can-knowledge/canopen)

In a CANopen system, a CAN node is a device that is connected to the CAN bus

On a CAN bus, if a node sends a frame, all other nodes will receive it, and the frame is consisted of a CAN ID (either 11-bit or 29-bit) and data up to 8 bytes

There are several different types of messages:

## NMT messages
A master device (in this case, our motor control board) will send NMT frames to the slave device (in this case, our motor controller) to change the state of the device based on the CANopen protocol

```mermaid
flowchart TD
  reset["Power-On Reset"]
  initialization["Initialization"]
  preop["Pre-operational"]
  op["Operational"]
  stopped["Stopped"]

  reset-->initialization-->preop<-->op
  preop<-->stopped<-->op
```

When a node has entered Pre-operational state, we can configure it using SDO messages.

When a node has entered Operational state, we can get updates from it using PDO messages.

## Endianness
There isn't a single endianness that all the data follows, it is up to the device's specification.
However, all the CANopen data is in little endian.

We know that data is perceived as bytes, but when we store an integer that's larger than 127 as bytes, we need 2 bytes.

For example: 0xAABB

Big endian stores it as `[0xAA, 0xBB]`, and small endian stores it as `[0xBB, 0xAA]`

You may also see the term *MSB* and *LSB*, they mean *Most Significant Byte* and *Least Significant Byte*. Here, *significant* means higher bits, so in the example of 0xAABB, the MSB is 0xAA, and the LSB is 0xBB

#### When we can use the messages
We can use NMT in Stopped, Pre-Operational, and Operational, SDO in Pre-Operational and Operational, and PDO in Operational

Embassy-rs's CAN interface is pretty easy to you, and you just need to give it an ID and data bytes to construct a full can frame. Embassy-rs sets other fields for you

Structure of an NMT message
|CAN ID, Standard, 11-bit|`Data[0]`|`Data[1]`|
|-|-|-|
|0x000|see below|addressed node|

Possible commands:
    - 0x01: Enter Operational
    - 0x02: Enter Stop
    - 0x80: Enter Pre-operational
    - 0x81: Reset node
    - 0x82: Reset communication

The addressed node byte will contain the ID of the node. The motor control board assume 0x01.

## SDO messages

SDO follows a client server model, where the server is the slave device (the motor controller), and the client is the master device (our STM board).

### Terminology
* Upload: from the slave to master
* Download: from the master to slave

### Expedited SDO

Request CAN ID is 0x600 + Node ID
Response CAN ID is 0x580 + NODE ID

Each node has an **Object Dictionary** (OD), and its objects in the dictionary can be indexed by an OD Index and OD Sub Index

|name|Direction|CAN ID, Standard, 11-bit|`Data[0]`|`Data[1]`|`Data[2]`|`Data[3]`|`Data[4]` - `Data[7]`|
|-|-|-|-|-|-|-|-|
|Read request|From master to slave|0x600 + Node ID|0x40 for Read Dictionary Object|OD Index LSB|OD Index MSB|OD Sub Index|Data|
|Read response|From slave to master|0x580 + Node ID|Slave to master read response command, see below|OD Index LSB|OD Index MSB|OD Sub Index|Data|
|Write request|From master to slave|0x600 + Node ID|Master to slave write request command, see below|OD Index LSB|OD Index MSB|OD Sub Index|Data|
|Write response|From slave to master|0x580 + Node ID|0x60 for Response|OD Index MSB|OD Index LSB|OD Sub Index|Data|


**Slave to master read response command**:
* 0x43: expedited, 4 bytes sent
* 0x47: expedited, 3 bytes sent
* 0x4B: expedited, 2 bytes sent
* 0x4F: expedited, 1 byte sent

**Master to slave write request command**:
* 0x23: expedited, 4 bytes sent
* 0x27: expedited, 3 bytes sent
* 0x2B: expedited, 2 bytes sent
* 0x2F: expedited, 1 byte sent

### Big data 

An OD entry can be larger than 4 bytes, and that's why SDO is a bit more complicated than described above.

We will probably not use it, but we would want to try to get the EDS file from the device, which is very large.

Both upload and download contain 2 phases: initiate and segments

#### Upload Initiate

The client will send a message like so:
|bit 7..5| bit 4..0|byte 1 - byte 2|byte 3|byte 4 - 7|
|-|-|-|-|-|
|0x2|not used|OD index (lil endian)|OD sub-index|reserved|

The server will respond with:
|bit 7..5|bit 4|bit 3-2|bit1|bit0|byte 1 - byte 2|byte 3|byte 4 - 7|
|-|-|-|-|-|-|-|-|
|0x2|not used|n|e|s|OD index (lil endian)|OD sub-index|data|

* n: Only valid if e = 1 and s = 1, otherwise 0. If valid it indicates the number of bytes in d that do not
contain data. Bytes [8-n, 7] do not contain segment data.
* e: transfer type: 0 means normal transfer, and 1 means expedited transfer
* s: 0 means data size is not indicated, and 1 means data size is indicated
* d: 

|case|value|
|-|-|
|e=0, s=0|d is reserved|
|e=0, s=1|d contains the number of bytes to be uploaded. byte 4 is the LSB, and byte 7 is the MSB|
|e=1, s=1|d contains the data of length 4-n to be uploaded, the encoding is variable specific|
|e=1, s=0|d contains unspecified number of bytes to be uploaded|

This means that if the data doesn't need block upload, it won't do block upload.

#### Upload Segment

The client will send a message like so:
|bit 7..5| bit 4|bit 3..0|byte 1 - 7|
|-|-|-|-|
|0x3|t|not used|reserved|
* t is the toggle bit. It should be alternating between 0 and 1 in every request. The first segment req will have t = 0

The server will respond with:
|bit 7..5|bit 4|bit 3-1|bit0|byte 1 - byte 2|byte 3|byte 4 - 7|
|-|-|-|-|-|-|-|
|0x0|t|n|c|OD index (lil endian)|OD sub-index|data|
* t: toggle bit. It should be the same as the request's t
* n: indicates the number of bytes in seg-data that do not contain segment data. Bytes [8-n, 7] do not contain segment data. If n = 0 bytes 1 to 7 shall contain segment data.
* c: 0 if there are more segments, 1 if there are not

You have probably realized that the commands in the simple upload and download sections are the hex representation of the actual SDO protocol commands 

We will try to get the drive's EDS file from 0x1021

#### Download Initiate & Segment

We won't use this.

### Block Upload and Download

Some devices support this. This is a more reliable way to actually transmit large data as it contains a CRC16 of the data at the end.

We won't use this.

### SDO Abort

Either client or server can abort at any time, the abort is unconfirmed, and it carries the multiplexer and a reason code.

Structure
|bit 7..5|bit 4..0|byte 1-3|byte 4-7|
|-|-|-|-|
|cs|x|m|d|

* cs: 4
* x: not used
* m: OD index, little endian + OD sub index
* d: abort code

#### Abort codes:

|Code|Description|
|-|-|
|0503 0000h |Toggle bit not alternated.|
|0504 0000h |SDO protocol timed out.|
|0504 0001h |Client/server command specifier not valid or unknown.|
|0504 0002h |Invalid block size (block mode only).|
|0504 0003h |Invalid sequence number (block mode only).|
|0504 0004h |CRC error (block mode only).|
|0504 0005h |Out of memory.|
|0601 0000h |Unsupported access to an object.|
|0601 0001h |Attempt to read a write only object.|
|0601 0002h |Attempt to write a read only object.|
|0602 0000h |Object does not exist in the object dictionary.|
|0604 0041h |Object cannot be mapped to the PDO.|
|0604 0042h |The number and length of the objects to be mapped would exceed PDO length.|
|0604 0043h |General parameter incompatibility reason.|
|0604 0047h |General internal incompatibility in the device.|
|0606 0000h |Access failed due to an hardware error.|
|0607 0010h |Data type does not match, length of service parameter does not match|
|0607 0012h |Data type does not match, length of service parameter too high|
|0607 0013h |Data type does not match, length of service parameter too low|
|0609 0011h |Sub-index does not exist.|
|0609 0030h |Invalid value for parameter (download only).|
|0609 0031h |Value of parameter written too high (download only).|
|0609 0032h |Value of parameter written too low (download only).|
|0609 0036h |Maximum value is less than minimum value.|
|060A 0023h |Resource not available: SDO connection|
|0800 0000h |General error|
|0800 0020h |Data cannot be transferred or stored to the application.|
|0800 0021h |Data cannot be transferred or stored to the application because of local control.|
|0800 0022h |Data cannot be transferred or stored to the application because of the present|
|device state|.|
|0800 0023h |Object dictionary dynamic generation fails or no object dictionary is present (e.g.|
|object dictionary |is generated from file and generation fails because of an file error).|
|0800 0024h |No data available|

## PDO messages

PDO follows a pubsub model. The slave device (the motor controller) has an receiver(also called consumer, rx, and in this case it will be named as RPDO) and sender(also called producer, tx, and in this case it will be named as TPDO)

When the slave device publishes via its TPDO, it will send a CAN frame like so:
|CAN ID|`Data[0]`-`Data[7]`|
|-|-|
|0x180/0x280/0x380/0x480 + Node ID|data|

When the master device publishes via its TPDO, it will send a CAN frame like so:
|CAN ID|`Data[0]`-`Data[7]`|
|-|-|
|0x200/0x300/0x400/0x500 + Node ID|data|


There are 4 default TPDO and 4 RPDO channels with the above IDs

The slave device will listen on its RPDOs for incoming data to update its corresponding ODs

### PDO Configuration
You have probably realized that PDO messages have nothing to identify the content of the messages, this is why you need to use SDO's to configure it

### TPDO Configuration

Every object in OD from OD Index 0x1800 to 0x19FF (inclusive) configures its corresponding TPDO communication parameter.

Every object in OD from OD Index 0x1A00 to 0x1BFF (inclusive) configures its corresponding TPDO content in the can frame.

A slave device will support at least 4 of them (0x1800 - 0x1803 & 0x1A00 - 0x1A03)

#### TPDO Comm Parameter

At 0x1800-0x19FF:
* sub index 0x00 states how many entries there are, it's at least 0x02:
* sub index 0x01 states the CAN ID of the PDO:

|31|30|29|28-11|10-0|
|-|-|-|-|-|
|valid|RTR|frame|29-bit CAN ID upper|11-bit CAN ID / 29-bit CAN-ID lower|

|bit|value|description|
|-|-|-|
|valid|0x01/0x00|0x01 to enable this PDO|
|RTR|0x01/0x00|0x01 to allow RTR|
|frame|0x01/0x00|0x01 to enable 29-bit CAN ID|

RTR (Remotely Requested): We are not using this, but in the CAN header, there is an RTR bit. You would send an empty frame with the same CAN id with RTR set, and the slave device will give you back the frame with the data

Note that for 0x1800, 0x1801, 0x1802, and 0x1803, the CAN ID is 0x180, 0x280, 0x380, and 0x480 plus Node ID by default
* sub index 0x02 configures how the messages are sent:
There are 2 ways:
1. synchronous: The master device will periodically send SYNC messages, and the slave will send those PDO's after receiving the SYNC message

2. event-driven: The slave device will send the PDO if an internal event fires

|value|description|
|-|-|
|0x00|sync, acyclic, will send within a SYNC time frame if an internal event fires|
|0x01|sync, every SYNC message|
|0x02|sync, every 2 SYNC messages|
|0x03|sync, every 3 SYNC messages|
|...|sync, every ... SYNC messages|
|0xF0|sync, every 0xF0 SYNC messages|
|0xFC|RTR-only, sync|
|0xFD|RTR-only, event-driven|
|0xFE|event-driven, manufacture specific|
|0xFF|event-driven, manufacture specific|
* sub index 0x03 defines the minimum interval for PDO transmission if the value at 0x02 is 0xFE or 0xFF. The value is a multiple of 100 μs.
* sub index 0x04 is reserved
* sub index 0x05 defines the maximum interval for PDO transmission if the value at 0x02 is 0xFE or 0xFF. The value is a multiple of 1ms.
* sub index 0x06 defines the start value of SYNC counter if the value at 0x02 is 0x2 - 0xF0. It doesn't matter when the value at 0x02 is 0x01, and it is disabled when set to 0x00

#### TPDO Mapping Parameter (configure data content)

The object at 0x1AXX contains 65 objects indexed by a Sub-OD-ID 0x00-0x40:

Sub-OD-ID 0 just contains the number of entries

SUB-OD-ID 0x01-0x40 contain this number that is OD Index, OD Sub Index, and Size compressed together:

In C you would want to do this:
```C
uint16_t od_idx; // OD Index
uint8_t od_sub_idx; // OD Sub Index
uint8_t size; // Size in bits

/*
    Some code...
*/

uint32_t data = (((uint32_t)od_idx) << 16) | (((uint32_t)od_sub_idx) << 8) | size;
```
Or in a table:

|byte 0|byte1|byte 2|byte 3|
|-|-|-|-|
|MSB of the OD ID of the object|LSB of the OD index of the object|The sub OD ID of the object|Data size in bits|

In the most cursed situation we can see 64 1-bit objects being compressed in a single TPDO payload :)

The CAN Frame being sent will just have all the data compressed together from the uppermost bit to the lower bits, which means that when we configure it, we need to keep track of the structure

For example, say I have configured 0x1A00 to have:
|OD ID|OD SUB ID|Name|value|meaning|
|-|-|-|-|-|
|0x1A00|0x00|entry count|4|size of 4|
|0x1A00|0x01|first entry|`0x20260108`, OD IDX 0x2026, OD sub IDX 0x01, size in bits 0x08|controller temp|
|0x1A00|0x02|first entry|`0x20260208`, OD IDX 0x2026, OD sub IDX 0x02, size in bits 0x08|capacitor temp|
|0x1A00|0x03|first entry|`0x60790010`, OD IDX 0x2026, OD sub IDX 0x01, size in bits 0x10|DC link voltage|
|0x1A00|0x04|first entry|`0x606C0020`, OD IDX 0x2026, OD sub IDX 0x01, size in bits 0x20|RPM velocity|

The PDO Frame sent from the slave(controller)'s TPDO will be:
|CAN ID|DATA|
|-|-|
|180 + 1|`[0x18, 0x18, 0x2B, 0x01, 0x60, 0x01, 0x00, 0x00]`|

Interpretation:
* the first 0x18: the temperature
* the second 0x18: the temperature
* 0x2B, 0x01: little endian representaton of 0x012B, the DC Link voltage
* 0x60, 0x01, 0x00, 0x00: little endian representation of 0x0160, the RPM velocity

### RPDO Configuration
RPDO configuration is very similar to TPDO

Every object in OD from OD Index 0x1400 to 0x15FF (inclusive) configures its corresponding RPDO communication parameter.

Every object in OD from OD Index 0x1600 to 0x17FF (inclusive) configures its corresponding RPDO content in the can frame.

#### RPDO Comm Parameter

* Sub index 0x01 does not care about the RTR bit
* Sub index 0x02 has a different definition for synchronous and event-driven:
synchronous: The received values will take into effect after the next SYNC message

event-driven: The received values will take into effect immediately

Also, any value between 0x00 - 0xF0 means synchronous, and 0xFE & 0xFF are event-driven (manufacturer-specific) and event-driven (device profile and application profile specific), accordingly
* Sub index 0x03 is the same, but the use of it is device specific
* Sub index 0x05 is the same, but the use of it is device specific
* Sub index 0x06 is not used

#### RPDO Mapping Parameter (configure data content)

Same as TPDO

### SYNC

It's pubsub, and master devices will publish to slave devices

frame:
|CAN ID|Data|
|-|-|
|0x80 by default|1 byte number|

To get the CAN ID, read 0x1005

## Device State Machine

Yes, there is another state machine within the NMT state `Operational`

* OD 0x6041 is the status word to read the current state
* OD 0x6040 is the control word to send commands

The state machine:
![The state machine](https://github.com/Hyp-ed/hyped-2027/blob/main/assets/MotorStateMachine.png)

The status:
![The status](https://github.com/Hyp-ed/hyped-2027/blob/main/assets/MotorStatus.png)

Transition and change state:
![transition](https://github.com/Hyp-ed/hyped-2027/blob/main/assets/MotorTransitions.png)
![transition & commands](https://github.com/Hyp-ed/hyped-2027/blob/main/assets/MotorTransitionsNCommands.png)

## The code

The motor uses `CANopen` for communication. Here are the messages:
```rust
/// Basic structure for a CanOpen Message
#[derive(Debug, PartialEq, Clone)]
pub struct CanOpenMessage {
    pub id: u32,
    pub index: u16,
    pub sub_index: u8,
    pub command: u8,
    pub data: u32,
}

// SDO configuration messages
pub mod config_messages {
    use super::CanOpenMessage;

    pub const TEST_STEPPER_FREQUENCY: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2040,
        sub_index: 0x04,
        data: 0x00000014, // Data will be overwritten at runtime depending on the frequency desired
    };

    pub const TEST_STEPPER_ENABLE: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2F,
        index: 0x2040,
        sub_index: 0x09,
        data: 0x00000001,
    };

    pub const RESET_TEST_MODE_COMMAND: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2031,
        sub_index: 0x00,
        data: 0x00000000,
    };

    pub const TEST_MODE_COMMAND: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2031,
        sub_index: 0x00,
        data: 0x00000000, // Data will be overwritten at runtime depending on the test mode command desired
    };

    pub const SET_MAX_CURRENT: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x23,
        index: 0x2050,
        sub_index: 0x00,
        data: 0x00005208,
    };

    pub const SECONDARY_CURRENT_PROTECTION: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x23,
        index: 0x2051,
        sub_index: 0x00,
        data: 0x000186A0,
    };

    pub const MOTOR_RATED_CURRENT: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x23,
        index: 0x6075,
        sub_index: 0x00,
        data: 0x00004E20,
    };

    pub const OVERVOLTAGE_LIMIT: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2054,
        sub_index: 0x00,
        data: 0x000001A4,
    };

    pub const MODES_OF_OPERATION: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2F,
        index: 0x6060,
        sub_index: 0x00,
        data: 0x000000FD,
    };

    pub const SENSOR_TYPE: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2F,
        index: 0x2057,
        sub_index: 0x01,
        data: 0x00000000,
    };

    pub const UNDERVOLTAGE_LIMIT: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2055,
        sub_index: 0x01,
        data: 0x0000001E,
    };
}

// NMT Messages
pub mod messages {
    use super::CanOpenMessage;

    pub const ENTER_STOP_STATE: CanOpenMessage = CanOpenMessage {
        id: 0x000,
        command: 0x02,
        index: 0x0000,
        sub_index: 0x00,
        data: 0x00000000,
    };

    pub const ENTER_PREOPERATIONAL_STATE: CanOpenMessage = CanOpenMessage {
        id: 0x000,
        command: 0x80,
        index: 0x0000,
        sub_index: 0x00,
        data: 0x00000000,
    };

    pub const RESET_NODE: CanOpenMessage = CanOpenMessage {
        id: 0x000,
        command: 0x81,
        index: 0x0000,
        sub_index: 0x00,
        data: 0x00000000,
    };

    pub const ENTER_OPERATIONAL_STATE: CanOpenMessage = CanOpenMessage {
        id: 0x000,
        command: 0x01,
        index: 0x0000,
        sub_index: 0x00,
        data: 0x00000000,
    };

    // Data will be overwritten at runtime depending on the frequency desired
    pub const SET_FREQUENCY: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x2040,
        sub_index: 0x04,
        data: 0x00000000,
    };

    pub const SHUTDOWN: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x6040,
        sub_index: 0x00,
        data: 0x00000006,
    };

    pub const SWITCH_ON: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x6040,
        sub_index: 0x00,
        data: 0x00000007,
    };

    pub const START_DRIVE: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x6040,
        sub_index: 0x00,
        data: 0x0000000F,
    };

    pub const QUICK_STOP: CanOpenMessage = CanOpenMessage {
        id: 0x601,
        command: 0x2B,
        index: 0x6040,
        sub_index: 0x00,
        data: 0x00000002,
    };
}
```
