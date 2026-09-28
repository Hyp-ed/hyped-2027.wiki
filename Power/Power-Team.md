# Power Team

> [!NOTE]
> Welcome to the Power Team. This page gives new members enough context, resources and guidance to start contributing with confidence.

---

## Welcome

The Power Team is responsible for supplying both low power (24 V, 12 V, 5 V and 3.3 V) and high power (up to 450 V) to the pod's electronics, propulsion and levitation systems. This involves monitoring safety parameters such as temperature and phase current, and designing battery management systems (BMS) and junction boxes with protection circuitry. The team also develops cooling systems for the junction boxes, propulsion system and other subsystems.

Our work is uniquely interdisciplinary, spanning electronics, electrical engineering, and mechanical fabrication.

What you will learn:

- Design PCBs in Altium
- Solder and test circuits
- Work safely with power systems
- Write technical documentation
- CAD design and 3D printing
- Laser cutting and drilling
- Safety practices (related to high voltages)

### Our Subteams

- **Power & Motor**: the low power side of things
- **High Power**: the high power side of things
- **Cooling**: the cooling system for junction boxes and other subsystems

### New Joiner Checklist

Please complete the following as soon as possible:

- [ ] Complete the Engineering Makerspace induction
- [ ] Pay your membership through [EUSA](https://www.eusa.ed.ac.uk/shop?activity_id=190)
- [ ] Join the team chat on Discord
- [ ] Get access to the [shared drive](https://drive.google.com/drive/folders/1MTiqPhV9bSbLo9la8MPcv4hPdzyeYp1b?usp=sharing)
- [ ] Read this wiki page
- [ ] Install Altium ([installation guide](https://drive.google.com/file/d/1lywEke8Ny9bdOO3_qo2u8sJfYbKRSxx6/view?usp=sharing))
- [ ] Install Fusion360 ([installation guide](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/How-to-download-Fusion-360.html))


---

## Getting Started
Don't worry if you've never encountered any of these topics before. Almost every member starts from scratch.

The goal isn't to become an expert overnight. Focus on learning the fundamentals while actively practicing.

---
### PCB Design

Throughout the year there will be different stages in the design process of the team, but generally:
1. **Research stage:** This involves looking into the design specifications, checking in on the needs of other teams, and finding and considering the different possible solutions.
2. **Initial circuit design:** Once research has concluded, we can start to look into how we can implement these solutions, with either block diagrams of the overall system, or low level electronic schematics.
3. **Initial testing:** Creating prototypes of each system on breadboards and ensuring that we achieve the expected outputs.
4. **PCB design:** This involves designing the printed circuit boards in Altium.
5. **PCB assembly:** Once the PCBs and necessary components have been ordered, the boards can be populated using both surface-mount (SMD) and through-hole (THT) soldering.
6. **PCB testing:** It is usual for PCBs to not be quite right on the first attempt, so further testing is required once the PCBs are fully populated, just to check that everything is in order.
7. **Integration:** This final stage involves making sure that the electronics works with all the other subsystems and everything works as expected, as well as final assembly of the pod.

For points 4–7, we use PCB design software. Altium is the team's standard tool. Follow the [installation guide](https://drive.google.com/file/d/1lywEke8Ny9bdOO3_qo2u8sJfYbKRSxx6/view?usp=sharing); a licence will be provided after you have officially joined the society.

---
### Datasheet Reading

Knowing how to read these documents is crucial as they provide all the information you need to choose and use components. This guide will go over the different sections found in datasheets and how to filter out the information that is useful for you.
[Datasheet Reading guide](https://docs.google.com/document/d/1HrwixkfUUVC0sUbFdbQJYQwlCbFc7MGsdAJYE7NnBzo/edit?usp=sharing)

---

### Breadboarding, Soldering, Testing
Breadboarding is a good way to do a quick test of a circuit without having to design and wait for a PCB to arrive. This guide gives a quick overview on how breadboards work and how to use them. [Breadboarding guide](https://docs.google.com/document/d/18WhKpqn4Jx8iXEO6C4MTY5yB3AhLtieh/edit?usp=sharing&ouid=103464801086760248270&rtpof=true&sd=true)


Soldering is how all PCBs are constructed. It is a method used to join the electronic components into the PCB by melting a filler metal, called solder, into the joint.


To test our circuits, we can utilize all the test equipment available in the lab. These consist of multimeters, oscilloscopes, power supplies, and function generators.

> [!IMPORTANT]
> Prioritise safety in the lab. When working with live components and hot soldering irons, strict adherence to all safety guidelines is mandatory.

---

### CAD

The power team will use Fusion360. A quick guide for the user interface for this specific software can be found [here](https://www.autodesk.com/learn/ondemand/curated/fusion-quick-start-guide).
A guide to get started with the 3D modeling can be found [here](https://www.autodesk.com/learn/ondemand/curated/get-started-with-modeling). While these guides focus on Fusion360 specific, the core design principles and parametric modeling features translate directly to other parametric CAD softwares (SolidWorks, Onshape, etc.) making it easier to adapt across different softwares.

General rules of thumb:

1. **Keep sketches simple.** One feature per sketch is often easier to modify and troubleshoot.
2. **Use mirrors and patterns wherever possible.** Good design automation saves significant time later.
3. **Build from large features to small.** Fillets and chamfers should usually be added last.
4. **Name parts and features clearly** so that other members can understand your work.
5. **Keep assemblies organised** using folders and subassemblies.
6. **Fully define sketches** wherever possible to avoid unexpected behaviour.

> [!IMPORTANT]
Every design must comply with the competition rules and regulations. A technically impressive design is still unusable if it does not meet the regulations.

---

### Laser Cutting and Drilling

Laser cutting is a manufacturing process that uses a focused, high-powered laser beam to melt, burn or vaporise material into clean shapes. This will be used to build our junction boxes so that we can customise their shape and size.

Drilling is a cutting process that uses a rotating or hammering tool to create a circular hole in solid materials. This will be used to create holes that cannot be created by the laser cutter.

The Engineering Makerspace will provide induction for laser cutting and drilling.

---

### Risk Assessment

Safety is everyone's responsibility. Before undertaking any potentially hazardous activity, especially when dealing with high voltage, you must complete an appropriate risk assessment.

A good risk assessment asks:

> What could go wrong, how serious would it be, and what can we do to prevent it?

#### Core Definitions

- **Hazard**: something with the potential to cause harm.
- **Risk**: the likelihood of harm occurring, combined with its severity.
- **Mitigation**: actions taken to reduce either the likelihood or the severity of harm.

> [!IMPORTANT]
> Risk assessments must be reviewed by everyone involved in the activity and updated regularly.


Ask the team lead for the current example risk assessment before starting hazardous work.

#### Safe System of Work (SSOW)

An SSOW describes how a task should be carried out safely, so that it is completed consistently every time.

Typical sections include:

- Pre-start checks
- Required PPE
- Step-by-step procedure
- Emergency actions
- Clean-up and disposal procedures

Ask the team lead for the current example SSOW before starting the task.

---

## Technical

### Power & Motor

In charge of the low power section.

#### Power Conversion Boards

The main requirements of the Low Power system is to supply 24V, 12V, 5V and 3.3V at 5A to the rest of the pod.
The system is powered by a single 22.2V 6S 5000mAh Lithium Polymer (LiPo) battery from overlander. The battery output is converted: stepped up to 24V and stepped down to 12V, 5V, and 3.3V for other electronic systems.

![Power conversion board: 22.2 V to 24 V](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/power-conversion-board-22.2v-to-24v.jpg)

![Power conversion board: 22.2 V to 12 V](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/power-conversion-board-22.2v-to-12v.jpg)

![Power conversion board: 22.2 V to 5 V](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/power-conversion-board-22.2v-to-5v.jpg)

![Power conversion board: 22.2 V to 3.3 V](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/power-conversion-board-22.2v-to-3.3v.jpg)

#### Temperature Sensors

The temperature monitoring system of low power includes 16 temperature sensor probes.

![Temperature sensor probe](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/temperature-sensor-probe.jpg)

To funnel the 16 temperature sensor probes into one Inter-Integrated Circuit (I2C) bus so that the data can be easily sent through one data cable to be processed, Temperature Sensor Mux (TSM) board is used.

![Temperature sensor multiplexer](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/temperature-sensor-multiplexer.jpg)

#### Battery Management System

Battery monitoring was previously handled by the TinyBMS s516 150A from ENEPAQ. However, following its damage, a newly designed custom BMS is required. This will provide over- and under-voltage protection, as well as undercurrent protection during discharging.


---

### High Power

In charge of the high power section. 

![High-power system overview](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/high-power-high-level-diagram.jpg)

Ideally, a high voltage battery is used. However, due to logistical constraints, a battery-free pod design is adopted since last year using a trackside power supply. This requires an external 450V DC power supply.

![Trackside power overview](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/trackside-overview.png)

#### Junction Boxes

Primary assemblies for the distribution of the high voltage system, containing the critical safety and control subsystems.

The front junction box enclosure is the central power routing hub with four 10A fuses bidirectionally connecting to the rear junction box laminated copper bus bars (positive/negative rails). The alternate terminals are terminated in the vertical and lateral suspension modules, offering galvanic isolation with the facility for rapid fault interruption. 

The rear/back junction box houses the lithium-ion battery pre-charge circuit. Along with the motor controller specific precharge circuit consisting of both a relay and a resistor, the Insulation Monitoring Device (IMD) is also protected here. The enclosure on this side duplicates the front's fused protective scheme-four 10A current-limit fuses ensure continuity on the rear bus bars and suspension modules-along with a backup 50A rated fuse to insulate the motor controller during brief loads surge. A DC-link capacitor is implemented between +/- busbars after the pre-charge circuit to directly affects how the whole HV system behaves over its voltage stability, ripple, current spikes, and EMI, as well as showcasing real circuit voltage that is vital for HVAL and relay control board to monitor the instantaneous circuit voltage. 

![Junction box schematic](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/junction-box-schematic.png)

![Second junction box schematic](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/junction-box-schematic-2.jpg)

#### Shut-down Circuit

The SDC provides supervisory control of the contactor and ensures complete system isolation in the event of a fault. The Insulation Monitoring Device (IMD), Emergency Braking System (EBS), emergency stop buttons, and interlock connectors are configured in series. Any detected fault or manual activation opens the SDC loop, immediately de-energising the contactor and isolating the high-voltage system.

A pre-charge sequence is implemented to limit inrush current during system energisation. Under the control board's control, the pre-charge relay closes prior to the main contactor, allowing the following DC-link capacitor to charge through a high-resistance path. When the system voltage reaches approximately 95% of nominal (~427 V), the control board commands the main contactor to close and pre-charge relay to open, completing the high-current path.

Manual control of the contactor is achieved through a latching relay circuit incorporating two push-buttons. The ON switch (normally open) initiates the relay latch to energise the circuit, while the OFF switch (normally closed) breaks the circuit by opening the main contactor, de-energise the DC-link capacitor by closing the dis-charge relay, and safely shut down the high-voltage system.

This configuration ensures controlled system start-up, effective protection against electrical faults, and safe isolation under all operational and emergency conditions.

![Shutdown circuit diagram](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/sdc-diagram.png)

#### HVAL PCB

To ensure safety, a high-voltage active light PCB should be incorporated into the high-power system. This serves to indicate when the system is operational, with red flashing lights alerting to high power activity on the pod.

![HVAL PCB red path](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/hval-pcb-red-path.png)

![HVAL PCB green path](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/hval-pcb-green-path.png)

The high-voltage side of the PCB board comprises a differential voltage comparator that compares the input to a reference voltage, while the low-voltage side manages the LED mechanism.

#### HV Relay-Control PCB

This board allows a microcontroller to control high-power relays using MOSFETs that act as electronic switches. It is also equipped with a monitoring system that lights up a corresponding LED whenever a specific relay channel is activated by the microcontroller.

![High-voltage relay-control board](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/hv-relay-control.png)

---

### Cooling

The cooling system features an array of fans connected to a single fan controller. The user defines a set of temperatures that govern the speed of the fan through pulse width modulation (PWM). The controller adjusts the fan's speed based on the input from the temperature sensor and target speed set by the user.

Up to this point, the project has reached the high-level schematic and design stages. The next step is to build the actual cooling system using real components. Various options can be explored, including air cooling with fans, liquid cooling, or other methods.

![Cooling system overview](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Power/cooling-high-level-diagram.png)

---
