# 💧 Automated Water Tank Monitoring and Drainage System

## 1. Project Overview

This project aims to develop an automated system designed to monitor the water level inside a storage tank and control its drainage to prevent overflow.

The tank is filled by an external system, which is not included in the scope of this project.

Water level monitoring is performed using three sensors installed at different heights inside the tank. Their signals are transmitted to an ESP32-S3 microcontroller, which processes the information and controls the different components.

The system operates using three different levels:

- 🟢 **Level 1 – Normal:** The green LED is ON, and both pumps remain OFF.
- 🟠 **Level 2 – Medium:** The green and orange LEDs are ON, and the first pump is activated.
- 🔴 **Level 3 – Critical:** All three LEDs are ON, both pumps are activated, and an audible alarm is triggered.

An LCD screen displays the current water level locally. A Web interface hosted by the ESP32 is also planned to allow users to monitor the system remotely.

The main objective is to create an autonomous installation capable of monitoring the water level, automatically managing drainage, and alerting the user when a critical level is reached.

---

## 2. General System Architecture

The system is divided into three main parts:

- **Data acquisition:** The sensors detect the water level.
- **Data processing:** The ESP32 analyzes the information and determines the appropriate actions.
- **Control and monitoring:** The pumps, LEDs, buzzer, LCD screen, and Web interface provide system control and status information.

The ESP32-S3 acts as the central controller, connecting the information processing system to the different output devices.

---

## 3. Functional Diagram

The functional diagram represents the different operations performed by the system, from water level detection to tank drainage.

```mermaid
flowchart TD
    A["Detect water level"] --> B["Acquire information"]
    B --> C["Process information using ESP32"]
    C --> D["Determine tank water level"]
    D --> E["Control system components"]
    E --> F["Activate pumps"]
    E --> G["Control LEDs and buzzer"]
    E --> H["Display information on LCD"]
    E --> I["Update Web interface"]
```

This diagram illustrates how information from the sensors is processed and used to control the different components automatically.

---

## 4. Information Processing Chain

The information processing chain includes all the elements responsible for collecting, processing, and transmitting system information.

It is divided into three main functions:

1. **Acquire:** Collect information from the three water level sensors.
2. **Process:** Analyze sensor states using the ESP32-S3 to determine the water level.
3. **Communicate:** Send information to the signaling devices and monitoring interfaces.

### Information chain

| Function | Components | Purpose |
|---|---|---|
| Acquire | 3 water level sensors | Detect water at different heights. |
| Process | ESP32-S3 | Analyze sensor signals and determine the water level. |
| Communicate | LEDs and buzzer | Provide visual and audible warnings. |
| Communicate | LCD display | Show the water level locally. |
| Communicate | Wi-Fi and Web server | Allow remote monitoring. |

The ESP32 is therefore the central processing unit of the information chain.

---

## 5. Energy Chain

The energy chain represents the different elements responsible for supplying and distributing electrical energy to the system.

It includes several functions:

1. **Supply:** Provide the electrical energy required by the system.
2. **Distribute:** Distribute electrical energy to the different components.
3. **Convert:** Convert electrical energy into mechanical energy using the pumps.
4. **Transmit:** Transfer mechanical energy to the pumping mechanism.
5. **Act:** Remove water from the tank.

### Energy chain

| Function | Components | Purpose |
|---|---|---|
| Supply | Electrical power supply | Provide electrical energy to the system. |
| Distribute | Electrical wiring | Distribute energy between circuits. |
| Distribute | Relay module | Switch power to the pumps. |
| Convert | Electric pumps | Convert electrical energy into mechanical energy. |
| Transmit | Hydraulic circuit | Transport water towards the outlet. |
| Act | Water pumps | Drain the tank. |

The energy chain ensures that all components receive the electrical power required for their operation.

---

## 6. Power Control Chain

The power control chain describes how electrical power is switched and delivered to the pumps.

In this project, the ESP32 does not directly power the pump motors. Instead, it sends electrical control signals to a **dual-channel relay module**.

This module contains two independent relays, allowing each pump to be controlled separately.

### Relay configuration

The selected configuration is:

- **One dual-channel relay module:** A single electronic board containing two independent relays.
- **Relay channel 1:** Controls water pump 1.
- **Relay channel 2:** Controls water pump 2.

This configuration allows the system to activate one pump or both pumps depending on the detected water level.

