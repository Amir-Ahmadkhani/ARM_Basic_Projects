
# STM32F103 Dual 7-Segment Counter

## Project Overview

This project implements a two-digit decimal counter using an STM32F103C8T6 microcontroller and two common-cathode 7-segment displays.

The counter starts at 00 and counts up to 99. The right display shows the units digit (0–9), while the left display shows the tens digit.
The tens digit increments whenever the units digit rolls over from 9 to 0.

## Project Files Description

| `Animation.gif` | Animated demonstration of the two-digit counter operation and final project result.  
-
| `Clk_Two7Segments.ioc` | STM32CubeMX configuration file, containing the microcontroller and peripheral settings.  
-
| `Clk_Two7Segments.pdsprj` | Proteus project file, containing the circuit simulation. 
| `main.c` | C source code developed in Keil MDK-ARM for the STM32F103C8T6 microcontroller. 

## Hardware

- STM32F103C8T6 microcontroller
- Two common-cathode 7-segment displays
- Required wiring and connections

## Software and Development Tools

- Keil MDK-ARM
- STM32CubeMX
- Proteus

## Working Principle

1. The counter starts at 00.
2. The units digit increments from 0 to 9.
3. When the units digit reaches 9 and rolls over, the tens digit increments by one.
4. The counting process continues until 99.

## Project Demo

![STM32 Dual 7-Segment Counter Demo](GIF/demo.gif)

## Project Files

- `Code/` - Source code
- `Proteus/` - Circuit simulation files
- `GIF/` - Animated project demonstration

## Key Learning Outcomes

- STM32 microcontroller programming
- GPIO configuration and control
- 7-segment display interfacing
- Decimal counter implementation
- Embedded system simulation using Proteus
