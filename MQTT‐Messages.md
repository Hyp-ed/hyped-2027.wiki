# What the base station needs

We need to display the status of:

**In terms of readings:**

- 2 pressure sensors: currently on the [Pneumatics Board](Pneumatics-Board)
- 16 temperature sensors via a mux: currently not on any board
- BMS: currently not on any board
- IMD: currently on the [Telemetry Board](Telemetry-Board)
- HVAL Status: currently not on anywhere
- Motor controller command: currently on the [Motor Control Board](Motor-Control-Board)

**In terms of the state machine:**

- The pod's current state
- If the pod is ready to transition into the next state

**Faults:**

- Sensor reading bound check failure

**Logs & Warnings:**

- A list of bytes rather than string because defmt encodes them to save space

# Async API

All the stuff is documented with [Async API](https://www.asyncapi.com) and JSON Schemas
[Typify](https://docs.rs/typify/latest/typify/) is able to generate rust code from JSON Schema.

You should be able to find them under /config/mqtt/

An MQTT message has a topic and payload

# CBOR

We are using CBOR for the payload of an MQTT message.

This is the [documentation](https://www.rfc-editor.org/rfc/rfc8949.html) on how data is stored in there.

You shouldn't worry too much about it because we can use [Minicbor](https://docs.rs/minicbor/latest/minicbor/#derives) to serialize the structs

# proc-macro

Proc macro is when you write Rust code to generate more Rust code.

For how to write one, refer to lib/measurement_ids

You are able to run `cargo install cargo-expand` to install cargo expand, which expands the macro for you.

Run

```bash
cargo expand name::of::module
```

For example, from the root directory of the project

```bash
cd lib/core
cargo expand config
```

# Magic numbers

Each state and oeprator command have a number id, refer to the JSON Schemas
