<html><head></head><body><h1>From Voltage to CAN: I/O and Buses on the STM32F767ZI</h1>
<p>A walk-through from basic electricity up to the STM32F767ZI's communication peripherals. Each peripheral section lists its parameters and shows how to set them with <strong>embassy-rs</strong> (<code>embassy-stm32</code> 0.6, Cargo feature <code>stm32f767zi</code>).</p>
<blockquote>
<p><strong>Terms introduced here</strong></p>
<ul>
<li><strong>STM32F767ZI</strong>: a microcontroller from ST with an Arm Cortex-M7 core running at up to 216 MHz, 2 MB of flash and 144 pins ("Z" = 144 pins, "I" = 2 MB).</li>
<li><strong>Microcontroller (MCU)</strong>: Microcontroller Unit, a single chip containing a CPU, memory and peripherals.</li>
<li><strong>Peripheral</strong>: a hardware block inside the MCU that does one job (reading pins, converting voltages, sending serial data…).</li>
<li><strong>Rust</strong>: the programming language used in the examples.</li>
<li><strong>embassy-rs / <code>embassy-stm32</code></strong>: an asynchronous Rust framework for embedded systems, and its library for STM32 chips.</li>
<li><strong>Cargo / crate / feature</strong>: Rust's build tool / a Rust library / a compile-time option, here selecting the exact chip.</li>
</ul>
</blockquote>
<p>Every acronym is also collected in the <strong>Glossary</strong> at the end.</p>
<p>Pin examples follow the <strong>Nucleo-F767ZI</strong> board:</p>

Function | Pins
-- | --
LEDs | PB0 (green), PB7 (blue), PB14 (red)
User button | PC13
Arduino A0 (ADC input) | PA3
USART3, the ST-LINK virtual COM port | PD8 (TX), PD9 (RX)
SPI1 | PA5 (SCK), PA6 (MISO), PA7 (MOSI)
I2C1 | PB8 (SCL), PB9 (SDA)
CAN1 | PD0 (RX), PD1 (TX)

</body></html># From Voltage to CAN: I/O and Buses on the STM32F767ZI

A walk-through from basic electricity up to the STM32F767ZI's communication peripherals. Each peripheral section lists its parameters and shows how to set them with **embassy-rs** (`embassy-stm32` 0.6, Cargo feature `stm32f767zi`).

> **Terms introduced here**
> - **STM32F767ZI**: a microcontroller from ST with an Arm Cortex-M7 core running at up to 216 MHz, 2 MB of flash and 144 pins ("Z" = 144 pins, "I" = 2 MB).
> - **Microcontroller (MCU)**: Microcontroller Unit, a single chip containing a CPU, memory and peripherals.
> - **Peripheral**: a hardware block inside the MCU that does one job (reading pins, converting voltages, sending serial data…).
> - **Rust**: the programming language used in the examples.
> - **embassy-rs / `embassy-stm32`**: an asynchronous Rust framework for embedded systems, and its library for STM32 chips.
> - **Cargo / crate / feature**: Rust's build tool / a Rust library / a compile-time option, here selecting the exact chip.

Every acronym is also collected in the **Glossary** at the end.

Pin examples follow the **Nucleo-F767ZI** board:

| Function | Pins |
|---|---|
| LEDs | PB0 (green), PB7 (blue), PB14 (red) |
| User button | PC13 |
| Arduino A0 (ADC input) | PA3 |
| USART3, the ST-LINK virtual COM port | PD8 (TX), PD9 (RX) |
| SPI1 | PA5 (SCK), PA6 (MISO), PA7 (MOSI) |
| I2C1 | PB8 (SCL), PB9 (SDA) |
| CAN1 | PD0 (RX), PD1 (TX) |

> **Terms introduced here**
> - **Nucleo-F767ZI**: ST's development board for this chip.
> - **Pin names (PB0, PC13…)**: P + port letter + pin number. PB0 is pin 0 of port B.
> - **LED**: Light-Emitting Diode.
> - **Arduino A0**: the board's first analog header pin, laid out like an Arduino board.
> - **ST-LINK / virtual COM port (VCP)**: the programmer/debugger built into the Nucleo, which also shows up on your PC as a serial port.
> - **TX / RX**: transmit / receive.
> - The bus names here (ADC, USART, SPI, I2C, CAN) and their signal names (SCK, MISO, MOSI, SCL, SDA) are explained in the sections that use them.

