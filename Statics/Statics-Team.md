# Statics Team

> [!NOTE]
> This page introduces the Statics Team and gives new members enough context, resources and guidance to begin contributing.



---

## Welcome

The Statics Team designs and builds the physical structures that make up the pod, along with the infrastructure used to develop and test it. We design, manufacture, analyse and validate everything from the pod's structural frame to the shell and the test track.

Our work sits at the intersection of design, manufacturing and testing, which makes Statics one of the most hands-on teams in the society. Unlike many engineering projects, you'll get to experience the entire lifecycle of a design, from the first concept sketches through to manufacturing and testing.

This includes:

- Structural design and analysis
- Mechanical integration of subsystems
- Material selection
- Manufacturing and assembly
- Testing and validation
- Engineering documentation

### Our Subteams

- **Chassis**: the structural backbone of the pod
- **Shell**: the aerodynamic and protective outer body
- **Test Track**: the infrastructure used to safely test and validate the pod

### New Joiner Checklist

Please complete the following as soon as possible:

- [ ] Install SOLIDWORKS on your laptop
- [ ] Complete the Engineering Makerspace induction
- [ ] Pay your membership on EUSA
- [ ] Join the team chat on Discord
- [ ] Get access to the shared drive
- [ ] Read this wiki page


---

## Guide

### Getting Started with SOLIDWORKS

Don't worry if you've never used CAD before. Almost every member starts from scratch.

The goal isn't to become an expert overnight. Focus on learning the fundamentals while working on real designs.

#### Design Principles

Use the team's SOLIDWORKS design reference material alongside these principles.

General rules of thumb:

1. **Keep sketches simple.** One feature per sketch is often easier to modify and troubleshoot.
2. **Use mirrors and patterns wherever possible.** Good design automation saves significant time later.
3. **Build from large features to small.** Fillets and chamfers should usually be added last.
4. **Name parts and features clearly** so that other members can understand your work.
5. **Keep assemblies organised** using folders and subassemblies.
6. **Fully define sketches** wherever possible to avoid unexpected behaviour.

> [!IMPORTANT]
> Every design must comply with the competition rules and regulations. A technically impressive design is still unusable if it does not meet the regulations.


#### Simulation

Finite Element Analysis (FEA) lets us estimate how a component will behave before it is manufactured. Use the team's SOLIDWORKS simulation reference material when setting up a study.

A useful simulation needs three essentials:

- **Material properties**: assign realistic material data.
- **Fixtures**: define how the component is constrained in reality.
- **Loads**: apply forces, pressures or torques that represent real operating conditions.

##### Understanding Simulation Results

**Displacement** shows how much a component moves or deforms under load. Viewing displacement at true scale can help you judge whether the deformation is acceptable.

**Stress** represents the internal forces experienced by the material. Compare the maximum stress against the material's yield strength.

> [!IMPORTANT]
> Statics designs should aim for a **safety factor of at least 2** unless otherwise justified.



Simulations are only as good as the assumptions behind them. Always question your results.


#### Presenting Your Work

Engineering is not only about producing good designs, but also about communicating them effectively. Create drawings of CAD models in SOLIDWORKS so other members can manufacture and review them.

When creating CAD models, drawings and documentation:

1. Keep layouts clean and easy to follow.
2. Use descriptive file names, and keep them consistent across parts, drawings and reports.
3. Keep your files organised and up to date so others can quickly find what they need.
4. Record major design changes and maintain a clear version history.

---

### Material Selection

Choosing the right material is often just as important as the design itself.

#### Ashby Charts

Ashby charts compare material properties on logarithmic plots, helping engineers visualise trade-offs such as:

- Strength vs weight
- Stiffness vs density
- Performance vs cost

They are an excellent starting point when evaluating design options.

#### Things to Consider

| Category | Factors |
|---|---|
| **Performance** | Weight, operating temperature, corrosion resistance, environmental exposure |
| **Manufacturing** | Manufacturing methods, post-processing requirements, repairability |
| **Practical** | Cost, availability |


The best material is rarely the strongest. It is the one that best satisfies all of the project's requirements.


---

### Risk Assessment

Safety is everyone's responsibility. Before undertaking any potentially hazardous activity, you must complete an appropriate risk assessment.

A good risk assessment asks:

> What could go wrong, how serious would it be, and what can we do to prevent it?

#### Core Definitions

- **Hazard**: something with the potential to cause harm.
- **Risk**: the likelihood of harm occurring, combined with its severity.
- **Mitigation**: actions taken to reduce either the likelihood or the severity of harm.

> [!IMPORTANT]
> Risk assessments must be reviewed by everyone involved in the activity and updated regularly.


Review the team's example risk assessment before writing one for a new activity.

#### Safe System of Work (SSOW)

An SSOW describes how a task should be carried out safely, so that it is completed consistently every time.

Typical sections include:

- Pre-start checks
- Required PPE
- Step-by-step procedure
- Emergency actions
- Clean-up and disposal procedures

Review the team's example SSOW before writing one for a new activity.

#### COSHH

A Control of Substances Hazardous to Health (COSHH) assessment is required whenever hazardous substances are used, such as:

- Epoxy resins
- Solvents
- Paints
- Adhesives
- Cleaning chemicals

Always read product labels and Safety Data Sheets before use.

Review the team's example COSHH assessment before working with hazardous substances.

---

### Manufacturing

Manufacturing is where designs become reality. Many practical engineering lessons can't be learned through CAD alone, so we strongly encourage you to spend time in the lab.

#### Tolerances

No manufacturing process is perfectly accurate, and different processes achieve different tolerances. Your designs should always reflect what can realistically be manufactured.

When designing:

- Use realistic tolerances.
- Avoid unnecessarily tight dimensions.
- Consider how parts will actually be assembled.

#### Measure Twice, Cut Once

This is one of the most valuable principles in engineering. Before drilling, cutting or machining:

- Double-check measurements.
- Verify drawings.
- Confirm orientation.
- Ask for a second opinion if you're unsure.


Mistakes are part of engineering, but many can be avoided through careful planning.


---

## Technical

### Chassis

The chassis is the primary load-bearing structure of the pod and the foundation to which nearly every subsystem is attached. Its role is to:

- Support the weight of all subsystems
- Protect critical components
- Maintain structural integrity during operation
- Survive expected operational and failure scenarios

The current chassis is made primarily from aluminium alloy, chosen for its excellent strength-to-weight ratio, corrosion resistance and manufacturability.


---

### Shell

The shell is the outer body of the pod and serves both functional and visual purposes. It provides:

- Protection from the environment
- Sponsor visibility
- The overall appearance of the vehicle

The current shell is made from layers of fibreglass reinforced with epoxy resin. Composite sheets are laid onto a mould and left to cure, then trimmed and finished.


---

### Test Track

The Test Track subteam develops and maintains the infrastructure needed to safely test and validate the pod. Without testing, we cannot verify whether our designs perform as intended.

The current track consists of:

- Two mild-steel L-beams, which provide the ferromagnetic reference surface required by the EMS levitation system
- A central aluminium I-beam, which provides the conductive surface required by the propulsion system


---
