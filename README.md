# STM32 FreeRTOS Multitasking LED Project

## Overview
This project demonstrates multitasking using FreeRTOS on STM32 microcontroller.

Two independent tasks toggle LEDs at different intervals:
- Task1 toggles PA0 every 500 ms
- Task2 toggles PA1 every 1000 ms

## Features
- FreeRTOS Task Creation
- Multitasking
- GPIO Control
- Context Switching
- Priority Scheduling

## Hardware Used
- STM32 Nucleo G474RE
- LEDs
- GPIO Pins (PA0, PA1)

## Software Used
- STM32CubeIDE
- FreeRTOS
- STM32 HAL Drivers

## RTOS Concepts Used
- Tasks/Threads
- Scheduler
- Task Delay
- Preemptive Scheduling
- Context Switching

## Project Flow
1. HAL Initialization
2. Clock Configuration
3. GPIO Initialization
4. RTOS Kernel Initialization
5. Task Creation
6. Scheduler Start
7. Concurrent Task Execution

## File Structure
- Core/ → Application source files
- Drivers/ → STM32 HAL drivers
- Middlewares/ → FreeRTOS source files

