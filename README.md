# 💧 Automated Water Tank Monitoring and Drainage System

## 1. Project Overview

This project aims to develop an automated system designed to monitor the water level inside a storage tank and control its drainage to prevent overflow.

The tank is filled by an external system, which is not included in the scope of this project.

Water level monitoring is performed using three sensors installed at different heights inside the tank. Their signals are transmitted to an ESP32-S3 microcontroller, which processes the information and controls the different components.

The system operates according to four states:

- 🟢 **Level 1 – Normal:** Sensor N1 is inactive. Both pumps remain OFF.
- 🟠 **Level 2 – Medium:** Sensor N1 is activated. Pump 1 starts operating.
- 🔵 **Level 3 – High:** Sensors N1 and N2 are activated. Both pumps operate.
- 🔴 **Level 4 – Critical:** All three sensors are activated. Both pumps continue operating and an audible and visual alarm is triggered.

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

## 3. Functional Architecture – Information and Energy Chains

The functional architecture is based on two complementary chains: the information chain and the energy chain.

The information chain collects and processes data from the water level sensors. It then sends control commands to the energy chain to operate the pumps.

The energy chain supplies and distributes electrical energy to the different components before converting it into mechanical energy to drain the water tank.

### 3.1 Combined Information and Energy Chain

```mermaid
flowchart TB
    subgraph INFO["INFORMATION CHAIN"]
        direction LR
        A["ACQUIRE<br/>3 water level sensors"]
        B["PROCESS<br/>ESP32-S3"]
        C["COMMUNICATE<br/>LCD, Web interface,<br/>LEDs and buzzer"]
        A --> B --> C
    end

    subgraph ENERGY["ENERGY CHAIN"]
        direction LR
        D["SUPPLY<br/>Electrical power supply"]
        E["DISTRIBUTE<br/>Dual-channel relay module"]
        F["CONVERT<br/>Electric pumps"]
        G["TRANSMIT<br/>Hydraulic circuit"]
        D --> E --> F --> G
    end

    H["Water level<br/>inside the tank"] --> A
    C -->|"Control commands"| E
    G --> I["ACTION<br/>Drain the water tank"]

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#dbeafe,stroke:#2563eb
    style C fill:#dbeafe,stroke:#2563eb
    style D fill:#fef3c7,stroke:#d97706
    style E fill:#fef3c7,stroke:#d97706
    style F fill:#fef3c7,stroke:#d97706
    style G fill:#fef3c7,stroke:#d97706
    style I fill:#fed7aa,stroke:#c2410c
```

### 3.2 Information Chain Description

| Function | Component | Role |
|---|---|---|
| Acquire | Three water level sensors | Detect the water level inside the tank. |
| Process | ESP32-S3 | Analyze sensor signals and determine the operating level. |
| Communicate | LEDs and buzzer | Provide visual and audible warnings. |
| Communicate | LCD display | Show the water level locally. |
| Communicate | Wi-Fi and Web interface | Provide remote monitoring. |

### 3.3 Energy Chain Description

| Function | Component | Role |
|---|---|---|
| Supply | Electrical power supply | Provide the electrical energy required by the system. |
| Distribute | Electrical wiring and relay module | Distribute and switch electrical power. |
| Convert | Two electric pumps | Convert electrical energy into mechanical energy. |
| Transmit | Hydraulic circuit | Transport water towards the outlet. |
| Act | Drainage system | Remove water from the tank. |

### 3.4 Material and Energy Flows

- **Energy input:** Electrical energy supplied to the installation.
- **Physical quantity:** Water level detected by the three sensors.
- **Control commands:** Signals sent by the ESP32-S3 to the relay module.
- **Material to be Processed:** Water stored inside the tank.
- **Processed Material:** Water evacuated from the tank.

The ESP32-S3 acts as the link between the information chain and the energy chain. It uses sensor information to determine when the pumps must operate.

---

## 4. Power Control Chain

The power control chain describes how electrical power is switched and delivered to the pumps.

In this project, the ESP32 does not directly power the pump motors. Instead, it sends electrical control signals to a **dual-channel relay module**.

