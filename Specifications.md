#  Electronics Selection for Piston-Based Clay 3D Printer

## 1.Intrduction
Unlike conventional filament-based 3D printers, this printer uses a piston and syringe mechanism to push clay through a nozzle. The printer requires electronic components to control the movement of the printing mechanism, printing bed and clay extrusion system. We have selected the ESP32 DevKit V1 as the main controller, NEMA 17 stepper motors for movement and A4988 motor drivers to control the motors.

## 2. Electronic Components Required

| Sl. No. | Component | Model/Specification | Quantity | Purpose |
|:---:|---|---|:---:|---|
| 1 | Microcontroller | ESP32 DevKit V1 (ESP32-WROOM-32) | 1 | Controls the complete printer |
| 2 | Stepper Motor | NEMA 17, 1.5 A, 1.8° | 4 | Controls X-axis, Y-axis and piston movements |
| 3 | Motor Driver | A4988 | 4 | Controls the speed and direction of stepper motors |
| 4 | Power Supply | 24 V DC SMPS | 1 | Supplies power to motor drivers |
| 5 | LCD Display | 20 × 4 LCD | 1 | Displays printer information |
| 6 | Limit Switch | Mechanical end-stop switch | 3 | Detects axis positions |
| 7 | Capacitor | 100 µF, 35 V or higher | 3 | Reduces voltage fluctuations at motor-driver inputs |
| 8 | Connecting Wires | Jumper wires and motor wires | As required | Provides electrical connections |
| 9 | Voltage Regulator | 5 V regulated output | 1 | Supplies power to peripherals if required |

### 3.Stepper Motor Selection – NEMA 17
Selected Motor: NEMA 17 Bipolar Stepper Motor
A stepper motor is an electrical motor that rotates in small, fixed steps. It allows accurate control of movement and position.

We selected NEMA 17 because it is commonly used in 3D printers and CNC machines.

### 3.Stepper Motor Specifications – NEMA 17

| Parameter | Specification |
|---|---|
| Motor Type | Bipolar Stepper Motor |
| Frame Size | 42 × 42 mm |
| Model | 17HS4401 or equivalent |
| Motor Length | Approximately 40 mm |
| Rated Current | 1.5 A per phase |
| Rated Voltage | Approximately 3–4 V |
| Step Angle | 1.8° |
| Steps per Revolution | 200 |
| Holding Torque | Approximately 40 N·cm |
| Number of Wires | 4 |
| Operating System | Two-phase |



### 4.Application of Stepper Motors in Our Printer

We require four stepper motors for our piston-based air-dry clay 3D printer.

| Motor | Axis | Quantity | Function |
|---|---|---:|---|
| Motor 1 | X-axis | 1 | Moves the printing bed horizontally. |
| Motor 2 | Y-axis | 1 | Moves the printing mechanism horizontally. |
| Motor 3 | Z-axis | 1 | Drives the piston to push clay through the syringe. |
| Motor 4 | Z-axis | 1 | Drives a second piston-support screw to maintain balanced movement. |
| **Total** | | **4** | |



### 5.Microcontroller Selection – ESP32
Selected Controller: ESP32 DevKit V1
ESP32 is a microcontroller development board used to control electronic devices and motors.

It acts as the main control unit of our 3D printer.
| Specification | Details |
|---|---|
| Board | ESP32 DevKit V1 |
| Microcontroller | ESP32-WROOM-32 |
| Processor | Dual-core |
| Clock Speed | Up to 240 MHz |
| Operating Logic Voltage | 3.3 V |
| Wi-Fi | Yes |
| Bluetooth | Yes |
| Programming Software | Arduino IDE |
| USB Connection | Micro USB or USB-C, depending on board version |


_**Functions of ESP32 in Our Printer**_
1. Controls the three stepper motors.
2. Sends STEP and DIR signals to motor drivers.
3. Controls the X-axis and Y-axis movements.
4. Controls piston movement for clay extrusion.
5. Receives input from limit switches.
6. Communicates with the LCD display.
7. Executes the printing movement commands.


_**Why ESP32?**_
- Low-cost microcontroller.
- Easy programming using Arduino IDE.
- Supports multiple GPIO pins.
- Provides Wi-Fi and Bluetooth connectivity.
- Compatible with A4988 motor drivers.