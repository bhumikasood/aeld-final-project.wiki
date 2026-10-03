# Overview
The Climate Control System emulates a household thermostat in embedded Linux. A user can set a desired temperature via physical controls while the system monitors ambient temperature from a sensor. The system decides whether to turn on a heater or AC based on temperature readings and user input, and displays current status on an LCD.

## Hardware Components
* Temperature Sensor - BME280
* LCD Display - LCD1602 (16x2 Character LCD)
* Input Temperature Toggle - Mini 8-way Rotary Selector Switch
* Mode Input - Push Button

## High-Level Block Diagram
<p align="center">
  <img width="734" height="487" alt="Screenshot from 2026-10-03 14-30-42" src="https://github.com/user-attachments/assets/528cff51-3e3d-405b-b014-a7a9b160813a" />
</p>

# Target Build System
The target build system will use Buildroot for the Linux kernel. 

# Hardware Platform
The hardware platform will be a Raspberry Pi 3B which is supported by Buildroot. 

# Open Source Project Used
No third-party open source packages other than Buildroot will be used.

# Previously Discussed Content
Course material relating to building a system with Buildroot and adding a custom device driver to a kernel image will be referenced for this project.

# New Content
Communication over I2C and GPIO for interfacing with the hardware devices used in this project were not covered in the course.

# Shared Material
No shared material will be used.

# Source Code Organization
Buildroot and device driver repository will be hosted at: [Climate Control System](https://github.com/bhumikasood/aeld-final-project)

# Group Overview
N/A

# Blockers
N/A

# Schedule Page
[Schedule](https://github.com/users/bhumikasood/projects/1/views/1?groupedBy%5BcolumnId%5D=420668753)