### Power control chain

| Stage | Component | Function |
|---|---|---|
| Control | ESP32-S3 | Sends control signals. |
| Switching | Dual-channel relay module | Switches the electrical supply to each pump. |
| Power | Electrical power supply | Provides the energy required by the pumps. |
| Conversion | Water pumps | Convert electrical energy into mechanical energy. |
| Action | Hydraulic circuit | Allows water to be evacuated from the tank. |

### Power control operation

- **Level 1:** Neither relay is activated. Both pumps remain OFF.
- **Level 2:** Relay channel 1 is activated, powering pump 1.
- **Level 3:** Both relay channels are activated, powering both pumps simultaneously.

The relay module separates the low-power control signals generated by the ESP32 from the electrical power circuit used by the pumps.

**Important:** The actual electrical wiring depends on the pump voltage, current ratings, power supply, and relay specifications. Appropriate electrical protections must be provided.

---

## 7. Hardware Components

### 7.1 ESP32-S3 Development Board

The ESP32-S3 is the main controller of the system. It receives information from the sensors, processes the data, and controls the different components.

Its built-in Wi-Fi connectivity also makes it possible to develop a Web interface for remote monitoring.

**Technical documentation:**
- [ESP32-S3 Datasheet – Espressif](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)

### 7.2 Water Level Sensors

The three sensors detect the presence of water at different heights inside the tank.

Their electrical signals are transmitted to the ESP32 to determine which water level has been reached.