This module contains two independent relays, allowing each pump to be controlled separately.

### 4.1 Relay Configuration

The selected configuration is:

- **One dual-channel relay module:** A single electronic board containing two independent relays.
- **Relay channel 1:** Controls water pump 1.
- **Relay channel 2:** Controls water pump 2.

This configuration allows the system to activate one pump or both pumps depending on the detected water level.

### 4.2 Power Control Diagram

```mermaid
flowchart LR
    A["Pump power supply"] --> B["Relay contacts"]
    B --> C["Water pump 1"]
    B --> D["Water pump 2"]

    F["ESP32-S3"] -->|"GPIO 16 and GPIO 17"| G["Dual-channel relay module"]
    G --> B

    C --> H["Water drainage"]
    D --> H

    style A fill:#fef3c7,stroke:#d97706
    style F fill:#dbeafe,stroke:#2563eb
    style G fill:#dbeafe,stroke:#2563eb
    style C fill:#dcfce7,stroke:#16a34a
    style D fill:#dcfce7,stroke:#16a34a
```

### 4.3 Power Control Operation

- **Level 1:** Neither relay is activated. Both pumps remain OFF.
- **Level 2:** Relay channel 1 is activated, powering pump 1.
- **Level 3:** Both relay channels are activated, powering both pumps simultaneously.
- **Critical level:** Both pumps remain ON, while the visual and audible alarms are activated.

The relay module separates the low-power control signals generated by the ESP32 from the electrical power circuit used by the pumps.

**Important:** The actual electrical wiring depends on the pump voltage, current ratings, power supply, and relay specifications. Appropriate electrical protections must be provided.

---

## 5. Hardware Components

The following images show examples of the main electronic and electrical components used in this project. They are illustrative references and may differ from the exact hardware installed.

### 5.1 ESP32-S3 Development Board

