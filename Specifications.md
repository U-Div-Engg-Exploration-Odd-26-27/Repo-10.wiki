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


## Motor Driver Selection – A4988
### Selected Driver: A4988 Stepper Motor Driver
A4988 is a stepper motor driver used to control the speed, direction and movement of stepper motors.

The ESP32 cannot directly supply the current required by the stepper motors. Therefore, we use A4988 drivers between the ESP32 and the motors.

A4988 Stepper Motor Driver – Technical Specifications

| Parameter | Specification |
|---|---|
| Driver Model | A4988 |
| Manufacturer | Allegro MicroSystems |
| Motor Supply Voltage | 8–35 V |
| Logic Supply Voltage | 3–5.5 V |
| Maximum Output Current | Up to 2 A (with suitable cooling and PCB conditions) |
| Recommended Current | Depends on motor rating, module design |
| Microstepping | Full, 1/2, 1/4, 1/8, 1/16 |
| Control Interface | STEP and DIR |
| Protection | Overcurrent protection and thermal shutdown |

_**Functions of A4988**_
1. Controls stepper motor rotation.
2. Controls motor direction.
3. Controls motor speed through STEP pulses.
4. Supports microstepping for smoother movement.
5. Supplies the required motor current.

_**Why A4988?**_
- Affordable compared with many advanced stepper drivers.
- Easily available.
- Simple STEP/DIR control.
- Compatible with ESP32.
- Suitable for low-cost 3D printer prototypes.

### Power Supply Selection

Selected Power Supply: 24 V DC
A power supply provides the electrical energy required to operate the stepper motors through the motor drivers.

Power Supply – Technical Specifications

| Parameter | Specification |
|---|---|
| Supply Type | SMPS (Switched Mode Power Supply) |
| Output Voltage | 24 V DC |
| Input Voltage | 230 V AC (Nominal Indian mains supply) |
| Output Current | Selected according to the combined motor and system power requirements |
| Application | Supplies power to all four A4988 motor drivers |


Why 24 V?
1. Provides suitable voltage for A4988 motor drivers.
2. Supports stepper motor operation.
3. Provides a common supply for all three motor drivers.
4. Suitable for low-cost 3D printer electronics.
Note: The ESP32 must not be powered directly from 24 V. Use a suitable regulated 5 V supply or its USB input. Connect the ESP32 and motor-driver logic grounds appropriately.

Block Diagram


              24V DC POWER SUPPLY
                       |
             +---------+---------+
             |         |         |
          A4988      A4988     A4988
          Driver     Driver    Driver
             |         |         |
          NEMA 17   NEMA 17   NEMA 17
             |         |         |
           X-axis    Y-axis    Piston
                       ^
                       |
                 ESP32 DEVKIT
                       |
                +------+------+
                |             |
             LCD Display   Limit Switches


### Motor Driver Connections
Each A4988 driver has two main sides:
- Logic side: Connects to ESP32.
- Motor side: Connects to the stepper motor and power supply.

### A4988 Motor Driver – Pin Connections

| A4988 Pin | Connection | Purpose |
|---|---|---|
| VMOT | 24 V positive | Motor power supply |
| GND (Motor) | Power supply negative | Motor power ground |
| VDD | ESP32 3.3 V | Logic power supply |
| GND (Logic) | ESP32 GND | Logic ground |
| STEP | ESP32 GPIO | Controls motor steps |
| DIR | ESP32 GPIO | Controls motor direction |
| ENABLE | ESP32 GPIO or GND | Enables motor driver (active LOW) |
| RESET | Connected to SLEEP | Enables normal operation |
| SLEEP | Connected to RESET | Enables normal operation |
| MS1 | GPIO or GND | Microstep selection |
| MS2 | GPIO or GND | Microstep selection |
| MS3 | GPIO or GND | Microstep selection |
| 1A, 1B, 2A, 2B | Stepper motor wires | Motor coil connections |




### Microstepping Selection – A4988 Driver

Microstepping divides each full step of a stepper motor into smaller steps. It helps provide smoother motor movement and better positioning.
Our selected NEMA 17 stepper motor has a step angle of 1.8° and 200 full steps per revolution.

Steps per Revolution

| Microstepping | Steps per Revolution |
|---|---:|
| Full Step | 200 |
| Half Step | 400 |
| 1/4 Step | 800 |
| 1/8 Step | 1600 |
| 1/16 Step | 3200 |

For our initial prototype, we will use **1/16 microstepping** and adjust it according to the motor's performance.

#### A4988 Microstep Pin Configuration

| MS1 | MS2 | MS3 | Microstep |
|---|---|---|---|
| LOW | LOW | LOW | Full Step |
| HIGH | LOW | LOW | 1/2 Step |
| LOW | HIGH | LOW | 1/4 Step |
| HIGH | HIGH | LOW | 1/8 Step |
| HIGH | HIGH | HIGH | 1/16 Step |