> **How to read the code.** The snippets are fragments that live inside an embassy `main`:
> ```rust
> #[embassy_executor::main]
> async fn main(_spawner: Spawner) {
>     let p = embassy_stm32::init(Default::default());
>     // ... snippet ...
> }
> ```
> `embassy_stm32::init(Default::default())` runs the chip from its 16 MHz internal oscillator. Bus frequencies quoted below (54 MHz APB1, 108 MHz APB2) assume you configure the PLL for the full 216 MHz through `Config::rcc`. Embassy computes baud-rate dividers and timing registers from whatever clocks you set. Signatures change between embassy releases, so compare with the [[docs for your version](https://docs.embassy.dev/embassy-stm32/)](https://docs.embassy.dev/embassy-stm32/).

> **Terms introduced here**
> - **`async fn` / `.await`**: Rust code that can pause while waiting (for an interrupt, a timer…) without blocking the CPU; the embassy **executor** schedules it.
> - **Hz / kHz / MHz**: hertz, cycles per second; thousand / million per second.
> - **Oscillator**: the circuit that generates a clock signal. The internal one (**HSI**, High-Speed Internal) is a 16 MHz RC oscillator, accurate to about ±1 %.
> - **PLL**: Phase-Locked Loop, which multiplies a clock up, e.g. to 216 MHz.
> - **RCC**: Reset and Clock Control, the peripheral that configures clocks (`Config::rcc` in embassy).
> - **APB1 / APB2**: Advanced Peripheral Bus 1 and 2, the internal buses peripherals hang off, at up to 54 / 108 MHz on the F767.
> - **Register**: a memory address that configures or reports a peripheral.
> - **Baud rate / divider**: a serial bit rate / a value that divides a clock down to a lower frequency.

> **Two ideas to keep in mind throughout:**
> 1. **Electrons flow from GND to the positive supply (e.g. 5 V or 3.3 V)** in the external circuit. "Conventional current" is drawn the other way, from + to GND. Because current starts *everywhere in the loop at once*, the direction of the arrow is only a label and doesn't change anything (section 1).
> 2. **Everything digital in this guide reads *voltage*, not current.** A GPIO input, a UART RX pin, SPI MISO, I2C SDA, a CAN transceiver's RX output and the ADC all look at the voltage on their pin compared with GND. They draw almost no current (section 2).

---

## 1. Electricity basics: voltage, current, resistance, Kirchhoff

### Voltage, current and resistance

| Quantity | Symbol, unit | What it is | Water analogy |
|---|---|---|---|
| **Voltage** | V, volts | The difference in electrical "pressure" between two points. It is what pushes charge | Water pressure, or the height difference between two tanks |
| **Current** | I, amperes | How much charge flows past a point per second | Litres per second through a pipe |
| **Resistance** | R, ohms (Ω) | How strongly something opposes current | How narrow the pipe is |

> **Terms introduced here**
> - **Charge**: the property of electrons (negative) and protons (positive) that makes them push and pull on each other. Moving charge is current.
> - **Electron**: the tiny negatively charged particle that actually moves through a metal wire.
> - **Units**: **V** = volt; **A** = ampere, with **mA** = milliamp (1/1000 A) and **µA** = microamp (1/1,000,000 A); **Ω** = ohm, with **kΩ** = 1000 Ω and **MΩ** = 1,000,000 Ω.

They are tied together by **Ohm's law**:

```
V = I × R        I = V / R        R = V / I
```

A voltage is always measured *between two points*. "The pin is at 3.3 V" means 3.3 V relative to GND. Two points at the same voltage have no push between them, so **no current flows**, however they are connected.

> **Terms introduced here**
> - **GND (ground)**: the 0 V reference point that every other voltage in a circuit is measured against.
> - **Potential**: the voltage at a point relative to GND. "Higher potential" = higher voltage.

### Resistance of a wire

```
R = ρ × L / A
```

Here ρ is the material's resistivity, L the length and A the cross-sectional area.

> **Terms introduced here**
> - **Resistivity (ρ, "rho")**: how strongly a material resists current, independent of its shape. Copper's is tiny.
> - **Cross-sectional area (A)**: how thick the wire is (the area of its cut end).

- **Length matters.** Double the length and you double the resistance, so the current halves (I = V/R).
- **Why it happens physically.** The supply's voltage is spread along the whole wire. The electric field is E = V/d, where d is the wire's length L. For example, 5 V across 1 m gives 5 V/m, but across 1000 m only 0.005 V/m. Each electron gets a weaker push and drifts more slowly, and a longer path also means more atoms to bump into.
- **In practice.** A metre of hookup wire is about 0.02–0.05 Ω, which is negligible next to circuit resistors. It only matters for long runs, such as extension cables, speaker wire and power lines, which is why those use thicker wire (bigger A).

> **Terms introduced here**
> - **Electric field (E)**: the push on each charge, measured in volts per metre. E = V / d, where d is the distance the voltage is spread over.
> - **Drift**: the slow average movement of electrons along a wire.

### Current starts everywhere at once

This is the most important idea in this section, and it is where the water analogy breaks down.

A metal wire is **already full of free electrons** along its whole length. When you close a switch, nothing has to travel from the battery to the lamp first. The electric field spreads through the whole loop at close to the speed of light, and **every electron in the loop starts drifting at the same moment**.

```
Switch closed at t = 0:

   + ●═══●═══●═══●═══●═══●═══●═══● load ●═══●═══●═══●═══● GND
       ←   ←   ←   ←   ←   ←   ←          ←   ←   ←   ←
       every electron in the loop moves at once, by the same tiny amount
```

A better picture than water flowing out of a tank is a **bicycle chain**. Push the pedal and every link of the chain moves at the same instant, all the way round. No link has to "arrive" anywhere for the back wheel to turn. Each electron only drifts a fraction of a millimetre per second, but because they all move together, current flows everywhere in the loop immediately.

**Why the water analogy misleads.** It invites you to imagine water leaving a tank, running along an empty pipe and arriving at the far end some time later. That picture suggests:

- current has a **front** that travels from one terminal to the other, and
- the **direction** matters, because one end of the circuit would "get" the current first.

Neither is true for electricity. The wire is never empty, there is no front, and the whole loop starts moving together.

**This is why the direction of the arrow doesn't matter.**

```
            electrons flow this way  ◀─────────────────────
   +5 V ●───────────────[ resistor / LED / load ]───────────────● GND (0 V)
            conventional current     ─────────────────────▶
```

- **Electrons** are negative, so they are attracted to the higher potential. In the external circuit they move **from GND (0 V) towards the positive supply (5 V, 3.3 V…)**.
- **Conventional current**, the arrows in almost every schematic and datasheet, is drawn **from + to GND**. This convention was chosen before electrons were discovered.
- Both arrows describe **the same single motion of the whole loop**, viewed from opposite sides, just as a chain turning clockwise can be described by the links moving "forwards" or the gaps between them moving "backwards". Since nothing arrives first and no point in the loop is ahead of any other, picking one label or the other changes nothing. Ohm's law and Kirchhoff's laws give identical results either way.

This guide uses conventional current when it says "current flows from A to B", and says "electrons" when it means the electrons themselves.

> **Terms introduced here**
> - **Conventional current**: current drawn as flowing from + to GND, the opposite of the electrons' real direction.
> - **Loop / circuit**: a closed path that current can flow round.
> - **Switch**: a component that opens (breaks) or closes (completes) the loop.
> - **Load**: whatever the circuit is powering (a resistor, LED, motor…).

There are **two different speeds** in a circuit:

| Speed | How fast | What changes it |
|---|---|---|
| Electron **drift** | Very slow, fractions of a mm/s | Slower with a longer or more resistive wire |
| **Signal** ("switch-on") | Near the speed of light | Barely affected by resistance |

In a single loop the current is the same everywhere, so if one long wire limits it, every electron round the loop slows down together. A lamp at the end of a long cable still lights immediately; it is just dimmer.

### Where the electrons go

In a complete circuit, electrons **circulate**; they don't pile up anywhere.

- **Outside the supply,** electrons flow from GND towards the + terminal.
- **Inside the supply,** chemistry (in a battery) or electronics (in an adapter) push them back from the + side to the GND side, against the field. So they go round and round: GND → load → + → (through the supply) → GND.
- **The wire stays electrically neutral.** What runs out is the *energy* that drives the push. A flat battery still has all its electrons; it just can't push them any more.

Charge only piles up where the loop is broken, at a capacitor or an open switch. There, a tiny amount of charge builds up until its push-back balances the supply, and the flow stops within a fraction of a second.

> **Terms introduced here**
> - **Supply**: the source of voltage (battery, USB port, power adapter).
> - **Electrically neutral**: having equal positive and negative charge overall.
> - **Capacitor**: a component of two plates separated by an insulator, which stores charge instead of letting current pass steadily.
> - **Open switch / open circuit**: a break in the loop; no steady current can flow.

### Kirchhoff's laws

**Junction (current) law.** The current flowing into a node equals the current flowing out. Charge is never created or lost at a junction.

```
          I1 →  ●  → I2
                ↓
                I3          I1 = I2 + I3
```

When current can take several parallel paths, **most of it takes the lowest-resistance path**. Each branch carries V / R_branch.

> **Terms introduced here**
> - **Node / junction**: a point where two or more wires or components meet.
> - **Parallel paths**: branches that connect the same two nodes, side by side. (**Series**: one after another on a single path.)

**Loop (voltage) law.** Going round any closed loop, the voltage rises and drops add up to zero. The supply's voltage is shared out across the resistances in the loop. This is what makes a **voltage divider** work:

```
V_out = V_in × R2 / (R1 + R2)
```

> **Terms introduced here**
> - **Voltage divider**: two resistors in series that split a voltage; the output is taken from the point between them.
> - **Resistor**: a component made to have a specific resistance.

Both laws are used in the next section to explain pull-up and pull-down resistors.

---

## 2. GPIO: digital in and out

A **GPIO** pin is a single wire that the MCU either **drives** (output) or **reads** (input).

> **Terms introduced here**
> - **GPIO**: General-Purpose Input/Output, a pin that software configures as an input or an output.
> - **Digital**: a signal treated as only two values, 0 (low) and 1 (high).
> - **Input / output**: a pin that reads the voltage on its wire / a pin that sets the voltage on its wire.

### What an input actually measures

> **Every GPIO input reads voltage, never current.** The input compares the voltage on its pin, measured relative to GND, with two thresholds and reports 0 or 1 in `IDR`. The same is true of every receiving pin later in this guide: UART RX, SPI MISO/MOSI, I2C SDA/SCL, the RX pin from a CAN transceiver, and the ADC (which reports the voltage as a number instead of 0/1). Current only matters on the *driving* side: an output must be able to supply or sink enough current to hold the voltage where it should be. When a signal really is a current (an industrial 4–20 mA loop), it is passed through a resistor first so that V = I × R turns it into a voltage the pin can read.

> **Terms introduced here**
> - **`IDR`**: Input Data Register, where the MCU stores the 0/1 level read on each pin of a port.
> - **Source / sink current**: an output supplying current out of the pin (driving high) / absorbing current into the pin (driving low).
> - **4–20 mA loop**: an industrial sensor standard where the measured value is sent as a current between 4 and 20 mA.

An input measures **voltage**, compared against two thresholds. It draws essentially **no current**, because it is high impedance: several MΩ, with leakage under 1 µA. Because no current flows into it, there is no voltage drop across a pull resistor in series with it (V = 0 A × R = 0 V), so the pin sees the full voltage of whatever drives the wire.

```
3.3V ┤ reads 1
     ├── VIH  (≈ 0.7 × VDD) ──
     │   undefined: may read 0 or 1
     ├── VIL  (≈ 0.3 × VDD) ──
  0V ┤ reads 0
```

A **Schmitt trigger** adds hysteresis, so a slow or noisy edge doesn't make the reading flicker. The exact thresholds are in the F767ZI datasheet's I/O characteristics.

> **Terms introduced here**
> - **Impedance / high impedance (high-Z)**: opposition to current / so much opposition that almost no current flows. An input behaves like a very large resistor.
> - **Leakage**: the tiny current that still trickles through something that is "off".
> - **VDD**: the chip's positive supply voltage, 3.3 V on the Nucleo.
> - **VIH / VIL**: Voltage Input High / Low, the levels above which the input reads 1 and below which it reads 0.
> - **Schmitt trigger / hysteresis**: an input circuit with slightly different switching points for rising and falling signals, so noise near the threshold doesn't cause flicker.
> - **Edge**: a change of level, rising (0→1) or falling (1→0).
> - **Noise**: unwanted small voltage disturbances picked up from nearby signals, cables, your hand, mains wiring…
> - **Datasheet**: the manufacturer's document of a chip's electrical specifications. (The **reference manual**, RM0410 for this chip, describes every register.)

### What an output does

An output connects the pin to VDD for a 1, or to GND for a 0. It does this through a transistor whose on-resistance is only **tens of ohms**. The datasheet guarantees the output levels, VOH and VOL: within about 0.4 V of the supply rail while supplying around 8 mA. That leaves a **noise margin**, a safety gap between the output level and the input threshold.

```
     Device A (output)                Device B (input)
 3.3V ──[~25–50 Ω]──● PIN ───wire───● PIN ── high impedance (≈0 A)
         (transistor on)
```

> **Terms introduced here**
> - **Transistor / MOSFET**: an electronic switch. Every digital pin uses MOSFETs (Metal-Oxide-Semiconductor Field-Effect Transistors): one connects the pin to VDD, the other to GND.
> - **On-resistance**: the small resistance a transistor still has when switched on.
> - **VOH / VOL**: Voltage Output High / Low, the levels an output guarantees when driving 1 / 0.
> - **Rail**: a supply line, such as the 3.3 V rail or the GND rail.
> - **Noise margin**: the gap between an output's guaranteed level and the input's threshold.

- **The output voltage sags under load.** The more current the pin supplies, the further its high level drops.
- **Mismatched supplies cause trouble.** A 3.3 V high may not count as high for a 5 V chip. Going the other way, a 5 V output can damage a 3.3 V pin unless that pin is **5 V tolerant (FT)**. Most F767ZI pins are FT, but check the datasheet.
- **Always share GND** between communicating boards.

> **Terms introduced here**
> - **FT (five-volt tolerant)**: a pin that can safely accept up to 5 V while the chip runs from 3.3 V.

### Floating inputs: the problem pull resistors solve

If nothing drives an input (A is booting, held in reset, unplugged, or its pin is set as an input), the wire is **floating**. Its only path to any fixed voltage is through B's huge input impedance.

> **Terms introduced here**
> - **Floating**: a wire connected to nothing that sets its voltage. It reads random values.
> - **Reset**: the state a chip is held in (or restarts from) before its firmware runs. STM32 pins come out of reset as inputs, not driving anything.
> - **Firmware**: the program running on the MCU.

Stray noise currents can be pictured as small currents pushed into the wire. They create a voltage across whatever resistance ties the wire to a fixed level:

```
V_noise = I_noise × R_to_reference
```

| Situation | What ties the wire to a level | R | 1 µA of noise gives | Result |
|---|---|---|---|---|
| A drives 0 or 1 | A's output transistor | ~25 Ω | 25 µV | Solid |
| Nobody drives, no pull resistor | B's input leakage | ≳10 MΩ | **≳10 V**, so the wire swings anywhere | Random reads, phantom interrupts |
| Nobody drives, 10 kΩ pull resistor | The pull resistor | 10 kΩ | 10 mV | Stays at the default |

Stored charge behaves the same way. The wire's few pF of capacitance drain in R×C seconds: about 0.25 ns through A, about 100 ns through a 10 kΩ resistor, and milliseconds or longer through the input alone. That is why a floating input can "remember" an old value.

> **Terms introduced here**
> - **Interrupt**: a hardware signal that makes the CPU stop and run a handler, for example when a pin changes level.
> - **Capacitance / pF**: the ability to store charge, measured in farads; pF = picofarad (10⁻¹² F). Every wire and pin has a few pF.
> - **RC time constant (R × C)**: roughly how long a capacitance takes to charge or discharge through a resistance.
> - **ns / µs / ms**: nanosecond / microsecond / millisecond (10⁻⁹ / 10⁻⁶ / 10⁻³ s).

**A pull resistor gives the wire a weak but defined default for when nobody is driving it.**

### Pull-down and pull-up

```
Pull-down: default 0                     Pull-up: default 1
                                           3.3V
A ──────●────── B (input)                    │
        │                                 [10kΩ]
     [10kΩ]                                  │
        │                             A ─────●────── B (input)
       GND
```

> **Terms introduced here**
> - **Pull-down resistor**: a weak resistor from the wire to GND; the wire reads 0 when nobody drives it.
> - **Pull-up resistor**: a weak resistor from the wire to VDD; the wire reads 1 when nobody drives it.

The pull resistor never fights an active output, because the output is hundreds of times stronger. With a 10 kΩ pull-down and A driving 1:

```
V_wire = 3.3 V × 10 kΩ / (10 kΩ + 25 Ω) ≈ 3.29 V   → B reads 1
Current through the pull-down = 3.3 V / 10 kΩ ≈ 0.33 mA   (Kirchhoff: nearly all of A's current goes here, not into B)
```

| | Pull-down (10 kΩ to GND) | Pull-up (10 kΩ to VDD) |
|---|---|---|
| A drives 1 | Wire ≈ 3.3 V, 0.33 mA wasted | Wire = 3.3 V, 0 mA (no voltage across R) |
| A drives 0 | Wire = 0 V, 0 mA | Wire ≈ 0 V, 0.33 mA wasted |
| Nobody drives | **0** | **1** |
| Use for | Active-high signals ("motor on", "enable"), buttons to VDD | Active-low signals (reset, CS, interrupts), buttons to GND, UART idle, **I2C (required)** |

> **Terms introduced here**
> - **Active-high / active-low**: a signal that means "on" when it is 1 / when it is 0.
> - **Idle**: a line's resting state when nothing is being sent.
> - CS, UART and I2C are explained in sections 5 and 7.

The rules that follow from this:

- **Choose the default to be the safe state.** For example, use a pull-down on "motor enable" so the motor stays off while A boots.
- **Size the resistor sensibly.** Values that are too small (around 100 Ω) waste current and drag the output's level towards the threshold. Values that are too large (over about 1 MΩ) are too weak to hold the wire against noise. Typical values are 4.7 kΩ to 100 kΩ.
- **Never replace a pull resistor with a plain wire.** Tying the line straight to 3.3 V means that as soon as A drives 0, you have 3.3 V across about 25 Ω, which is over 100 mA and a short circuit.
- **Connect pull-ups to the same supply as the devices driving the line.** A pull-up to a live supply also leaks current into the pin of an unpowered chip and back-powers it.

> **Terms introduced here**
> - **Short circuit**: a near-zero-resistance path between a supply and GND, which lets a damaging amount of current flow.
> - **Back-powering**: an unpowered chip being partly powered through an I/O pin, via the pin's internal protection diodes (one-way current valves that clamp voltages above VDD or below GND).

### Output types: push-pull and open-drain

| Type | How it drives | Can two devices share one wire? |
|---|---|---|
| **Push-pull** | Actively drives both high and low | **No.** One driving 1 while the other drives 0 is a short circuit (*contention*). Use it only when one side drives and the other listens |
| **Open-drain** | Can only pull low, or let go. A pull-up provides the high | **Yes.** The line is low if *anyone* pulls it low, and high only when everyone lets go (a *wired-AND*). This is how I2C works |

> **Terms introduced here**
> - **Push-pull**: an output with one transistor to VDD and one to GND, so it can drive both levels.
> - **Open-drain**: an output with only the transistor to GND; "1" means letting go.
> - **Contention**: two outputs driving opposite levels onto the same wire.
> - **Wired-AND**: several open-drain outputs on one line; the line is 1 only if all of them let go.

### STM32F767ZI GPIO parameters

| Parameter | Register | Options |
|---|---|---|
| Mode | `MODER` | Input, Output, Alternate function, Analog |
| Output type | `OTYPER` | Push-pull, Open-drain |
| Output speed (slew rate) | `OSPEEDR` | Low, Medium, High, Very high. Faster edges suit fast signals but cause more noise and ringing |
| Pull | `PUPDR` | None, Pull-up, Pull-down (internal, about 40 kΩ typical) |
| Read the pin | `IDR` | The actual level on the pin, readable in any mode |
| Write the output | `ODR` / `BSRR` | `BSRR` sets or clears single pins atomically |
| Alternate function | `AFRL` / `AFRH` | AF0–AF15, which hands the pin to UART, SPI, I2C, CAN and so on |
| Lock | `LCKR` | Freezes the configuration until reset |
| Drive limits | — | About ±8 mA with guaranteed output levels, ±25 mA absolute maximum per pin, plus a total limit per chip (see the datasheet) |
| 5 V tolerance | — | Pins marked FT in the datasheet |
| Interrupts | `EXTI` | 16 lines, one per pin number: PA5, PB5, PC5… all share EXTI5 |

> **Terms introduced here**
> - **`MODER`**: MODE Register (input / output / alternate function / analog).
> - **`OTYPER`**: Output TYPE Register (push-pull / open-drain).
> - **`OSPEEDR`**: Output SPEED Register. **Slew rate** is how fast an output's edges rise and fall; **ringing** is the overshoot and wobble that fast edges can cause.
> - **`PUPDR`**: Pull-Up/Pull-Down Register.
> - **`ODR`**: Output Data Register, the level each output should drive.
> - **`BSRR`**: Bit Set/Reset Register, which changes single pins without touching the others. **Atomic** means done in one indivisible step, so an interrupt can't corrupt it halfway.
> - **Alternate function (AF), `AFRL` / `AFRH`**: handing a pin to a peripheral instead of software; AF0–AF15 choose which peripheral, set in the Alternate Function Register Low (pins 0–7) / High (pins 8–15).
> - **Analog mode**: disconnects the pin's digital circuitry so the ADC can see the raw voltage (section 4).
> - **`LCKR`**: LoCK Register.
> - **EXTI**: EXTended Interrupt controller, which raises an interrupt on a pin edge.

### embassy-rs

```rust
use embassy_stm32::gpio::{Input, Level, Output, Pull, Speed};

// Output: push-pull, initial level, slew rate
let mut led = Output::new(p.PB0, Level::Low, Speed::Low);
led.set_high();
led.toggle();

// Input with an internal pull-down (or Pull::Up / Pull::None)
let button = Input::new(p.PC13, Pull::Down);
if button.is_high() { led.set_high(); }
```

**Interrupt-driven input (EXTI).** The pin, its EXTI channel and the interrupt are all passed in, so embassy can check at compile time that the channel is free.

```rust
use embassy_stm32::{bind_interrupts, exti, interrupt};
use embassy_stm32::exti::ExtiInput;

bind_interrupts!(struct Irqs {
    EXTI15_10 => exti::InterruptHandler<interrupt::typelevel::EXTI15_10>;
});

let mut button = ExtiInput::new(p.PC13, p.EXTI13, Pull::Down, Irqs);
loop {
    button.wait_for_any_edge().await;      // CPU sleeps until the edge
    led.toggle();
}
```

`OutputOpenDrain` and `Flex` (a pin that can switch between input and output at runtime) are in the same `gpio` module.

> **Terms introduced here**
> - **`bind_interrupts!`**: an embassy macro connecting a hardware interrupt to the driver code that handles it.
> - **Interrupt handler / IRQ**: the code that runs when an interrupt fires; IRQ = Interrupt ReQuest. `EXTI15_10` is the single IRQ shared by EXTI lines 10–15.
> - **Compile time**: checked when the program is built, before it ever runs.

---

## 3. Why plain GPIO isn't enough

A GPIO pin carries **one bit, right now**. Real systems need more than that, and there are two separate ways to get it.

| Need | Problem with a GPIO | Approach |
|---|---|---|
| A real-world quantity: temperature, pressure, a battery voltage | The signal is analog: 1.73 V isn't 0 or 1 | **A. Convert the analog voltage to a number: ADC** (section 4) |
| A number, text, or a command between chips | 1 bit per wire would need dozens of wires, and the receiver needs to know *when* each bit is valid | **B. Send a series of 0s and 1s over one wire, with agreed timing: serial communication** (sections 5–8) |

> **Terms introduced here**
> - **Bit / byte**: a single 0 or 1 / a group of 8 bits.
> - **Analog**: a continuously variable voltage, not limited to two levels.
> - **ADC**: Analog-to-Digital Converter, which turns a voltage into a number.
> - **Serial**: sending bits one after another on a single wire. (**Parallel**: many bits at once on many wires.)

**Approach A** keeps one wire but measures it with many levels instead of two. An analog sensor, such as a pressure sensor, outputs a voltage proportional to the quantity it measures and does no computation itself. Your firmware reads the voltage and applies the datasheet's formula.

**Approach B** keeps two levels but uses **time**. Bits are sent one after another, and both sides need a rule for when to sample. That rule is either an **agreed bit rate** (asynchronous) or a **clock wire** (synchronous). If each pin has a fixed direction, two-way communication needs **one wire per direction**.

> **Terms introduced here**
> - **Sample**: to read a signal's value at one instant.
> - **Bit rate**: bits per second (bit/s, kbit/s, Mbit/s).
> - **Asynchronous**: no clock wire; both sides agree on the bit rate in advance.
> - **Synchronous**: a clock wire tells the receiver exactly when to sample.
> - **Clock**: a regular square wave that times a circuit.

```
                    ┌──────────── fixed-direction wires ────────────┐
                    │                                               │
 no clock wire      │  UART: TX ─▶ RX, RX ◀─ TX                     │
 (agreed rate)      │                                               │
                    │                                               │
 clock wire         │  SPI: SCK, MOSI, MISO, CS                     │
 (master drives it) │                                               │
                    └───────────────────────────────────────────────┘
 one shared wire for both directions (open-drain or dominant/recessive):  I2C, CAN
```

> **Terms introduced here**
> - **Master**: the device that starts transfers and drives the clock. (**Slave**: the device that responds. Also called controller/target.)
> - UART (section 5), SPI and I2C (section 7) and CAN with dominant/recessive levels (section 8) are explained in their own sections.

---

## 4. ADC: approach A

### How an ADC works

An ADC divides the range from 0 V to **VREF** into 2ⁿ steps and reports which step the input falls in. It is measuring the input as a **fraction of VREF**; it does not divide the input voltage.

```
result  = Vin / VREF × (2ⁿ − 1)        12-bit: 1.65 V / 3.3 V × 4095 ≈ 2048
voltage = result × VREF / (2ⁿ − 1)
```

> **Terms introduced here**
> - **VREF (VREF+)**: the reference voltage, the full-scale value the ADC compares against. A reading of 4095 (12-bit) means "equal to VREF".
> - **Resolution (n bits)**: how many steps the range is divided into, 2ⁿ. A 12-bit ADC has 4096 steps.
> - **Vin**: the input voltage being measured.

| Resolution | Steps | Step at VREF = 3.3 V |
|---|---|---|
| 12-bit | 4096 | 0.81 mV |
| 10-bit | 1024 | 3.2 mV |
| 8-bit | 256 | 12.9 mV |
| 6-bit | 64 | 52 mV |

The STM32's ADC is a **SAR** type:

1. **Sample and hold.** A small capacitor is connected to the input for the *sampling time*, charges to the input voltage, and is then disconnected.
2. **Binary search.** An internal DAC and a comparator test one bit per clock cycle, MSB first: is the input above VREF/2? Then above 3/4 or 1/4 of VREF? And so on.
3. **Result.** The result goes into `DR`, the EOC flag is set, and an interrupt or DMA request is raised.

> **Terms introduced here**
> - **SAR**: Successive Approximation Register, an ADC that finds the value by binary search, one bit per clock cycle.
> - **Sample and hold / sampling time**: capturing the input on a small capacitor and freezing it during conversion / how long that capacitor is connected to the input.
> - **DAC**: Digital-to-Analog Converter, which turns a number into a voltage.
> - **Comparator**: a circuit that outputs 1 if one input is higher than the other.
> - **MSB / LSB**: Most / Least Significant Bit, the highest / lowest-value bit of a number.
> - **`DR`**: the ADC's Data Register, holding the result.
> - **Flag / `EOC`**: a status bit set by hardware / End Of Conversion flag.
> - **DMA**: Direct Memory Access, hardware that copies data between peripherals and memory without the CPU.

The sampling rate must be **at least twice the highest frequency in the signal** (the Nyquist rule), or fast changes alias into false slow ones.

> **Terms introduced here**
> - **Sampling rate**: samples per second (SPS); **MSPS** = million samples per second.
> - **Nyquist rule / aliasing**: sample at least twice as fast as the fastest change in the signal / what happens if you don't: fast changes show up as false slow ones.

### Analog mux and channels

```
PA0 (IN0) ─┐
PA3 (IN3) ─┤                ┌──────────┐   ┌─────┐   ┌────┐
   ...     ├─▶ analog mux ─▶│ sample & │──▶│ SAR │──▶│ DR │──▶ CPU / DMA
VREFINT    ┤   (channel)    │   hold   │   └─────┘   └────┘
Temp/VBAT  ┘                └──────────┘
```

- **Putting a pin in analog mode** (`MODER = 11`) only disconnects its digital circuitry. Each pin is permanently wired to a channel; for example, Nucleo A0 is PA3, which is ADC123_IN3.
- **Internal channels** (on ADC1) measure the temperature sensor, VREFINT and VBAT.

> **Terms introduced here**
> - **Analog mux (multiplexer)**: a switch that connects one of many inputs to the converter.
> - **Channel (INx)**: one ADC input. ADC123_IN3 = channel 3 of ADC1, ADC2 and ADC3.
> - **VREFINT**: an internal fixed reference voltage you can measure to calibrate readings.
> - **VBAT**: the battery-backup supply pin.
> - **CPU**: Central Processing Unit, the processor core.

### STM32F767ZI ADC parameters

| Parameter | Options / values |
|---|---|
| Instances | ADC1, ADC2, ADC3 (12-bit SAR) |
| Channels | Up to 16 external + internal (VREFINT, temperature sensor, VBAT on ADC1) |
| Resolution | 12, 10, 8, 6 bits (`CR1.RES`). Fewer bits convert faster |
| ADC clock | PCLK2 / 2, 4, 6 or 8 (`ADC_CCR.ADCPRE`), max about 36 MHz |
| Sampling time per channel | 3, 15, 28, 56, 84, 112, 144, 480 cycles (`SMPR1/2`). Use longer for high-impedance sources |
| Conversion time | Sampling time + 12 cycles (at 12 bits). About 2.4 MSPS per ADC at best |
| Reference | VREF+, which is 3.3 V (VDD) on the Nucleo |
| Modes | Single, continuous, scan (a sequence of up to 16 channels in `SQRx`), discontinuous |
| Injected group | Up to 4 high-priority channels with their own result registers (`JDRx`) |
| Triggers | Software (`SWSTART`) or timers and EXTI (`EXTSEL` / `EXTEN`) |
| Results | `DR`, with left or right alignment. DMA is needed for scan mode, otherwise results overrun (`OVR`) |
| Extras | Analog watchdog (threshold interrupt), dual and triple interleaved modes |

> **Terms introduced here**
> - **Instance**: one copy of a peripheral (ADC1, ADC2, ADC3).
> - **`CR1` / `RES`**: Control Register 1 / its RESolution bits.
> - **PCLK2**: the APB2 bus clock frequency. **Prescaler** (`ADCPRE`, in the Common Control Register `CCR`): a divider that slows a clock down.
> - **Cycle**: one period of a clock.
> - **`SMPR1/2`**: SaMPle time Registers.
> - **Single / continuous / scan / discontinuous**: convert once / repeatedly / a list of channels in sequence (set in the Sequence Registers `SQRx`) / that list in chunks.
> - **Injected group / `JDRx`**: a high-priority sequence that can interrupt the regular one / its Injected Data Registers.
> - **Trigger / `SWSTART` / `EXTSEL`, `EXTEN`**: the event that starts a conversion / SoftWare START bit / EXTernal trigger SELect and ENable.
> - **Timer**: a peripheral that counts clock cycles and can fire events at precise intervals.
> - **Alignment**: whether the 12-bit result sits at the low or high end of the 16-bit register.
> - **Overrun / `OVR`**: a new result overwrote one that hadn't been read yet.
> - **Analog watchdog**: hardware that interrupts when a channel goes outside a set range.
> - **Interleaved mode**: several ADCs taking turns on one signal for a higher combined sample rate.

Accuracy in practice is about 10–11 effective bits. It depends on a clean VREF, decoupling, short analog traces, the source impedance and averaging.

> **Terms introduced here**
> - **Effective bits (ENOB)**: Effective Number Of Bits, the resolution actually achieved once noise is included.
> - **Decoupling**: small capacitors next to a chip's supply pins that smooth out noise.
> - **Trace**: a copper track on a printed circuit board.
> - **Source impedance**: the resistance of whatever drives the ADC input. High values charge the sampling capacitor slowly.

### embassy-rs

```rust
use embassy_stm32::adc::{Adc, SampleTime};

let mut adc = Adc::new(p.ADC1);                // resolution etc. via Adc::new_with_config
let mut a0 = p.PA3;                            // Nucleo A0 = ADC123_IN3

// Sampling time is chosen per read
let raw: u16 = adc.blocking_read(&mut a0, SampleTime::CYCLES112);
let millivolts = raw as u32 * 3300 / 4095;

// Internal channels
let mut vrefint = adc.enable_vrefint();
let mut temp = adc.enable_temperature();
let vref_raw = adc.blocking_read(&mut vrefint, SampleTime::CYCLES480);
let temp_raw = adc.blocking_read(&mut temp, SampleTime::CYCLES480);
```

For continuous, timer-triggered multi-channel sampling, use `adc.into_ring_buffered(dma, buf, irqs, sequence, trigger, edge)`, which streams results through DMA into a ring buffer.

> **Terms introduced here**
> - **Blocking**: the call waits (busy) until the operation finishes before returning.
> - **Ring buffer**: a fixed-size buffer that wraps round to the start when full, so data streams in continuously.

---

## 5. UART and USART: approach B without a clock wire

**UART** is the simplest serial link: two wires, no clock, one device at each end.

> **Terms introduced here**
> - **UART**: Universal Asynchronous Receiver/Transmitter.

### The frame

The line **idles high**, so the RX pin needs a pull-up for a defined idle level. Each character is framed like this:

```
idle ‾‾‾\_S_/D0\_D1_/D2 ... D7\_P_/‾Stop‾‾ idle
         start  data (LSB first)  parity stop
          (0)                    (opt.)  (1)
```

Two wires, **TX → RX** and **RX ← TX**, each with a fixed direction. They are point-to-point: one partner on each side, and no addressing.

> **Terms introduced here**
> - **Frame**: one complete unit on the wire, here start bit + data bits + optional parity + stop bit.
> - **Start bit / stop bit**: the 0 that marks the beginning of a frame / the 1 that ends it.
> - **Parity bit**: an optional error-check bit that makes the number of 1s even or odd.
> - **Point-to-point**: a link between exactly two devices.
> - **Addressing**: naming which device a message is for. UART doesn't need it.

### Agreeing on the bit rate (no clock)

- **Both sides are configured in advance** with the same settings, for example **115200 8N1**: 115200 bit/s, 8 data bits, no parity, 1 stop bit. Nothing is negotiated.
- **Each side derives the rate from its own clock:** `BRR = f_clock / baud`.
- **The clocks never match exactly.** The receiver **re-syncs on every start bit's falling edge** and samples each bit in the middle, using 16× (or 8×) oversampling with majority voting. The error only has to stay small over the 10 bits of one frame, which means the combined error of both sides must be under roughly 2–4 %.
  - **Crystal oscillator:** fine.
  - **Internal RC oscillator (HSI, ±1 %):** usually fine.
  - **Watch the divider.** A divider far from a whole number adds error.
- **Automatic detection.** STM32 USARTs can measure the rate from a known first character (auto-baud). The built-in bootloader locks onto a `0x7F` sent by the host. LIN re-syncs on a `0x55` byte at the start of every frame.

> **Terms introduced here**
> - **Baud**: symbols per second; for UART, the same as bits per second.
> - **8N1**: 8 data bits, No parity, 1 stop bit.
> - **`BRR`**: Baud Rate Register, which holds the clock divider.
> - **Re-sync**: restarting the receiver's bit timer from a known edge.
> - **Oversampling / majority voting**: checking each bit several times per bit period (16× or 8×) and taking the value most samples agree on.
> - **Crystal oscillator**: a clock based on a vibrating quartz crystal, very accurate (about ±0.005 %).
> - **RC oscillator**: a clock made from a resistor and capacitor; cheap but less accurate.
> - **Auto-baud**: hardware measuring the incoming bit rate itself.
> - **Bootloader**: a small built-in program that runs at reset and can load new firmware.
> - **Host**: the computer on the other end of the link.
> - **`0x7F`, `0x55`**: numbers written in hexadecimal (base 16); `0x55` is binary 01010101.
> - **LIN**: Local Interconnect Network, a cheap automotive bus built on UART.

### Introducing the clock: USART vs UART

**A UART** is asynchronous only, with no clock pin. On the F767 these are UART4, UART5, UART7 and UART8.

**A USART** adds an optional **synchronous mode**. It drives a **clock pin (CK)** alongside the data, and the receiver samples on CK edges instead of relying on an agreed rate. On the F767 these are USART1, 2, 3 and 6. In synchronous mode you choose clock polarity, phase and whether to clock the last bit (CPOL/CPHA/LBCL), much like SPI. In normal asynchronous mode USARTs and UARTs behave identically.

> **Terms introduced here**
> - **USART**: Universal Synchronous/Asynchronous Receiver/Transmitter.
> - **CK**: the USART's clock output pin in synchronous mode.
> - **CPOL / CPHA / LBCL**: Clock POLarity (does the clock idle low or high) / Clock PHAse (sample on the first or second edge) / Last Bit CLock pulse (whether a clock pulse is output for the last data bit).

Clock-wire protocols (SPI, I2C) remove the need for both sides to agree on a rate. The master's clock tells the receiver exactly when each bit is valid.

> **Terms introduced here**
> - **Protocol**: the agreed rules two devices use to communicate.

### STM32F767ZI U(S)ART parameters

| Parameter | Options / values |
|---|---|
| Instances | USART1, 6 (APB2, 108 MHz); USART2, 3, UART4, 5, 7, 8 (APB1, 54 MHz) |
| Baud rate | `f_ck / USARTDIV` with 16× oversampling, `2·f_ck / USARTDIV` with 8×. Up to f_ck/8, about 13.5 Mbit/s on APB2 |
| Oversampling | 16 (more noise-tolerant) or 8 (faster) |
| Data bits | 7, 8, 9 |
| Parity | None, Even, Odd |
| Stop bits | 0.5, 1, 1.5, 2 |
| Bit order / polarity | LSB or MSB first; TX/RX signal inversion; TX/RX pin swap |
| Flow control | RTS/CTS hardware handshake |
| RS-485 | Driver-enable (DE) pin with assertion and deassertion times |
| Other modes | Synchronous (CK pin), half-duplex single wire, LIN, IrDA, smartcard, auto-baud |
| Errors | Overrun, framing, noise, parity flags |

> **Terms introduced here**
> - **`f_ck` / `USARTDIV`**: the USART's input clock frequency / the divider value written to `BRR`.
> - **Flow control / RTS / CTS**: pausing the sender when the receiver is full / Request To Send / Clear To Send, the two pins used for it.
> - **Handshake**: signals confirming each side is ready.
> - **RS-485 / DE**: a differential, multi-device serial standard for long cables / Driver Enable, the pin that switches an RS-485 transceiver into transmit.
> - **Half-duplex**: both directions, but only one at a time. (**Full duplex**: both at the same time.)
> - **IrDA**: Infrared Data Association, infrared serial links.
> - **Smartcard**: the chip-card protocol (ISO 7816).
> - **Framing / noise error**: a bad stop bit / disagreeing samples within a bit.

### embassy-rs

```rust
use embassy_stm32::usart::{Config, DataBits, Parity, StopBits, Uart};

let mut cfg = Config::default();              // non-exhaustive: start from default
cfg.baudrate  = 115_200;
cfg.data_bits = DataBits::DataBits8;
cfg.parity    = Parity::ParityNone;
cfg.stop_bits = StopBits::STOP1;
// also: rx_pull, swap_rx_tx, invert_tx/invert_rx, assume_noise_free,
//       detect_previous_overrun, de_assertion_time/de_deassertion_time ...

// USART3 = ST-LINK virtual COM port on the Nucleo (RX PD9, TX PD8)
let mut uart = Uart::new_blocking(p.USART3, p.PD9, p.PD8, cfg).unwrap();
uart.blocking_write(b"hello\r\n").unwrap();

let mut buf = [0u8; 1];
uart.blocking_read(&mut buf).unwrap();
```

The async version uses DMA:

```rust
Uart::new(peri, rx, tx, tx_dma, rx_dma, Irqs, config)
```

`Irqs` binds the USART interrupt and both DMA stream interrupts. That gives you `write().await`, `read().await` and `read_until_idle().await`. Variants exist for RTS/CTS (`new_with_rtscts`), RS-485 (`new_with_de`) and half-duplex (`new_half_duplex`).

> **Terms introduced here**
> - **Non-exhaustive struct**: a Rust struct you can't build field-by-field from scratch; start from `Default::default()` and change the fields you need.
> - **`.unwrap()`**: Rust for "use the result, and stop the program if it was an error".
> - **DMA stream**: one of the DMA controller's independent transfer channels.

---

## 6. The multi-device problem

UART connects **two** devices. A real board has many chips (sensors, memory, a display, other MCUs), and connecting them raises a set of problems:

| Problem | Why it hurts | How the protocols answer it |
|---|---|---|
| **Wire count** | A UART pair per device uses up pins fast | Share wires: a **bus** |
| **Addressing** | On a shared wire, who is the message for? | SPI: a **chip-select wire** per device. I2C: an **address** in the first byte. CAN: a **message ID** describing the content, sent to everyone |
| **Who talks when** | Two push-pull drivers on one wire is contention, a short circuit | SPI: **one master** drives everything, and slaves only drive MISO when selected. I2C and CAN: **open-drain or dominant/recessive** lines, where "0 wins" and collisions are harmless |
| **Simultaneous starts** | Two senders begin at the same moment | I2C (multi-master) and CAN: **bitwise arbitration**. A sender that sends 1 but sees 0 backs off |
| **Timing** | Each extra device needs the same agreed rate | SPI and I2C: the **master's clock**. CAN: an agreed rate with re-sync on every edge |
| **Did it arrive?** | A shared bus with silent receivers gives no feedback | I2C: an **ACK** per byte. CAN: ACK + **CRC** + **error frames** + automatic retransmission |
| **Distance and noise** | Single-ended 3.3 V signals pick up noise over long cables | CAN: a **differential pair** with a transceiver |
| **Identical chips** | Two sensors with the same fixed address | SPI: separate CS wires. I2C: address-select pins or an **I2C mux** (TCA9548A) |

> **Terms introduced here**
> - **Bus**: a set of wires shared by several devices.
> - **Chip select (CS)**: a wire per device; pulling it low selects that device.
> - **Address**: a number identifying one device on a shared bus.
> - **Message ID**: in CAN, a number describing what a message contains (and its priority).
> - **Collision**: two devices transmitting at the same time.
> - **Multi-master**: a bus where more than one device may start transfers.
> - **Arbitration**: deciding who wins when two devices start at once.
> - **ACK**: ACKnowledge, the receiver confirming it got the data.
> - **CRC**: Cyclic Redundancy Check, a checksum that detects corrupted data.
> - **Error frame / retransmission**: a deliberately broken frame announcing an error / sending the frame again.
> - **Single-ended**: a signal measured as one wire against GND. **Differential pair**: a signal sent as the *difference* between two wires, which cancels noise picked up by both.
> - **Transceiver**: a chip converting between the MCU's logic pins and a bus's electrical signals.
> - **I2C mux (TCA9548A)**: a switch chip that connects the master to one of several separate I2C buses.

```
          SPI                        I2C                         CAN
  MCU ─SCK/MOSI/MISO─┬──┬     MCU ─SDA/SCL─┬────┬       ═══CAN_H/CAN_L═══╦════╦════
      ─CS0───────────┘  │                  │    │       120Ω  ║    ║    ║   120Ω
      ─CS1──────────────┘               dev 0x48 dev 0x50    node node node
  1 master, CS per slave      1+ masters, addresses      all equal, broadcast + IDs
```

> **Terms introduced here**
> - **Node**: here, one device connected to a bus.
> - **Broadcast**: every node receives every message.

---

## 7. SPI and I2C: buses with a master's clock

### SPI

**How it works.** The master drives **SCK** and pulls one slave's **CS** low. On every clock edge, one bit shifts out on **MOSI** and one bit shifts in on **MISO**, *at the same time*, so after 8 clocks the two sides have **swapped a byte**. To read, the master sends dummy bytes to clock the slave's data out.

> **Terms introduced here**
> - **SPI**: Serial Peripheral Interface.
> - **SCK**: Serial ClocK, driven by the master.
> - **MOSI / MISO**: Master Out Slave In / Master In Slave Out, the two data lines (also called COPI / CIPO).
> - **Shift**: moving bits along one position per clock edge, as in a shift register.
> - **Dummy byte**: a byte sent only to generate clocks so the slave can send its data.

```
CS   ‾‾\_______________________________/‾‾
MOSI    [0x80|reg] [0x00]   [0x00]          command, then dummies
MISO    [ junk   ] [data0]  [data1]         first byte is junk
```

Many devices use the top bit of the first byte for read/write, and some use another bit for auto-increment, as ST sensors do. Releasing CS ends the transaction.

There is **no ACK**: the master can't tell whether anyone is listening. There is no addressing either, only CS wires, and all lines are push-pull with no pull-ups needed. A pull-up on CS keeps slaves deselected while the master boots.

> **Terms introduced here**
> - **Register (in a device)**: a numbered storage location inside a sensor or memory chip; the first byte usually says which one.
> - **Auto-increment**: the device moving to the next register automatically after each byte.
> - **Transaction**: one complete exchange, from selecting the device to releasing it.

**STM32F767ZI SPI parameters**

| Parameter | Options / values |
|---|---|
| Instances | SPI1, 4, 5, 6 (APB2) and SPI2, 3 (APB1). SPI1–3 can also run I2S |
| Clock | PCLK / 2…256 (powers of two only), so the requested frequency is rounded down. Up to about 54 Mbit/s on APB2 |
| Mode (CPOL/CPHA) | 0–3: whether the clock idles low or high, and whether data is sampled on the first or second edge. Must match the slave |
| Bit order | MSB or LSB first |
| Data size | 4–16 bits per frame |
| NSS (chip select) | Hardware NSS output, or software CS on any GPIO (most common) |
| Role | Master or slave; full duplex, RX-only, TX-only, or bidirectional on a single data line |
| Extras | Hardware CRC, TI frame mode, 32-bit FIFO, DMA |

> **Terms introduced here**
> - **I2S**: Inter-IC Sound, a serial audio protocol.
> - **PCLK**: the clock of the bus the peripheral is on (PCLK1 = APB1, PCLK2 = APB2).
> - **SPI mode 0–3**: the four combinations of CPOL and CPHA.
> - **NSS**: Negative Slave Select, ST's name for the hardware chip-select pin.
> - **TI mode**: Texas Instruments' variant frame format.
> - **FIFO**: First-In, First-Out buffer, a small queue.

**embassy-rs**

```rust
use embassy_stm32::gpio::{Level, Output, Speed};
use embassy_stm32::spi::{self, BitOrder, Spi, MODE_0};
use embassy_stm32::time::Hertz;

let mut cfg = spi::Config::default();          // non-exhaustive
cfg.frequency = Hertz(1_000_000);
cfg.mode      = MODE_0;                        // MODE_0..MODE_3 (CPOL/CPHA)
cfg.bit_order = BitOrder::MsbFirst;
// also: miso_pull, gpio_speed, nss_output_disable

// SPI1: SCK PA5, MOSI PA7, MISO PA6
let mut spi = Spi::new_blocking(p.SPI1, p.PA5, p.PA7, p.PA6, cfg);
let mut cs  = Output::new(p.PD14, Level::High, Speed::VeryHigh);   // software CS, idle high

// Read register 0x0F (WHO_AM_I-style): command byte, then one dummy
let mut buf = [0x80 | 0x0F, 0x00];
cs.set_low();
spi.blocking_transfer_in_place(&mut buf).unwrap();
cs.set_high();
let who_am_i = buf[1];                         // buf[0] is the junk byte
```

The async version takes DMA streams and their interrupts:

```rust
Spi::new(peri, sck, mosi, miso, tx_dma, rx_dma, Irqs, cfg)
```

Then use `transfer(...).await`. To share one bus between several CS lines, `embassy-embedded-hal` provides `SpiDevice` wrappers.

> **Terms introduced here**
> - **WHO_AM_I**: a fixed identification register many sensors have, handy for checking communication works.
> - **HAL**: Hardware Abstraction Layer, a library that hides register details. `embassy-embedded-hal` adds bus-sharing helpers.

### I2C

**How it works.** It uses two open-drain wires shared by everyone, **SDA** (data) and **SCL** (clock), each with a pull-up resistor. The master starts every transaction:

```
Read reg 0x28:   [S] addr+W  0x28  [Sr] addr+R  ← data … [NACK] [P]
Write reg 0x20:  [S] addr+W  0x20  0x01                    [P]
                  S = START, Sr = repeated START, P = STOP; each byte is followed by an ACK bit
```

> **Terms introduced here**
> - **I2C (I²C)**: Inter-Integrated Circuit, a two-wire bus.
> - **SDA / SCL**: Serial DAta / Serial CLock.
> - **START / STOP**: SDA falling / rising while SCL is high, marking the start / end of a transaction.
> - **Repeated START (Sr)**: a new START without a STOP in between, used to switch from writing to reading.
> - **W / R bit**: the bit after the address: 0 = write, 1 = read.
> - **NACK**: Not ACKnowledge, SDA left high in the ACK slot.

1. **The 7-bit address** picks the chip. A device that doesn't exist doesn't ACK, so the master sees a **NACK**.
2. **By convention, the first data byte is a register offset** (the device's register pointer). Larger memories use a 2-byte offset, for example `I2C_MEMADD_SIZE_16BIT` for a 24LC256 EEPROM. The offset size is set by the device, not by I2C.
3. **The slave never speaks unprompted.** To signal "new data ready" it needs a separate GPIO interrupt line.

> **Terms introduced here**
> - **Register offset / pointer**: the number selecting which register inside the device to access.
> - **EEPROM**: Electrically Erasable Programmable Read-Only Memory, a small memory chip that keeps its data without power.

**Why pull-ups are required.** Every device's outputs are open-drain: they can only pull low. The pull-up is the only thing that makes a line high, and the wired-AND it creates is what makes these features work:

- **ACK:** the receiver pulls SDA low.
- **Clock stretching:** a slow slave holds SCL low.
- **Multi-master arbitration:** a master that lets go but sees the line low knows another master is sending.

> **Terms introduced here**
> - **Clock stretching**: a slave holding SCL low to make the master wait.

**Sizing the pull-ups.**

- **Maximum value, from rise time.** The pull-up must charge the bus capacitance quickly enough: about 1000 ns at 100 kHz, 300 ns at 400 kHz.
- **Minimum value, from sink current.** A device must be able to pull the line low, guaranteed at about 3 mA. At 3.3 V that is around 1 kΩ.
- **Typical values:** 4.7 kΩ at 100–400 kHz, 2.2 kΩ for long buses or 1 MHz. The internal ~40 kΩ pull-ups are only enough for very short, slow buses.

> **Terms introduced here**
> - **Rise time**: how long a line takes to go from low to high.
> - **Bus capacitance**: the total capacitance of all the wires and pins on the bus.

**STM32F767ZI I2C parameters**

| Parameter | Options / values |
|---|---|
| Instances | I2C1–I2C4 |
| Speed | Standard 100 kHz, Fast 400 kHz, Fast-mode Plus 1 MHz (with FM+ pin drive) |
| Timing | `TIMINGR` (prescaler, SCL high/low, setup/hold). Embassy computes it from `frequency` |
| Addressing | 7-bit or 10-bit; as a slave, dual own addresses with masks |
| Filters | Analog and programmable digital noise filters |
| Features | Clock stretching (can be disabled in slave mode), SMBus/PMBus (PEC, alert, timeouts), wakeup from Stop mode, DMA |
| Electrical | Open-drain outputs plus **external pull-ups**, up to about 400 pF bus capacitance |

> **Terms introduced here**
> - **FM+**: Fast-mode Plus (1 MHz), which needs pins with stronger drive.
> - **`TIMINGR`**: the I2C TIMING Register.
> - **Setup / hold time**: how long data must be stable before / after a clock edge.
> - **Mask**: bits to ignore when matching an address or ID.
> - **SMBus / PMBus**: System / Power Management Bus, stricter protocols built on I2C. **PEC**: Packet Error Checking, an SMBus checksum byte.
> - **Stop mode**: a low-power sleep state of the MCU.

**embassy-rs**

```rust
use embassy_stm32::i2c::{self, I2c};
use embassy_stm32::time::Hertz;

let mut cfg = i2c::Config::default();          // non-exhaustive
cfg.frequency   = Hertz(400_000);
cfg.sda_pullup  = false;                       // internal pull-ups: only without external ones
cfg.scl_pullup  = false;
// also: gpio_speed, timeout

// I2C1: SCL PB8, SDA PB9 (Arduino D15/D14)
let mut i2c = I2c::new_blocking(p.I2C1, p.PB8, p.PB9, cfg);

const ADDR: u8 = 0x48;                         // 7-bit address
i2c.blocking_write(ADDR, &[0x20, 0x01]).unwrap();          // write reg 0x20 = 0x01

let mut data = [0u8; 2];
i2c.blocking_write_read(ADDR, &[0x28], &mut data).unwrap(); // write offset, repeated START, read 2
```

The async version has the signature

```rust
I2c::new(peri, scl, sda, tx_dma, rx_dma, Irqs, cfg)
```

where `Irqs` binds the I2C event and error interrupts plus both DMA streams. It provides `write`, `read`, `write_read` and `transaction(...).await`. Slave and multi-master operation is available through `into_slave_multimaster`.

### SPI vs I2C at a glance

| | SPI | I2C |
|---|---|---|
| Wires | SCK, MOSI, MISO + 1 CS per slave | SDA, SCL (shared) |
| Selecting a device | CS pin | 7-bit address |
| Direction | Full duplex | Half duplex |
| Speed | Tens of Mbit/s | 0.1–1 Mbit/s |
| Acknowledgement | None | ACK per byte |
| Electrical | Push-pull | Open-drain + pull-ups |
| Masters | 1 | 1, or several with arbitration |
| Typical uses | Flash, SD cards, displays, fast ADCs, radios | Sensors, EEPROMs, RTCs, configuration |

> **Terms introduced here**
> - **Flash**: non-volatile memory (keeps data without power), here as an external chip.
> - **SD card**: Secure Digital memory card.
> - **RTC**: Real-Time Clock, a chip that keeps the time of day.

---

## 8. CAN: a broadcast bus

**CAN** is designed for many equal nodes on one long, noisy bus, such as in a car.

> **Terms introduced here**
> - **CAN**: Controller Area Network.

### How it works

**The physical layer.** All nodes share one **differential pair**, CAN_H and CAN_L, with a 120 Ω terminating resistor at each end. Each node needs a **transceiver** (such as an SN65HVD230 or TJA1050) between the MCU's TX/RX pins and the bus; the Nucleo board doesn't have one.

- **Dominant (0):** a transmitter drives the two lines apart.
- **Recessive (1):** nobody drives, so the lines rest at the same voltage.
- **The key rule: any single dominant bit makes the whole bus dominant.** As with I2C, 0 always wins.

> **Terms introduced here**
> - **Physical layer**: the electrical side of a protocol: wires, voltages, connectors.
> - **CAN_H / CAN_L**: CAN High and CAN Low, the two wires of the pair.
> - **Terminating resistor**: a resistor at each end of the bus (120 Ω for CAN) that stops signals reflecting back along the cable.
> - **SN65HVD230 / TJA1050**: common 3.3 V / 5 V CAN transceiver chips.
> - **Dominant / recessive**: the driven level that always wins (0) / the undriven resting level (1).

**No addresses.** The **identifier** (11-bit standard or 29-bit extended) says *what* a message is ("0x120 = engine RPM"), not who it is for.

```
| SOF | ID 11/29 | RTR | DLC | data 0–8 bytes | CRC 15 | ACK | EOF |
```

> **Terms introduced here**
> - **Identifier (ID)**: the number describing a message's content; a lower ID has higher priority. Standard = 11 bits (CAN 2.0A), extended = 29 bits (CAN 2.0B).
> - **SOF / EOF**: Start Of Frame / End Of Frame.
> - **RTR**: Remote Transmission Request, a frame asking another node to send data.
> - **DLC**: Data Length Code, the number of data bytes (0–8).
> - **RPM**: Revolutions Per Minute.

1. **Every node receives every frame.** That is what makes it broadcast.
2. **Hardware acceptance filters** in each controller keep only the IDs that node cares about. Everything else is dropped without waking the CPU.

> **Terms introduced here**
> - **Acceptance filter**: hardware that compares each received ID against a pattern and keeps only matches.
> - **Controller**: here, the CAN peripheral inside the MCU (as opposed to the transceiver chip).

**Arbitration.** Any node may start when the bus has been idle for 11 recessive bits. While sending the ID, each transmitter reads the bus back. If it sends a 1 but reads a 0, a frame with a **lower ID** is being sent, so it stops immediately and retries later.

- **A lower ID means a higher priority.**
- **Nothing is lost.** The winning frame continues undamaged.
- **Every ID must have exactly one sender.**

**Reliability.**

- **ACK:** every correct receiver drives the ACK slot dominant, so the sender learns that *at least one* node got the frame.
- **CRC:** every receiver checks the 15-bit CRC.
- **Error frames:** any node that detects an error destroys the frame for *everyone*, and the sender retransmits automatically. So either all nodes get a frame or none do.
- **Fault confinement:** a misbehaving node's error counters push it to error-passive and then **bus-off**, which takes it off the bus.

> **Terms introduced here**
> - **ACK slot**: the bit in each frame where receivers confirm reception.
> - **Fault confinement**: CAN's rules for isolating a faulty node.
> - **Error counters (TEC / REC)**: Transmit / Receive Error Counters, which rise with errors and fall with successes.
> - **Error-active / error-passive / bus-off**: normal / restricted (can't destroy others' frames) / disconnected from the bus.

**Hearing other nodes.**

- **In firmware,** frames from other nodes arrive in your RX FIFOs. Your own frames don't come back unless loopback mode is on.
- **Status bits** report bus activity: `MSR.RXM` means the controller is receiving now, `TSR.ALSTx` means a frame lost arbitration, and the `ESR` counters track errors.
- **Waiting and retrying are automatic.** The controller waits for an idle bus and retries after losing arbitration, without the CPU.

> **Terms introduced here**
> - **Loopback mode**: the controller receives its own transmissions internally, for testing.
> - **`MSR` / `RXM`**: Master Status Register / its "ReCeive Mode" bit.
> - **`TSR` / `ALSTx`**: Transmit Status Register / "Arbitration LoST" bit for mailbox x.
> - **`ESR`**: Error Status Register.

### Bit timing

There is no clock wire. Every node is set to the same bit rate and re-syncs on recessive-to-dominant edges. The bit is divided into **time quanta** (tq):

```
tq = (BRP) / f_PCLK1                 bit = SYNC(1 tq) + BS1 + BS2
sample point = (1 + BS1) / (1 + BS1 + BS2)      ≈ 87.5 % is typical

Example, 500 kbit/s from 54 MHz:  BRP = 6 → tq = 111 ns;  1 + 15 + 2 = 18 tq = 2 µs
                                  sample point = 16/18 ≈ 89 %
```

**SJW** (synchronisation jump width, 1–4 tq) sets how far a node may stretch or shorten a bit to re-sync.

> **Terms introduced here**
> - **Time quantum (tq)**: the smallest time unit within one CAN bit.
> - **BRP**: Baud Rate Prescaler, the clock divider that sets the length of tq.
> - **SYNC / BS1 / BS2**: the synchronisation segment / Bit Segment 1 (before the sample point) / Bit Segment 2 (after it).
> - **Sample point**: where inside each bit the level is read.
> - **SJW**: Synchronisation Jump Width.

### STM32F767ZI bxCAN parameters

| Parameter | Options / values |
|---|---|
| Instances | CAN1 (master), CAN2 (slave, shares CAN1's 28 filter banks; `CAN2SB` splits them), CAN3 (independent, 14 filter banks) |
| Protocol | CAN 2.0A (11-bit IDs) and 2.0B (29-bit IDs), up to 1 Mbit/s. Classic CAN, not FD |
| Clock | APB1 (54 MHz) |
| Bit timing (`BTR`) | Prescaler (BRP), BS1, BS2, SJW |
| TX | 3 mailboxes, sent by ID priority or in FIFO order (`TXFP`) |
| RX | 2 FIFOs × 3 messages, with locked or overwrite behaviour on overrun (`RFLM`) |
| Filters | 14 or 28 banks; 32- or 16-bit scale; ID-mask or ID-list mode; each assigned to FIFO0 or FIFO1 |
| Test modes | Loopback (`LBKM`), silent (`SILM`), and both together for self-test |
| Other | Automatic retransmission (can be disabled with `NART`), auto bus-off recovery (`ABOM`), auto wake-up (`AWUM`), time-triggered mode with timestamps (`TTCM`) |
| Interrupts | TX, RX0, RX1, SCE (status change and errors) |

> **Terms introduced here**
> - **bxCAN**: Basic Extended CAN, ST's CAN controller.
> - **Master / slave (CAN1 / CAN2)**: here only means CAN2 borrows CAN1's filter hardware; on the bus all nodes are equal.
> - **Filter bank / `CAN2SB`**: one group of filter registers / CAN2 Start Bank, where the shared banks split between CAN1 and CAN2.
> - **CAN FD**: CAN with Flexible Data rate (up to 64 data bytes), not supported by bxCAN.
> - **`BTR`**: Bit Timing Register.
> - **Mailbox**: a TX slot holding one frame waiting to be sent.
> - **`TXFP`**: Transmit FIFO Priority. **`RFLM`**: Receive FIFO Locked Mode (keep old messages on overrun).
> - **ID-mask / ID-list mode**: a filter that matches IDs under a mask / matches exact listed IDs.
> - **`LBKM` / `SILM`**: LoopBacK Mode / SILent Mode (listen without driving the bus).
> - **`NART` / `ABOM` / `AWUM` / `TTCM`**: No Automatic ReTransmission / Automatic Bus-Off Management / Automatic WakeUp Mode / Time-Triggered Communication Mode.
> - **Timestamp**: the time a frame was received, recorded by hardware.
> - **SCE**: Status Change / Error interrupt.

### embassy-rs

```rust
use embassy_stm32::can::filter::Mask32;
use embassy_stm32::can::frame::Frame;
use embassy_stm32::can::{
    Can, Fifo, Rx0InterruptHandler, Rx1InterruptHandler, SceInterruptHandler,
    StandardId, TxInterruptHandler,
};
use embassy_stm32::bind_interrupts;
use embassy_stm32::peripherals::CAN1;

bind_interrupts!(struct Irqs {
    CAN1_TX  => TxInterruptHandler<CAN1>;
    CAN1_RX0 => Rx0InterruptHandler<CAN1>;
    CAN1_RX1 => Rx1InterruptHandler<CAN1>;
    CAN1_SCE => SceInterruptHandler<CAN1>;
});

// CAN1: RX PD0, TX PD1 (to an external transceiver)
let mut can = Can::new(p.CAN1, p.PD0, p.PD1, Irqs);

// Acceptance filter: bank 0, accept everything into FIFO0
can.modify_filters().enable_bank(0, Fifo::Fifo0, Mask32::accept_all());

// Bit rate + test modes (enters init mode)
can.modify_config()
    .set_loopback(false)     // true + silent(true) = self-test without a bus
    .set_silent(false)
    .set_bitrate(500_000);   // embassy computes BRP/BS1/BS2 from the APB1 clock

can.enable().await;          // waits for 11 recessive bits (bus idle)

// Transmit: waits if all 3 mailboxes are full
let frame = Frame::new_data(StandardId::new(0x123).unwrap(), &[0xDE, 0xAD, 0xBE, 0xEF]).unwrap();
can.write(&frame).await;

// Receive: waits for a frame that passed the filters
match can.read().await {
    Ok(env) => { let _id = env.frame.id(); let _data = env.frame.data(); let _ts = env.ts; }
    Err(_bus_error) => { /* error counters / bus-off handling */ }
}
```

Other useful methods:

- `try_write` and `try_read`: non-blocking versions.
- `set_tx_fifo_scheduling(true)`: send in queue order instead of by ID priority.
- `split()`: separate TX and RX halves, for use in different tasks.
- `buffered(...)`: software queues larger than the hardware mailboxes and FIFOs.

> **Terms introduced here**
> - **Init mode**: the controller's configuration state, in which it doesn't take part in bus traffic.
> - **Envelope**: embassy's received-frame wrapper (the frame plus its timestamp `ts`).
> - **Task**: an independent async function run by the embassy executor.

---

## Summary

| Interface | Wires | Timing | Who talks | Selecting the receiver | Feedback |
|---|---|---|---|---|---|
| GPIO | 1 per signal | — | One driver | — | — |
| ADC | 1 per channel | Sampling instants | — | Mux channel | — |
| UART | TX + RX | Agreed bit rate | Both, one wire each | Point-to-point | None |
| USART (sync) | TX + RX + CK | Clock wire | Master clocks | Point-to-point | None |
| SPI | SCK, MOSI, MISO, CS×n | Master's clock | 1 master | CS pin | None |
| I2C | SDA, SCL + pull-ups | Master's clock | Masters, with arbitration | 7/10-bit address | ACK per byte |
| CAN | CAN_H/CAN_L + transceivers | Agreed rate, re-sync on edges | Anyone, with arbitration by ID | Nobody: broadcast + filters | ACK, CRC, error frames, retransmission |

---

## Glossary: every acronym and key term

Terms are grouped by topic. Register and bit names are written in `code` and belong to the STM32F767ZI reference manual (RM0410).

### Electricity and electronics

| Term | Meaning |
|---|---|
| **Voltage (V)** | The difference in electrical "pressure" between two points, measured in **volts**. It pushes charge. Always measured *relative to* something, usually GND |
| **Current (I)** | The amount of charge flowing past a point per second, measured in **amperes (A)**. mA = milliamp (1/1000 A), µA = microamp (1/1,000,000 A) |
| **Resistance (R)** | How strongly something opposes current, measured in **ohms (Ω)**. kΩ = 1000 Ω, MΩ = 1,000,000 Ω |
| **Ohm's law** | V = I × R |
| **Resistivity (ρ, "rho")** | A property of a material saying how strongly it resists current, independent of shape |
| **Electron** | The negatively charged particle that actually moves in a metal wire |
| **Conventional current** | Current drawn as flowing from + to −. Electrons really move the opposite way, from − (GND) to + |
| **Drift velocity** | The slow average speed of electrons along a wire (fractions of a mm/s) |
| **Electric field (E)** | The push on each charge, E = V / d (volts per metre), where d is the distance |
| **Kirchhoff's junction (current) law** | Current into a node = current out of it |
| **Kirchhoff's loop (voltage) law** | Voltage rises and drops around a closed loop add up to zero |
| **Node / junction** | A point where two or more wires or components meet |
| **Voltage divider** | Two resistors in series that split a voltage: V_out = V_in × R2 / (R1 + R2) |
| **Short circuit** | A near-zero-resistance path between a supply and GND, causing a huge current |
| **Open circuit** | A broken path; no current can flow |
| **Capacitance (C)** | The ability to store charge, measured in **farads (F)**. pF = picofarad (10⁻¹² F). Every wire and pin has a few pF |
| **Capacitor** | A component that stores charge between two plates |
| **RC time constant** | R × C, the time for a capacitance to charge or discharge most of the way through a resistance |
| **Impedance** | The general word for opposition to current (resistance plus effects of capacitance) |
| **High impedance (high-Z)** | So much resistance that almost no current flows; how an input or an undriven pin behaves |
| **Transistor** | An electronic switch or amplifier |
| **MOSFET (MOS)** | Metal-Oxide-Semiconductor Field-Effect Transistor, the switch inside every digital pin. **N-MOS** connects to GND when on; **P-MOS** connects to the supply when on |
| **On-resistance** | The small resistance of a transistor when switched on (tens of Ω for a GPIO output) |
| **Diode / protection diode** | A one-way valve for current. Pins have them to clamp voltages above VDD or below GND |
| **LED** | Light-Emitting Diode. Needs a series resistor to limit current |
| **Transceiver** | A chip that converts between the MCU's logic levels and a bus's electrical signals (e.g. CAN) |
| **Termination resistor** | A resistor at each end of a bus (120 Ω for CAN) that stops signal reflections |

### Supplies, levels and pins

| Term | Meaning |
|---|---|
| **GND** | Ground, the 0 V reference that all other voltages are measured against |
| **VDD** | The positive supply voltage of a chip (3.3 V on the Nucleo-F767ZI) |
| **VSS** | Another name for the chip's ground |
| **Rail** | A supply line, e.g. "the 3.3 V rail" or "the GND rail" |
| **Logic level** | The voltage that stands for 0 (low) or 1 (high) |
| **High / Low** | Logic 1 (near VDD) / logic 0 (near GND) |
| **VIH / VIL** | Input voltage High / Low: the thresholds above which an input reads 1, and below which it reads 0 |
| **VOH / VOL** | Output voltage High / Low: the levels an output guarantees when driving 1 or 0 |
| **Noise margin** | The gap between an output's guaranteed level and the input's threshold |
| **Hysteresis** | A small gap between the rising and falling switching thresholds, so noise doesn't cause flicker |
| **Schmitt trigger** | The input circuit that provides hysteresis |
| **FT (five-volt tolerant)** | A pin that can safely accept up to 5 V even though the chip runs at 3.3 V |
| **Level shifter** | A circuit that converts between different logic voltages (e.g. 3.3 V ↔ 5 V) |
| **Back-powering** | An unpowered chip being partly powered through its I/O pins via protection diodes |

### GPIO

| Term | Meaning |
|---|---|
| **GPIO** | General-Purpose Input/Output, a pin software can configure as input or output |
| **I/O** | Input/Output |
| **Input** | A pin that reads the voltage on it |
| **Output** | A pin that drives a voltage onto the wire |
| **Push-pull** | Output type that actively drives both high (to VDD) and low (to GND) |
| **Open-drain** | Output type that can only pull low or let go; a pull-up provides the high |
| **Pull-up / pull-down resistor** | A weak resistor to VDD / GND that sets a wire's level when nothing drives it |
| **Floating** | A wire connected to nothing that sets its voltage; it reads random values |
| **Contention** | Two outputs driving opposite levels onto the same wire (a short circuit) |
| **Wired-AND** | Several open-drain outputs on one line: it is high only if *all* let go |
| **Slew rate / output speed** | How fast an output's edges rise and fall |
| **Alternate function (AF)** | Handing a pin to a peripheral (UART, SPI, …) instead of software control. AF0–AF15 select which one |
| **Analog mode** | Pin setting that disconnects the digital circuitry so the ADC sees the raw voltage |
| **`MODER`** | Mode register: input, output, alternate function, analog |
| **`OTYPER`** | Output type register: push-pull or open-drain |
| **`OSPEEDR`** | Output speed register |
| **`PUPDR`** | Pull-up/pull-down register |
| **`IDR`** | Input Data Register: the actual voltage level on each pin, as 0/1 |
| **`ODR`** | Output Data Register: the level each output should drive |
| **`BSRR`** | Bit Set/Reset Register: sets or clears single output pins atomically |
| **`LCKR`** | Lock register: freezes a pin's configuration |
| **`AFRL` / `AFRH`** | Alternate Function Register Low/High (pins 0–7 / 8–15) |
| **EXTI** | EXTended Interrupt/event controller: raises an interrupt on a pin edge |
| **Edge (rising / falling)** | A change from 0→1 / 1→0 |
| **Debounce** | Filtering the rapid bouncing of a mechanical button contact |

### Microcontroller, clocks and software

| Term | Meaning |
|---|---|
| **MCU** | Microcontroller Unit: CPU, memory and peripherals on one chip |
| **STM32F767ZI** | ST's Cortex-M7 MCU, 216 MHz, 2 MB flash, 144-pin package ("Z" = 144 pins, "I" = 2 MB) |
| **Cortex-M7** | The Arm CPU core inside the F767 |
| **Nucleo-F767ZI** | ST's development board for this chip |
| **ST-LINK** | The programmer/debugger built into Nucleo boards |
| **VCP** | Virtual COM Port: the ST-LINK presents USART3 to your PC as a serial port over USB |
| **Peripheral** | A hardware block inside the MCU (GPIO, ADC, UART, SPI, I2C, CAN, timers…) |
| **Register** | A memory-mapped location that configures or reports a peripheral |
| **Bit / byte** | A single 0/1 / a group of 8 bits |
| **LSB / MSB** | Least / Most Significant Bit (or Byte): the lowest / highest-value position |
| **Hz, kHz, MHz** | Hertz: cycles per second. kHz = 1000, MHz = 1,000,000 |
| **Clock** | A regular square wave that times a circuit |
| **HSI** | High-Speed Internal oscillator (16 MHz RC oscillator inside the chip, ±1 %) |
| **HSE** | High-Speed External oscillator (an external crystal, very accurate) |
| **RC oscillator** | A clock made from a resistor and capacitor: cheap, less accurate |
| **Crystal** | A quartz resonator giving a very stable clock |
| **PLL** | Phase-Locked Loop: multiplies a clock up (e.g. 8 MHz → 216 MHz) |
| **RCC** | Reset and Clock Control: the peripheral that configures clocks |
| **AHB** | Advanced High-performance Bus: the fast internal bus |
| **APB1 / APB2** | Advanced Peripheral Bus 1 / 2: slower buses peripherals hang off (54 / 108 MHz max on the F767) |
| **PCLK1 / PCLK2** | The clock frequency of APB1 / APB2 |
| **Prescaler / divider** | Divides a clock down to a lower frequency |
| **Interrupt / IRQ** | Interrupt ReQuest: hardware signalling the CPU to run a handler |
| **NVIC** | Nested Vectored Interrupt Controller: the Cortex-M interrupt controller |
| **ISR / handler** | Interrupt Service Routine: the code run on an interrupt |
| **Polling** | Repeatedly checking a flag in software instead of using interrupts |
| **DMA** | Direct Memory Access: hardware that copies data between peripherals and RAM without the CPU |
| **DMA stream / channel** | One of the DMA controller's independent transfer engines |
| **FIFO** | First-In, First-Out buffer: a queue |
| **Flag** | A status bit a peripheral sets (e.g. "data ready") |
| **Datasheet / reference manual** | The chip's electrical specs / its full register description |
| **HAL** | Hardware Abstraction Layer: a library that hides register details |
| **Rust** | The programming language used in the examples |
| **embassy / embassy-rs** | An async Rust framework for embedded systems; `embassy-stm32` is its STM32 HAL |
| **Crate / Cargo** | A Rust library / Rust's build tool and package manager |
| **Cargo feature** | A compile-time option, here selecting the chip (`stm32f767zi`) |
| **async / await** | Rust syntax for code that waits (e.g. for an interrupt) without blocking the CPU |
| **Blocking** | Code that busy-waits until an operation finishes |
| **Executor** | embassy's scheduler that runs async tasks |
| **`Peri`** | embassy's wrapper type for an owned peripheral or pin |
| **`bind_interrupts!`** | embassy macro that connects hardware interrupts to driver handlers |
| **Non-exhaustive struct** | A Rust struct you can't build literally; start from `Default::default()` and set fields |

### Analog and ADC

| Term | Meaning |
|---|---|
| **Analog** | A continuously variable voltage |
| **Digital** | Represented as discrete numbers (ultimately 0s and 1s) |
| **ADC** | Analog-to-Digital Converter: turns a voltage into a number |
| **DAC** | Digital-to-Analog Converter: turns a number into a voltage (used inside a SAR ADC) |
| **SAR** | Successive Approximation Register: ADC type that finds the value by binary search |
| **Sigma-delta (ΣΔ)** | High-precision, slower ADC type that oversamples and filters |
| **Flash / pipeline ADC** | Very fast ADC types (all comparators at once / in stages) |
| **Comparator** | A circuit that outputs 1 if one input is higher than the other |
| **Resolution (n bits)** | How many steps the range is divided into: 2ⁿ |
| **Quantisation (error)** | Rounding a voltage to the nearest step (up to half a step of error) |
| **VREF / VREF+** | Reference voltage: the full-scale value the ADC compares against |
| **VREFINT** | Internal reference voltage channel, used to calibrate readings |
| **VBAT** | Battery-backup supply pin, measurable by the ADC |
| **Channel (INx)** | One ADC input; ADC123_IN3 means channel 3 on ADC1, 2 and 3 |
| **Analog mux** | Multiplexer: a switch selecting which channel feeds the ADC |
| **Sample and hold** | Capturing the input on a capacitor and freezing it during conversion |
| **Sampling time** | How long the sampling capacitor is connected to the input |
| **Sampling rate / SPS / MSPS** | Samples per second / million samples per second |
| **Nyquist rule** | Sample at least twice the highest frequency in the signal |
| **Aliasing** | Fast signals appearing as false slow ones when sampled too slowly |
| **Effective bits (ENOB)** | Effective Number Of Bits: resolution actually achieved after noise |
| **Ratiometric** | An output that scales with the supply voltage |
| **Scan mode** | Converting a sequence of channels automatically |
| **Continuous / single / discontinuous** | Repeat forever / once per start / in chunks per trigger |
| **Regular / injected group** | The normal channel sequence / a high-priority sequence that can interrupt it |
| **Trigger** | The event that starts a conversion (software or a timer) |
| **Analog watchdog** | Hardware that interrupts when a channel leaves a set range |
| **`CR1` / `CR2`** | Control registers 1 / 2 |
| **`RES`** | Resolution bits in `CR1` |
| **`SMPR1` / `SMPR2`** | Sample-time registers |
| **`SQR1`–`SQR3`** | Regular sequence registers (which channels, in which order) |
| **`SWSTART`** | Software start bit |
| **`EXTSEL` / `EXTEN`** | External trigger select / enable and edge |
| **`DR`** | Data Register (holds the result) |
| **`JDR1`–`JDR4`** | Injected data registers |
| **`EOC`** | End Of Conversion flag |
| **`OVR`** | Overrun flag: a result was overwritten before being read |
| **`CCR` / `ADCPRE`** | Common Control Register / ADC clock prescaler bits |
| **Temperature sensor** | Internal channel whose voltage depends on chip temperature |

### Serial communication (general)

| Term | Meaning |
|---|---|
| **Serial** | Sending bits one after another on one wire |
| **Parallel** | Sending many bits at once on many wires |
| **Synchronous** | Has a clock wire telling the receiver when to sample |
| **Asynchronous** | No clock wire; both sides agree on a bit rate in advance |
| **Bit rate / baud** | Bits per second (for UART, baud = bit rate). kbit/s, Mbit/s = thousand, million bits/s |
| **Frame** | One complete unit on the wire (e.g. start bit + data + stop bit) |
| **Full duplex** | Both directions at the same time |
| **Half duplex** | Both directions, but one at a time |
| **Simplex** | One direction only |
| **Point-to-point** | Exactly two devices |
| **Bus** | Shared wires connecting several devices |
| **Master / slave** | The device that starts transfers and drives the clock / the device that responds. (Also called controller/target, host/peripheral) |
| **Multi-master** | More than one device allowed to start transfers |
| **Arbitration** | Deciding who wins when two devices start sending at once |
| **Handshake** | Signals confirming each step (e.g. READY / ACK) |
| **Protocol** | The agreed rules for communicating |
| **Oversampling** | Sampling each bit several times (16× or 8×) to find its middle and reject noise |
| **Idle** | The line's resting state between transfers |

### UART / USART

| Term | Meaning |
|---|---|
| **UART** | Universal Asynchronous Receiver/Transmitter |
| **USART** | Universal Synchronous/Asynchronous Receiver/Transmitter (a UART plus an optional clock pin) |
| **TX / RX** | Transmit / Receive pin |
| **CK** | Clock output pin in USART synchronous mode |
| **Start bit / stop bit** | The 0 that begins a frame / the 1 that ends it |
| **Parity bit** | An optional error-check bit (even or odd number of 1s) |
| **8N1** | 8 data bits, No parity, 1 stop bit |
| **`BRR`** | Baud Rate Register |
| **USARTDIV** | The divider value written to `BRR` |
| **OVER8 / OVER16** | 8× / 16× oversampling mode |
| **Auto-baud** | Hardware measuring the incoming bit rate |
| **RTS / CTS** | Request To Send / Clear To Send: hardware flow-control pins |
| **Flow control** | Pausing the sender when the receiver's buffer is full |
| **RS-485** | A differential, multi-drop serial standard for long distances |
| **DE** | Driver Enable: pin that switches an RS-485 transceiver into transmit |
| **LIN** | Local Interconnect Network: a cheap automotive bus built on UART |
| **IrDA** | Infrared Data Association: infrared serial links |
| **Smartcard mode** | ISO 7816 chip-card protocol support |
| **Framing / noise / overrun error** | Bad stop bit / noisy sample / byte lost because the previous wasn't read |
| **Break** | Holding the line low for longer than a frame |

### SPI

| Term | Meaning |
|---|---|
| **SPI** | Serial Peripheral Interface |
| **SCK** | Serial Clock (driven by the master) |
| **MOSI** | Master Out, Slave In: data from master to slave (also COPI) |
| **MISO** | Master In, Slave Out: data from slave to master (also CIPO) |
| **CS / NSS / SS** | Chip Select / Negative Slave Select / Slave Select: active-low line selecting one slave |
| **CPOL** | Clock POLarity: whether SCK idles low (0) or high (1) |
| **CPHA** | Clock PHAse: whether data is sampled on the first (0) or second (1) clock edge |
| **SPI mode 0–3** | The four CPOL/CPHA combinations |
| **Dummy byte** | A byte sent only to clock data out of the slave |
| **Shift register** | A register that moves bits along one position per clock |
| **Daisy chain** | Slaves connected in series, sharing one CS |
| **I2S** | Inter-IC Sound: an audio serial protocol some SPI blocks support |
| **TI mode** | Texas Instruments' frame format variant |

### I2C

| Term | Meaning |
|---|---|
| **I2C (I²C, IIC)** | Inter-Integrated Circuit: a two-wire bus |
| **SDA** | Serial DAta line |
| **SCL** | Serial CLock line |
| **Address (7-bit / 10-bit)** | The number identifying a device on the bus |
| **R/W bit** | The bit after the address: 0 = write, 1 = read |
| **START (S)** | SDA falling while SCL is high: begins a transaction |
| **STOP (P)** | SDA rising while SCL is high: ends a transaction |
| **Repeated START (Sr)** | A new START without a STOP, e.g. to switch from writing to reading |
| **ACK / NACK** | Acknowledge (receiver pulls SDA low) / Not Acknowledge (SDA left high) |
| **Register offset / pointer** | The first data byte, selecting which register inside the device to access |
| **Auto-increment** | The device moving its pointer to the next register after each byte |
| **Clock stretching** | A slave holding SCL low to make the master wait |
| **Standard / Fast / Fast-mode Plus** | 100 kHz / 400 kHz / 1 MHz speed grades (FM+ = Fast-mode Plus) |
| **`TIMINGR`** | The F7 I2C timing register (SCL high/low times, setup/hold) |
| **SMBus / PMBus** | System / Power Management Bus: stricter protocols built on I2C |
| **PEC** | Packet Error Checking: an SMBus CRC byte |
| **EEPROM** | Electrically Erasable Programmable Read-Only Memory: small non-volatile memory |
| **RTC** | Real-Time Clock chip |
| **I2C mux (TCA9548A)** | A switch chip that connects the master to one of several downstream I2C buses |
| **Bus capacitance** | Total capacitance of all wires and pins on a bus (I2C max ≈ 400 pF) |
| **Rise time** | How long a line takes to go from low to high |

### CAN

| Term | Meaning |
|---|---|
| **CAN** | Controller Area Network: a robust multi-master broadcast bus |
| **bxCAN** | Basic Extended CAN: ST's CAN controller in the F7 |
| **CAN FD** | CAN with Flexible Data rate: up to 64 data bytes, faster data phase (not on the F7) |
| **CAN_H / CAN_L** | The two wires of the differential pair |
| **Differential signalling** | Sending a signal as the *difference* between two wires, cancelling noise |
| **Dominant / recessive** | Logic 0 (driven, always wins) / logic 1 (not driven) |
| **CAN 2.0A / 2.0B** | 11-bit (standard) / 29-bit (extended) identifiers |
| **Identifier (ID)** | Number describing a message's content and priority (lower = higher priority) |
| **SOF** | Start Of Frame bit |
| **RTR** | Remote Transmission Request: a frame asking another node to send data |
| **DLC** | Data Length Code: number of data bytes (0–8) |
| **CRC** | Cyclic Redundancy Check: a checksum detecting corrupted data |
| **ACK slot** | The bit where receivers confirm correct reception |
| **EOF** | End Of Frame |
| **Error frame** | Deliberately broken frame signalling an error to all nodes |
| **Error-active / error-passive / bus-off** | Normal / restricted / disconnected states as a node's error counters rise |
| **TEC / REC** | Transmit / Receive Error Counters |
| **Acceptance filter / filter bank** | Hardware that keeps only matching IDs / one group of filter registers |
| **ID-mask / ID-list mode** | Filter matches IDs under a mask / matches exact listed IDs |
| **Mailbox** | A TX slot holding a frame waiting to be sent (3 on bxCAN) |
| **Time quantum (tq)** | The smallest time unit in a CAN bit |
| **BRP** | Baud Rate Prescaler: divides the clock to make tq |
| **SYNC / BS1 / BS2** | The sync segment / Bit Segment 1 (before the sample point) / Bit Segment 2 (after it) |
| **Sample point** | Where in the bit the level is read (typically ≈ 87.5 %) |
| **SJW** | Synchronisation Jump Width: how far a node may adjust a bit to resync |
| **`BTR`** | Bit Timing Register |
| **`MSR` / `MCR`** | Master Status / Master Control Register |
| **`TSR`** | Transmit Status Register |
| **`ESR`** | Error Status Register |
| **`RXM` / `TXM`** | "Currently receiving" / "currently transmitting" status bits |
| **`ALST`** | Arbitration LoST flag |
| **`LBKM` / `SILM`** | Loop-Back Mode / SILent Mode |
| **`NART`** | No Automatic ReTransmission |
| **`ABOM`** | Automatic Bus-Off Management |
| **`AWUM`** | Automatic WakeUp Mode |
| **`TTCM`** | Time-Triggered Communication Mode |
| **`TXFP`** | Transmit FIFO Priority (send in queue order instead of by ID) |
| **`RFLM`** | Receive FIFO Locked Mode (keep old messages on overrun) |
| **`CAN2SB`** | CAN2 Start Bank: where the shared filter banks split between CAN1 and CAN2 |
| **SCE** | Status Change / Error interrupt |
| **Envelope** | embassy's received-frame wrapper (frame + timestamp) |

### Other terms used in the text

| Term | Meaning |
|---|---|
| **Charge** | The property of electrons (negative) and protons (positive) that makes them push and pull on each other; moving charge is current |
| **Potential** | The voltage at a point relative to GND |
| **Supply** | The source of voltage (battery, USB port, adapter) |
| **Load** | Whatever the circuit powers (resistor, LED, motor…) |
| **Switch** | A component that opens or closes the loop |
| **Loop / circuit** | A closed path that current can flow round |
| **Electrically neutral** | Equal positive and negative charge overall |
| **Resistor** | A component made to have a specific resistance |
| **Series / parallel** | Components one after another on a single path / side by side between the same two nodes |
| **Cross-sectional area (A)** | The area of a wire's cut end; thicker wire = bigger A = lower R |
| **Bicycle-chain picture** | A better analogy than water: every link (electron) moves at the same instant, so current starts everywhere at once |
| **Source / sink current** | An output supplying current out of a pin / absorbing current into it |
| **4–20 mA loop** | Industrial standard sending a measurement as a current between 4 and 20 mA |
| **Noise** | Unwanted small voltage disturbances picked up from the surroundings |
| **Reset** | The state a chip restarts from; STM32 pins come out of reset as inputs |
| **Firmware** | The program running on the MCU |
| **Atomic** | Done in one indivisible step |
| **Ringing** | Overshoot and wobble on a signal caused by very fast edges |
| **Compile time** | Checked when the program is built, before it runs |
| **Instance** | One copy of a peripheral (e.g. ADC1, ADC2, ADC3) |
| **Cycle** | One period of a clock |
| **Timer** | A peripheral that counts clock cycles and fires events at precise intervals |
| **Alignment (ADC)** | Whether a 12-bit result sits at the low or high end of a 16-bit register |
| **Interleaved mode** | Several ADCs taking turns on one signal for a higher combined sample rate |
| **Decoupling** | Small capacitors next to a chip's supply pins that smooth out noise |
| **Trace** | A copper track on a printed circuit board |
| **Source impedance** | The resistance of whatever drives an input |
| **Ring buffer** | A fixed-size buffer that wraps round when full |
| **Hexadecimal (`0x…`)** | Base-16 numbers; `0x55` = binary 01010101 |
| **Bootloader** | A small built-in program that runs at reset and can load new firmware |
| **Host** | The computer at the other end of a link |
| **`.unwrap()`** | Rust: use the result, or stop the program if it was an error |
| **Collision** | Two devices transmitting at the same time |
| **Single-ended** | A signal measured as one wire against GND |
| **Node (bus)** | One device connected to a bus |
| **Broadcast** | Every node receives every message |
| **Physical layer** | The electrical side of a protocol: wires, voltages, connectors |
| **Controller (CAN)** | The CAN peripheral inside the MCU, as opposed to the transceiver chip |
| **Mask** | Bits to ignore when matching an address or ID |
| **Setup / hold time** | How long data must be stable before / after a clock edge |
| **Stop mode** | A low-power sleep state of the MCU |
| **Init mode** | A peripheral's configuration state, not taking part in bus traffic |
| **Task** | An independent async function run by the embassy executor |
| **Timestamp** | The time an event (e.g. a received frame) happened, recorded by hardware |
| **WHO_AM_I** | A fixed identification register in many sensors |
| **Flash** | Non-volatile memory that keeps data without power |
| **SD card** | Secure Digital memory card |
| **RPM** | Revolutions Per Minute |
| **SN65HVD230 / TJA1050** | Common 3.3 V / 5 V CAN transceiver chips |