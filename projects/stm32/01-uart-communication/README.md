# STM32 UART Communication Lab

## Objective

Build a UART communication system using the STM32F446RE
microcontroller.

The project demonstrates serial communication between
an STM32 development board and a host PC.

An oscilloscope is used to investigate UART electrical
signals, timing and communication frames.

## Hardware

- STM32 NUCLEO-F446RE
- Rigol DS1102Z-E Oscilloscope
- USB cable
- Oscilloscope probes

## Software

- Ubuntu Linux
- STM32CubeIDE
- STM32 HAL
- Serial terminal application

## UART Configuration

| Parameter | Configuration |
|---|---|
| Peripheral | USART2 |
| Mode | Asynchronous |
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |

## Features

- UART transmission
- UART interrupt-based reception
- Command processing
- LED control through UART
- UART status reporting
- Oscilloscope signal measurements

## Commands

| Command | Description |
|---|---|
| HELP | Display available commands |
| PING | Test communication |
| LED ON | Turn LED on |
| LED OFF | Turn LED off |
| STATUS | Display system status |
| COUNT | Display command counter |
| WAVE | Transmit test waveform data |

## Experiments

1. UART idle state
2. UART frame structure
3. Baud rate measurement
4. TX and RX signal observation
5. ASCII and hexadecimal transmission

## Development Status

In Progress.

## TaisonTech

Practical firmware engineering and embedded systems.
