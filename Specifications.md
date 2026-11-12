## Electronics Selection for Piston-Based Clay 3D Printer

Unlike conventional filament-based 3D printers, this printer uses a piston and syringe mechanism to push clay through a nozzle. The printer requires electronic components to control the movement of the printing mechanism, printing bed and clay extrusion system. We have selected the ESP32 DevKit V1 as the main controller, NEMA 17 stepper motors for movement and A4988 motor drivers to control the motors.

## 2. Electronic Components Required

| Sl. No. | Component | Model/Specification | Quantity | Purpose |
|:---:|---|---|:---:|---|
| 1 | Microcontroller | ESP32 DevKit V1 (ESP32-WROOM-32) | 1 | Controls the complete printer |
| 2 | Stepper Motor | NEMA 17, 1.5 A, 1.8° | 3 | Controls X-axis, Y-axis and piston movements |
| 3 | Motor Driver | A4988 | 3 | Controls the speed and direction of stepper motors |
| 4 | Power Supply | 24 V DC SMPS | 1 | Supplies power to motor drivers |
| 5 | LCD Display | 20 × 4 LCD | 1 | Displays printer information |
| 6 | Limit Switch | Mechanical end-stop switch | 3 | Detects axis positions |
| 7 | Capacitor | 100 µF, 35 V or higher | 3 | Reduces voltage fluctuations at motor-driver inputs |
| 8 | Cooling Heatsink | A4988-compatible heatsink | 3 | Dissipates heat from motor drivers |
| 9 | Connecting Wires | Jumper wires and motor wires | As required | Provides electrical connections |
| 10 | Voltage Regulator | 5 V regulated output | 1 | Supplies power to peripherals if required |