**Reference documentation:**
- [Water Level Sensor – DFRobot](https://wiki.dfrobot.com/Water_Level_Sensor_SKU__SEN0204)

*The exact datasheet depends on the sensor model used.*

### 7.3 RGB LCD 16x2 Display

The LCD screen displays the detected water level and the number of activated sensors.

Its RGB backlight changes color depending on the system status: green, orange, or red.

**Technical documentation:**
- [Grove LCD RGB Backlight – Seeed Studio](https://wiki.seeedstudio.com/Grove-LCD_RGB_Backlight/)

### 7.4 Dual-Channel Relay Module

The project uses **one dual-channel relay module**, which contains two independent relays.

Each relay controls one water pump:

- Channel 1 controls pump 1.
- Channel 2 controls pump 2.

This configuration allows independent control of both pumps using two separate ESP32 GPIO outputs.

**Reference documentation:**
- [5V Dual-Channel Relay Module – Components101](https://components101.com/switches/5v-two-channel-relay-module-pinout-features-applications-working-datasheet)

### 7.5 Indicator LEDs

Three LEDs provide visual information about the system status:

- Green: Normal water level.
- Orange: Medium water level.
- Red: Critical water level.

**Reference documentation:**
- [5 mm LED Datasheet – Kingbright](https://www.kingbrightusa.com/images/catalog/SPEC/WP7113ID.pdf)

### 7.6 Buzzer

The buzzer generates an audible alarm when the critical water level is reached.

It provides an additional warning alongside the red LED.

**Reference documentation:**
- [Sounders and Buzzers – Murata](https://www.murata.com/en-global/products/sound/sounder)

### 7.7 Water Pumps

The two electric pumps are responsible for draining the tank.

Pump 1 operates when the first level sensor is activated. Pump 2 is activated as well when the second level sensor is reached.

When the third sensor is activated, the system triggers the critical-level visual and audible alarm.

*The technical documentation depends on the exact pump models used.*

---

## 8. System Operation Summary

| State | Sensor condition | Pump 1 | Pump 2 | Red LED | Buzzer |
|---|---|---|---|---|---|
| Level 1 | N1 inactive | OFF | OFF | OFF | OFF |
| Level 2 | N1 active, N2 inactive | ON | OFF | OFF | OFF |
| Level 3 | N1, N2 active; N3 inactive | ON | ON | OFF | OFF |
| Critical | N1, N2 and N3 active | ON | ON | ON | ON |

The table follows the control logic shown in the project flowchart.

---

## 9. Software Overview

The program is written in C++ using the Arduino IDE and is designed to run on the ESP32-S3 board.

It is organized around two main functions:

- `setup()`: Initializes the input pins, output pins, serial communication, I2C bus, and LCD screen. Both pumps are switched OFF during startup.
- `loop()`: Continuously reads the three sensors, analyzes their activation states, and determines the current water level.

Depending on the detected level, the program controls the LEDs, pumps, buzzer, and LCD screen.

A delay of 200 milliseconds is used between monitoring cycles.

### Libraries used

```cpp
#include <Wire.h>
#include "rgb_lcd.h"
```

- `Wire.h`: Enables I2C communication with compatible devices.
- `rgb_lcd.h`: Provides functions to control the RGB LCD display.

### GPIO pin assignment

| Component | ESP32-S3 GPIO |
|---|---:|
| Water level sensor 1 | GPIO 4 |
| Water level sensor 2 | GPIO 5 |
| Water level sensor 3 | GPIO 6 |
| Green LED | GPIO 35 |
| Red LED | GPIO 36 |
| Orange LED | GPIO 37 |
| Buzzer | GPIO 47 |
| Pump 1 (relay control) | GPIO 16 |
| Pump 2 (relay control) | GPIO 17 |
| LCD SDA | GPIO 8 |
| LCD SCL | GPIO 9 |

---

## 10. Program Algorithm and Flowchart

The following flowchart represents the control algorithm used by the system.

The program starts by initializing the ESP32 and configuring the three sensor inputs.

It then continuously reads the sensors and checks their states.

### Algorithm description

1. Initialize the ESP32 and configure sensors N1, N2 and N3 as inputs.
2. Read the three sensor states.
3. Check whether sensor N1 is active:
   - If N1 is inactive, both pumps remain OFF, the red LED is OFF, and the buzzer is OFF.
   - If N1 is active, pump 1 is activated.
4. Check whether sensor N2 is active:
   - If N2 is inactive, pump 2 remains OFF.
   - If N2 is active, pump 2 is activated.
5. Check whether sensor N3 is active:
   - If N3 is active, the red LED and buzzer are activated.
   - Otherwise, the red LED and buzzer remain OFF.
6. Display the water level and system status on the LCD.
7. Update the Web page.
8. Check whether the system is still powered:
   - If YES, repeat the monitoring cycle.
   - If NO, stop the pumps and alarm.

### Flowchart

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize ESP32<br/>Configure N1, N2 and N3 as inputs"]
    B --> C["Read N1, N2 and N3"]

    C --> D{"Is N1 active?"}

    D -->|Yes| E["Pump 1 = ON"]
    D -->|No| F["Pump 1 = OFF<br/>Pump 2 = OFF"]

    F --> G["Red LED = OFF<br/>Buzzer = OFF"]

    E --> H{"Is N2 active?"}

    H -->|Yes| I["Pump 2 = ON"]
    H -->|No| J["Pump 2 = OFF"]

    I --> K{"Is N3 active?"}
    J --> L["Red LED = OFF<br/>Buzzer = OFF"]

    K -->|Yes| M["Red LED = ON<br/>Buzzer = ON"]
    K -->|No| N["Red LED = OFF<br/>Buzzer = OFF"]

    M --> O["Display level and status on LCD"]
    N --> O
    L --> O
    G --> O

    O --> P["Update Web page"]
    P --> Q{"Is the system powered?"}

    Q -->|Yes| C
    Q -->|No| R["Pumps = OFF<br/>Alarm = OFF"]

    R --> S(["End"])
```

This flowchart provides a visual representation of the decision-making process and the actions performed by the ESP32.

---

## 11. GitHub Repository Structure

Suggested repository organization:

```text
Water-Tank-Monitoring/
│
├── README.md
│
├── src/
│   └── water_tank_control.ino
│
├── docs/
│   └── images/
│       └── organigramme.png
│
└── LICENSE
```

The `README.md` file contains the project documentation, functional diagrams, information chain, energy chain, power control chain, hardware descriptions, and software overview.

The `docs/images/` folder can be used to store additional project photographs or diagrams when needed.

---

## 12. Conclusion

This project demonstrates the development of an automated water tank monitoring and drainage system based on an ESP32-S3 microcontroller.

The combination of water level sensors, relay control, electric pumps, and signaling devices provides automatic tank monitoring and drainage management.

Separating the information chain, energy chain, and power control chain makes it easier to understand the complete operation of the installation, from sensor acquisition to pump activation.

This project brings together several technical concepts, including electronics, embedded programming, power control, and communication.

It also provides a foundation for developing a connected installation capable of monitoring water levels both locally and remotely.
