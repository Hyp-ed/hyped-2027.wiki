Hello!! This is a guide to how to emulate a simple embassy-rs program with renode!

# Installation
**To install Rust:**

Here is the site:

[https://rust-lang.org/tools/install/](https://rust-lang.org/tools/install/)

**To install Renode:**

You can install it on MacOS with [brew](https://brew.sh/)

Or else, you can scroll down to the bottom of this page and select your installation package:
[https://github.com/renode/renode/releases/tag/v1.17.0](https://github.com/renode/renode/releases/tag/v1.17.0)

**To verify if the installation was successful:**
```bash
cargo --version
```
You should see something like:
```bash
cargo 1.91.0 (ea2d97820 2025-10-10)
```


```bash
renode --version
```
You should see something like:
```bash
Renode v1.17.0
  build: 1.17.0+20261005gitab721d88e
  build type: Release
  runtime: .NET 10.0.12
```

# Project setup

In your terminal:
```bash
cargo new renode_test
```

This will create a directory called renode_test. Inside you can find `src/main.rs` and `Cargo.toml`.

# Install packages
Install packages by either:

 - Add the dependencies with `cargo add`. (`cargo install` is for installing command-line tools, not libraries.)

```bash
cargo add embassy-stm32 --features stm32f767zi,memory-x,time-driver-tim2
cargo add embassy-executor --features arch-cortex-m,executor-thread
cargo add embassy-time --features tick-hz-32_768
cargo add cortex-m --features critical-section-single-core
cargo add cortex-m-rt
cargo add panic-halt
```

- edit `Cargo.toml` directly:

```toml
[package]
name = "renode_test"
version = "0.1.0"
edition = "2024"

[dependencies]
embassy-stm32 = { version = "*", features = ["stm32f767zi", "memory-x", "time-driver-tim2"] }
embassy-executor = { version = "*", features = ["arch-cortex-m", "executor-thread"] }
embassy-time = { version = "*", features = ["tick-hz-32_768"] }
cortex-m = { version = "0.7", features = ["critical-section-single-core"] }
cortex-m-rt = "0.7"
panic-halt = "1"

[profile.release]
opt-level = "s"
panic = "abort"
```

What the features do:
- `stm32f767zi` selects the exact chip, so Embassy knows which peripherals, pins and registers exist.
- `memory-x` auto-generates the linker memory layout (flash and RAM addresses and sizes), so you don't write a `memory.x` by hand.
- `time-driver-tim2` makes Embassy use hardware timer TIM2 as its clock for `Timer::after_millis(...)`.
- `tick-hz-32_768` sets Embassy's time resolution to 32,768 ticks per second.
- `critical-section-single-core` provides interrupt-safe locking, which Embassy needs. It's safe here because the chip has one core.

# Change compiling target
By default, `cargo` compiles for the computer you're sitting at (for example x86_64 or Apple Silicon). The microcontroller has a different CPU architecture, so the code has to be cross-compiled for it. First download the Rust standard components for that target:
```bash
rustup target add thumbv7em-none-eabihf
```

Create the file `.cargo/config.toml` and add:
```toml
[build]
target = "thumbv7em-none-eabihf"   

[target.thumbv7em-none-eabihf]
rustflags = ["-C", "link-arg=-Tlink.x"]
```

The target name breaks down like this:
- `thumbv7em` is the ARMv7E-M architecture with the Thumb-2 instruction set, which is what Cortex-M4 and Cortex-M7 cores use. The STM32F767ZI has a Cortex-M7.
- `none` means no operating system.
- `eabi` is the embedded application binary interface.
- `hf` means hardware floating point. The chip has an FPU, and this target uses it.


# The code

Edit the file `src/main.rs`:
```rust
#![no_std]
#![no_main]

use embassy_executor::Spawner;
use embassy_stm32::usart::{Config, Uart};
use embassy_time::Timer;
use panic_halt as _; // on panic, just halt the CPU

#[embassy_executor::main]
async fn main(_spawner: Spawner) {
    // Initialize clocks and peripherals with default settings
    // (default clock is the internal 16 MHz HSI oscillator).
    let p = embassy_stm32::init(Default::default());

    // Blocking UART avoids DMA, which Renode may not model fully.
    // Argument order: peripheral, RX pin, TX pin, config.
    // USART3 on PD8/PD9 is the ST-Link virtual COM port on the Nucleo-F767ZI.
    let mut uart = Uart::new_blocking(p.USART3, p.PD9, p.PD8, Config::default()).unwrap();

    let mut n: u32 = 0;
    loop {
        // Format a number by hand to avoid pulling in core::fmt/defmt.
        // We fill the buffer from the end, one decimal digit at a time.
        let mut buf = [0u8; 10];
        let mut i = buf.len();
        let mut v = n;
        loop {
            i -= 1;
            buf[i] = b'0' + (v % 10) as u8;
            v /= 10;
            if v == 0 {
                break;
            }
        }

        // Send "tick ", then the digits, then a newline over the serial port.
        // The .unwrap() panics (and halts) if the UART reports an error.
        uart.blocking_write(b"tick ").unwrap();
        uart.blocking_write(&buf[i..]).unwrap();
        uart.blocking_write(b"\r\n").unwrap();

        n += 1;

        // Async sleep: the executor sleeps the CPU until TIM2 wakes it.
        Timer::after_millis(500).await;
    }
}
```

# Run with renode

This compiles your program for the ARM target and links it into an ELF file at `target/thumbv7em-none-eabihf/release/renode_test`. ELF is the executable format Renode loads, and it contains the code plus the addresses where each piece belongs. `--release` turns on optimizations. Debug builds are much larger and slower, and can overflow the chip's flash.
```bash
cargo build --release
```

A `.repl` file describes hardware to Renode. Embassy's time driver depends on TIM2 being a 32-bit timer that runs at the clock speed the firmware expects and fires interrupt 28 on the NVIC. This file overrides the platform's default TIM2 so it matches.

Create and write file `tim2.repl`
```
timer2: Timers.STM32_Timer @ sysbus 0x40000000
    frequency: 16000000
    initialLimit: 0xFFFFFFFF
    -> nvic@28
```

- `0x40000000` is TIM2's register address.
- `frequency: 16000000` matches the 16 MHz HSI clock.
- `initialLimit: 0xFFFFFFFF` makes it count over the full 32-bit range.
- `-> nvic@28` connects its interrupt to the interrupt controller. TIM2 is IRQ 28 on this chip.

A `.resc` file is a Renode script, a list of monitor commands run in order. Put comments on their own lines to be safe.

Create and write file `run.resc`
```
# Make peripheral names like "usart3" and "cpu" usable without the prefix
using sysbus

# Create a new virtual machine called "f7"
mach create "f7"

# Load the board: CPU, memory, UARTs, etc.
machine LoadPlatformDescription @platforms/boards/nucleo_f767zi.repl
# or: @platforms/boards/stm32f7_discovery-bb.repl

# Override TIM2 with our own definition
machine LoadPlatformDescription @tim2.repl

# Open a window showing everything written to USART3 (the Nucleo's console)
showAnalyzer usart3

# Load the compiled program into the virtual flash
sysbus LoadELF @target/thumbv7em-none-eabihf/release/renode_test

# Only if it fails to boot: point the CPU at the vector table in flash
sysbus.cpu VectorTableOffset 0x08000000

# Start the simulation
start
```

Run
```renode run.resc```

A USART3 window opens and should print:

```
tick 0
tick 1
tick 2
...
```
