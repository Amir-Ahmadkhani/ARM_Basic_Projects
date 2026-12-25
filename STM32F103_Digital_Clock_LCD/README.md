
# STM32F103 Digital Clock Using 16x2 LCD

## Project Overview

This project implements a digital clock using an STM32F103C8T6 microcontroller and an LM016L 16x2 character LCD.

The first line of the LCD displays the text "Clock:", while the second line displays the running digital time in HH:MM format.

The clock continuously updates the displayed time, demonstrating LCD interfacing and timekeeping functionality using the STM32 microcontroller.

## Project Files Description

`Animation.gif` Animated demonstration of the digital clock operation and LCD display.

`DigitalClock.ioc` STM32CubeMX configuration file, containing the microcontroller and peripheral settings.

`DigitalClock.pdsprj` Proteus project file, containing the circuit simulation.

`main.c` C source code developed in Keil MDK-ARM for the STM32F103C8T6 microcontroller.

## Hardware

- STM32F103C8T6 microcontroller
- LM016L 16x2 character LCD
- Required wiring and connections

## Software and Development Tools

- Keil MDK-ARM
- STM32CubeMX
- Proteus

## Working Principle

1. The STM32F103C8T6 microcontroller initializes the LCD.
2. The first line of the LCD displays "Clock:".
3. The second line displays the current time in HH:MM format.
4. The displayed time is continuously updated as the clock runs.

## Key Learning Outcomes

- STM32 microcontroller programming
- GPIO configuration and control
- 16x2 LCD interfacing
- Character LCD data and command handling
- Digital clock implementation
- Embedded system simulation using Proteus
