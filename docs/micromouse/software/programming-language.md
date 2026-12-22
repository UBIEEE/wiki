---
title: MicroMouse Programming Language
---

# Programming Language

Most MicroMouse robots are programmed in C or C++, because almost every MCU supports them. You can use any other language that compiles for your MCU's architecture, as long as you have a way to control its peripherals (GPIO pins, timers, ADCs, etc.).

__If you are not sure, use C++.__ It is what we use in our [example firmware project](https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample), and it works on every MCU recommended on the [Microcontroller](../modules/microcontroller.md) page.

## What Each MCU Supports

Your MCU's manufacturer will almost certainly provide a C API (often called an SDK or HAL) to control the MCU's peripherals. Other languages are usually supported by the community instead.

| MCU | Official SDK | Other popular options |
| --- | --- | --- |
| Arduino | [Arduino core](https://docs.arduino.cc/language-reference/) (C++) | |
| Raspberry Pi Pico | [Pico SDK](https://github.com/raspberrypi/pico-sdk) (C/C++), [MicroPython](https://micropython.org/) | Arduino core, Rust ([rp-hal](https://github.com/rp-rs/rp-hal)) |
| STM32 | [STM32Cube HAL](https://www.st.com/en/embedded-software/stm32cube-mcu-mpu-packages.html) (C) | Arduino core ([STM32duino](https://github.com/stm32duino/Arduino_Core_STM32)), Rust ([stm32-rs](https://github.com/stm32-rs/stm32-rs)) |
| ESP32 | [ESP-IDF](https://github.com/espressif/esp-idf) (C/C++) | Arduino core, MicroPython, Rust ([esp-hal](https://github.com/esp-rs/esp-hal)) |

## C vs. C++

C++ is almost a superset of C, so C++ code can call C APIs like the STM32 HAL without any extra work. C++ also adds features that help keep a large project organized:

- Classes and namespaces for grouping your code into [subsystems](code-organization.md).
- `constexpr` constants instead of `#define` macros, so that constants have types and are checked by the compiler.
- A large standard library with useful data types: `std::array`, `std::vector`, `std::string`, `std::map`, etc.

C is a fine choice if you already know it well, and the code organization advice on this site applies to both languages.

To call C++ functions from C code, such as the `main.c` file that STM32CubeMX generates, declare them inside an `extern "C"` block in a header file. See [`Robot.h`](https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample/blob/main/firmware/include/MicroMouse/Robot.h) in the example project.

### Writing C++ for an MCU

An MCU has much less memory than your computer and no operating system to clean up after you, so embedded C++ looks a little different from the C++ you might write in class:

- Avoid dynamic memory allocation (`new`, `malloc()`, and containers that grow such as `std::vector` and `std::string`) after your robot starts up. If the heap runs out or becomes fragmented, your robot will crash in the middle of a run.
- Exceptions and RTTI are usually turned off (with `-fno-exceptions -fno-rtti`) because they make your program much larger. Return error codes instead of throwing.
- Use `float` instead of `double` for math. Many MCUs only have hardware support for single-precision floating point, so math with `double` is done slowly in software.
- Prefer fixed-size integer types such as `uint16_t` and `int32_t` when the size matters, since `int` may be 16 bits on some MCUs (such as the Arduino Uno).

## Python

Some MCUs, such as the Raspberry Pi Pico and ESP32, can run [MicroPython](https://micropython.org/), a version of Python 3 designed for microcontrollers. Python is easier to learn, and you can try out code without recompiling.

However, MicroPython is many times slower than C or C++ and uses more memory. Most beginner MicroMouse robots will be fine, but you may run into trouble if you want to update your motor controllers very quickly or drive at high speeds. MicroPython also cannot run on small MCUs such as the ATmega328P used in the Arduino Uno and Nano.

## Rust

Rust is growing in popularity for embedded programming, and frameworks like [Embassy](https://embassy.dev/) support many STM32, RP2040, and nRF chips. However, you will find far fewer examples and tutorials, especially for MicroMouse, and it has a steep learning curve. We only recommend it if you already know Rust well.

## Choosing a Language for Simulation

The [MicroMouse ROS 2 Simulator](simulation.md#micromouse-ros-2-simulator) is controlled over ROS 2, which officially supports C++ and Python. If your robot is written in C or C++, you can build the same code for your computer and run it in the simulator, like our example firmware project does. This is much harder with MicroPython or Rust.
