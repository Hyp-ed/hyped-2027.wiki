# Electronics: Sense & Control

> [!NOTE]
> This page introduces the Sense & Control team and helps new members get started. Use the [contents](#contents) to jump to a specific topic.

In Electronics: Sense & Control, we design, build and test the electronics responsible for data collection & communication throughout the pod, as well as control systems for levitation and brakes. This includes PCB design, testing, SMD and THT soldering. Workshops will be hosted to allow the team to learn/practise the required skills.

There are 3 projects within this subteam:

| Project | Goal |
|---|---|
| Navigation | Monitors the pod’s location and trajectory |
| Communication | Provides the interface between hardware and software |
| Traction | Develops electronics and control systems for levitation and brakes |

Each project will have a project manager, who is responsible for organising and executing the design and manufacture of its subsystem, as well as leading a group of team members.

---

Team members are expected to spend 5–10 hours per week on HYPED, including meetings:
- **Monday** 18:00–20:00 in Murchison House Room G.07
- **Thursday** 18:00–20:00 in Murchison House Room G.07
- Lab time for test and development purposes
- Optional and/or compulsory workshops
- Social events 

If you are not able to attend a team meeting, please notify [Ben](#contacts) at least 6 hours in advance. If you have exceptional circumstances that prevent you from attending meetings or completing tasks, please discuss them with Ben to sort out a short- or medium-term solution. We will accommodate you as fairly as we can.

### New Joiner Checklist

Please complete the following as soon as possible:

- [ ] Pay your membership on [EUSA](https://www.eusa.ed.ac.uk/shop?activity_id=190)
- [ ] Join the team chat on [Discord](https://discord.gg/9yHXyBh3A8)
- [ ] Get access to the [shared drive](https://drive.google.com/drive/folders/1MTiqPhV9bSbLo9la8MPcv4hPdzyeYp1b?usp=sharing)
- [ ] Read this Wiki page
- [ ] Install [Altium](https://www.altium.com/documentation/knowledge-base/altium-designer/apply-renew-student-license)
- [ ] Complete the Engineering Makerspace induction

## Contents

- [Design Process](#design-process)
- [Navigation](#navigation)
- [Communication](#communication)
- [Traction](#traction)
- [Admin](#admin)
- [Altium](#altium)
- [How-tos](#how-tos)
- [Google Drive](#google-drive)
- [Contacts](#contacts)
- [Our Values](#our-values)
## Design Process

The electronics design process generally follows these stages:

| Stage | Work |
|---|---|
| **1. Research** | Review the design specifications, understand other teams' requirements and compare possible solutions. |
| **2. Initial circuit design** | Turn the selected approach into system block diagrams or low-level electronic schematics. |
| **3. Initial testing** | Prototype the system on breadboards and confirm that it produces the expected outputs. |
| **4. PCB design** | Design the printed circuit boards in Altium. |
| **5. PCB assembly** | Populate the manufactured boards using SMD and THT soldering. |
| **6. PCB testing** | Test populated boards and diagnose any faults or design changes required. |
| **7. Integration** | Assemble the electronics in the pod and verify that they work with the other subsystems. |



## Datasheet Reading

Knowing how to read these documents is crucial as they provide all the information you need to choose and use components. This guide will go over the different sections found in datasheets and how to filter out the information that is useful for you. Read the [datasheet-reading guide](https://docs.google.com/document/d/1HrwixkfUUVC0sUbFdbQJYQwlCbFc7MGsdAJYE7NnBzo/edit?usp=sharing).

## Navigation

The Navigation subteam accurately determines the trajectory of the pod using the input from various sensors. For safety reasons, it is particularly crucial that the pod’s displacement is accurately calculated so that the pod can safely brake within the correct range from the end of the track. In previous years, various sensors were used within navigation; these included accelerometers (to measure acceleration), optical flow sensors (to measure velocity) and full-spectrum photoelectric sensors (to measure displacement). These sensor inputs were then passed through an Extended Kalman Filter, an iterative method that results in both noise cancellation and sensor fusion. Basic safety checks are done to ensure the data is reasonable; if anything fails, the emergency brakes will be engaged.

The navigation board also aims to be thoroughly tested independently using a test cart that would move down a test track to allow electronics to be tested before being placed into the pod.

![2025–2026 Navigation block diagram](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Electronics/navigation.png)

*Figure 1, 2025-2026 Navigation Block Diagram*

## Communication

The communications subteam essentially serves as a hub for all other subsystems and sensors, structured as a network of STM32 Nucleo boards capable of supporting the required communication protocols. The two primary communication protocols used in the 25-26 pod were CAN (used for communication between onboard electronic boards) and MQTT (used for communication between the pod and the base station). Smaller and more space-efficient boards will be the next design goal.

![2025–2026 Communication block diagram: overview](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Electronics/communication-1.png)

![2025–2026 Communication block diagram: onboard network](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Electronics/communication-2.png)

![2025–2026 Communication block diagram: detailed architecture](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Electronics/communication-3.png)

*Figure 2, 2025-2026 Communication Block Diagrams*

## Traction

The Traction team collaborates closely with the Levitation team to design and integrate the pod’s levitation modules. This includes monitoring the coil current and corresponding magnetic field as well as the thermal conditions to protect the system from overheating during high-power operation. The Traction team also works alongside the Software and Controls team to implement PID-based feedback control on the MCU, ensuring precise regulation of coil current and magnetic force. This requires proper interfacing, configuration, and driving of various onboard ICs, including gate drivers, current sensors, ADC interfaces, and safety circuitry. Together, these efforts ensure stable, responsive, and safe operation of the levitation and propulsion subsystems.

![2025–2026 Traction block diagram](https://raw.githubusercontent.com/wiki/Hyp-ed/hyped-2027/images/Electronics/traction.png)

*Figure 3, 2025-2026 Traction Block Diagram*

## Admin

We will only add you to the platforms below after you pay your membership fee on the [EUSA website](https://www.eusa.ed.ac.uk/shop?activity_id=190). Please do this soon if you haven’t already - it only costs £20 for the year!

## Altium

Altium is the software we will use for all the systems we design. Altium is widely used in industry for PCB design. A guide to installing the software can be found [here](https://www.altium.com/documentation/knowledge-base/altium-designer/apply-renew-student-license).

## How-tos

Various documents on how to use GDrive etc. can be found [here](https://drive.google.com/drive/folders/1ZAvQzLopIruuRZ4gkYL6895rsSHWTqYZ).

## Google Drive

A guide on how to use the electronics GDrive can be found [here](https://docs.google.com/document/d/1lSKiz7yyCdrovKbWBZbC-5__cOM_02zHdhZw7Mop_sc/edit?tab=t.0#heading=h.k3qco56mr6x1). 

## Contacts

Ben — [S2691702@ed.ac.uk](mailto:S2691702@ed.ac.uk) — Discord: `@benbencai`

## Our Values

HYPED strives to help students learn & develop skills for their professional career and add value to Hyperloop. Through engaging with the public, HYPED aims to inspire future generations about STEM and expand the Hyperloop and high-speed transportation community. To stay true to our mission and further our vision, we expect members to uphold our core values:
- Sustainability
- Innovation
- Curiosity
- Engagement
- Respect
- Responsibility
- Accountability