![ESP32-S3 development board](https://garmade.com/cdn/shop/products/TBD0426281901_2.jpg?v=1706701980)

The ESP32-S3 is the main controller of the system. It receives information from the sensors, processes the data, and controls the different components.

Its built-in Wi-Fi connectivity also makes it possible to develop a Web interface for remote monitoring.

**Technical documentation:**
- [ESP32-S3 Datasheet – Espressif](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)
- [ESP32-S3 Development Boards – Espressif](https://www.espressif.com/en/products/devkits)

### 5.2 Water Level Sensors

![Float water level sensor](https://images.prom.ua/3191818489_w640_h640_modul-datchik-urovnya.jpg)

The three sensors detect the presence of water at different heights inside the tank.

Their electrical signals are transmitted to the ESP32 to determine which water level has been reached.

**Reference documentation:**
- [Water Level Sensor – DFRobot](https://wiki.dfrobot.com/Water_Level_Sensor_SKU__SEN0204)

*The exact datasheet depends on the sensor model used.*

### 5.3 RGB LCD 16x2 Display

![Grove LCD RGB Backlight](https://de.farnell.com/productimages/large/en_GB/MK00373-40.jpg)

The LCD screen displays the detected water level and the number of activated sensors.

Its RGB backlight changes color depending on the system status: green, orange, or red.

**Technical documentation:**
- [Grove LCD RGB Backlight – Seeed Studio](https://wiki.seeedstudio.com/Grove-LCD_RGB_Backlight/)

### 5.4 Dual-Channel Relay Module

![Dual-channel relay module](https://cdn2.botland.store/77773/relay-module-2-channels-10a-250vac-contacts-5v-coil.jpg)

The project uses **one dual-channel relay module**, which contains two independent relays.

Each relay controls one water pump:

- Channel 1 controls pump 1.
- Channel 2 controls pump 2.

This configuration allows independent control of both pumps using two separate ESP32 GPIO outputs.

**Reference documentation:**
- [5V Dual-Channel Relay Module – Components101](https://components101.com/switches/5v-two-channel-relay-module-pinout-features-applications-working-datasheet)

### 5.5 Indicator LEDs

![Green orange and red LEDs](https://vcclite.com/wp-content/uploads/2024/10/b3371c0b09ec1656c06655a7436207c5a70c4f18_4302Hled-3.jpg)

Three LEDs provide visual information about the system status:

- Green: Normal water level.
- Orange: Medium water level.
- Red: Critical water level.

**Reference documentation:**
- [5 mm LED Datasheet – Kingbright](https://www.kingbrightusa.com/images/catalog/SPEC/WP7113ID.pdf)

### 5.6 Buzzer

![Active buzzer module](https://cdn.awsli.com.br/800x800/853/853129/produto/2494472534b0f673aac.jpg)

The buzzer generates an audible alarm when the critical water level is reached.

It provides an additional warning alongside the red LED.

**Reference documentation:**
- [Sounders and Buzzers – Murata](https://www.murata.com/en-global/products/sound/sounder)

### 5.7 Water Pumps

![Submersible DC water pump](https://storage.googleapis.com/pricemandu.com/images/products/full/724da20114cdd702ae42b7a2315143694b976c8b.jpg)

The two electric pumps are responsible for draining the tank.

Pump 1 operates when the first sensor is activated. Pump 2 is activated as well when the second sensor is reached.

When the third sensor is activated, both pumps continue operating and the critical-level visual and audible alarm is triggered.

*The technical documentation depends on the exact pump models used.*

---

## 6. System Operation Summary

The following table summarizes the operation according to the sensor states described in the project algorithm.

| State | Sensor N1 | Sensor N2 | Sensor N3 | Pump 1 | Pump 2 | Red LED | Buzzer |
|---|---|---|---|---|---|---|---|
| Normal | OFF | - | - | OFF | OFF | OFF | OFF |
| Medium | ON | OFF | - | ON | OFF | OFF | OFF |
| High | ON | ON | OFF | ON | ON | OFF | OFF |
| Critical | ON | ON | ON | ON | ON | ON | ON |

**Note:** The green and orange LEDs are not represented in this table. Their activation must follow the desired signaling configuration.

---

## 7. Software Overview

The program is written in C++ using the Arduino IDE and is designed to run on the ESP32-S3 board.

It is organized around two main functions:

- `setup()`: Initializes the input pins, output pins, serial communication, I2C bus, and LCD screen. Both pumps are switched OFF during startup.
- `loop()`: Continuously reads the three sensors, analyzes their activation states, and determines the current water level.

Depending on the detected level, the program controls the LEDs, pumps, buzzer, and LCD screen.

A delay of 200 milliseconds is used between monitoring cycles.

### 7.1 Libraries Used

```cpp
#include <Wire.h>
#include "rgb_lcd.h"
```

- `Wire.h`: Enables I2C communication with compatible devices.
- `rgb_lcd.h`: Provides functions to control the RGB LCD display.

### 7.2 GPIO Pin Assignment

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

## 8. Program Algorithm and Flowchart

The following flowchart represents the control algorithm used by the system.

The program starts by initializing the ESP32 and configuring the three sensor inputs.

It then continuously reads the sensors and checks their states.

### 8.1 Algorithm Description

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

### 8.2 Flowchart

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

## 9. GitHub Repository Structure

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

The `README.md` file contains the project documentation, functional architecture, information chain, energy chain, power control chain, hardware descriptions, and software overview.

The component photographs are currently embedded using external image URLs. They can also be downloaded and stored locally in `docs/images/` to ensure that they remain available if an external website changes its image links.

---

## 10. Conclusion

This project demonstrates the development of an automated water tank monitoring and drainage system based on an ESP32-S3 microcontroller.

The combination of water level sensors, relay control, electric pumps, and signaling devices provides automatic tank monitoring and drainage management.

The separation between the information chain and the energy chain makes it easier to understand the complete operation of the installation, from sensor acquisition to pump activation.

The project also highlights the importance of the power control chain, which allows the ESP32 to control the pumps through a dual-channel relay module.

This project brings together several technical concepts, including electronics, embedded programming, power control, and communication.

It also provides a foundation for developing a connected installation capable of monitoring water levels both locally and remotely.
