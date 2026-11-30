# Lecture 6: Internet Of Things

> Introduction to Computer Science · VGU · Complete Study Notes  
> Source: IoT_VGU.pdf (149 slides). Basic English, concise definitions, comparisons, diagrams and examples. Historical figures are lecture estimates, not current market statistics.

## Table of Contents

| Chapter | Topic | Slides |
|---|---|---:|
| 1 | Introduction to IoT | 1–24 |
| 2 | IoT Ecosystem | 25–44 |
| 3 | Things and Smart Objects | 45–64 |
| 4 | UART Communication | 65–82 |
| 5 | Smart Home Monitoring | 83–111 |
| 6 | IoT Architecture | 112–125 |
| 7 | IoT Access Technologies | 126–136 |
| 8 | I2C Communication | 137–149 |

---

## Chapter 1. Introduction to IoT

### 1.1. What is IoT?

The **Internet of Things (IoT)** is a network of smart physical objects connected through communication networks. These objects contain embedded technologies that allow them to collect, exchange and analyze data and respond to their environment.

A typical IoT device contains sensors and/or actuators, a processing unit, memory, a power source and network connectivity.

The main goal is to **connect the unconnected** — connecting physical objects that were not originally designed to access the Internet.

```mermaid
flowchart LR
    A[Sense: Sensor] --> B[Process: Controller]
    B --> C[Analyze: Cloud or Edge]
    C --> D[Act: Actuator]
    D -. Feedback .-> A
```

**Example:** A temperature sensor detects high temperature, a controller processes the data, and the system automatically turns on a fan.

### 1.2. Technologies behind IoT

| Technology | Purpose |
|---|---|
| Embedded systems | Control physical devices |
| Low-power and low-rate networks | Reduce communication energy |
| Internet | Connect devices and services |
| Big Data | Handle large amounts of data |
| Data Analytics | Extract useful information |
| Cloud Computing | Store and process data remotely |
| Edge Intelligence | Process data near devices |
| Software-Defined Networking | Manage networks through software |
| Network and Data Security | Protect devices and information |

### 1.3. History of IoT

| Year | Event |
|---|---|
| Early 1980s | Network-connected Coca-Cola vending machine at Carnegie Mellon University |
| 1990 | John Romkey connected a toaster to the Internet |
| 1991 | Cambridge coffee-pot monitoring camera |
| 1999 | Kevin Ashton introduced the term IoT |
| Early 2000s | LG introduced an Internet-connected refrigerator |
| 2010–2011 | IoT gained popularity |
| 2013–2014 | IoT reached the mass market |

**Evolution of the Internet:**

| Period | Phase | Examples |
|---|---|---|
| 1990 | Connectivity | Email, web browsers, search |
| Post-1993 | Networked Economy | E-commerce, digital supply chain, collaboration |
| Early 2000s | Immersive Experiences | Social media, cloud, mobility, video |
| 2010 onwards | Internet of Things | People, processes, data and things |

### 1.4. Benefits of IoT

| Benefit | Description |
|---|---|
| Automation | Perform tasks automatically with fewer errors |
| Predictive Maintenance | Detect problems before equipment fails |
| Efficiency Improvement | Improve system performance |
| Cost Reduction | Reduce resource usage and operating costs |
| New Insights | Obtain useful information from monitored devices |
| Adaptability | Adapt to changing requirements and conditions |

**Example:** A factory monitors machine vibration to predict equipment failure before it happens.

### 1.5. IoT vs. WSN

A **Wireless Sensor Network (WSN)** is a group of sensor nodes connected through a wireless network to monitor physical conditions such as temperature, sound, pollution, humidity and wind.

| Feature | WSN | IoT |
|---|---|---|
| Main purpose | Environmental monitoring | Connected intelligent services |
| Components | Sensor nodes and network | Sensors, network, cloud, applications |
| Internet | Not directly required | Internet-based connectivity |
| Data processing | Usually local or centralized | Local, edge or cloud |
| Example | Forest temperature monitoring | Smart city system |

Conceptually:

**WSN = Resource-constrained Sensor Nodes + Wireless Network + Sensing**

**IoT = WSN + Internet + Cloud + Applications + Analytics + Other Technologies**

### 1.6. IoT vs. M2M

**Machine-to-Machine (M2M)** is communication between two or more machines without human interaction, using wired or wireless connections.

| Feature | IoT | M2M |
|---|---|---|
| Connection | IP-based network | Mainly point-to-point |
| Protocol | IP-based protocols | Proprietary protocols |
| Internet | Internet-based | Not Internet-dependent |
| Data sharing | Multiple applications | Communicating machines |
| Open API | Supported | Generally not supported |
| Scalability | High | Limited |
| Examples | Smart homes, wearables | ATMs, sensor telemetry |

These are the conceptual distinctions used in the lecture.

### 1.7. Applications of IoT

| Application | Examples |
|---|---|
| Smart City | Traffic control, parking, waste management, public safety, water quality, street lights |
| Smart Home | Lighting, fire/gas detection, activity monitoring, HVAC, help triggers |
| Smart Healthcare | Heart rate, blood pressure, glucose and temperature monitoring |
| Industrial IoT (IIoT) | Machine monitoring, automation, predictive maintenance |
| Connected Cars | Vehicle-to-vehicle and vehicle-to-infrastructure communication, autonomous driving |
| Smart Agriculture | Soil moisture, irrigation, pest control, crop monitoring |
| Livestock Management | Animal tracking, ear-tag mesh nodes, LoRaWAN gateways |
| Smart Energy | Smart grids, electricity monitoring |
| Retail | Inventory management |
| Logistics | Supply chain and transport monitoring |
| Mining | Equipment and environmental monitoring |

### 1.8. IoT Market Growth

Historical market-share illustration from slide 11:

| Sector | Share |
|---|---:|
| Smart Cities | 26% |
| Industrial IoT | 24% |
| Healthcare / Personal Health | 20% (shown in both segments) |
| Smart Homes | 14% |
| Connected Cars | 7% |
| Utilities & Energy | 4% |
| Wearables | 3% |
| Retail | <2% |

Historical forecasts in slides 9 and 12:

- Total connected devices (including non-IoT): 20 billion in 2019 → 41.2 billion in 2025.
- Enterprise IoT spending: $115 billion in 2019 → $525 billion in 2027.

These are forecasts presented in the original slides, not verified current statistics.

### 1.9. Main Challenges of IoT

| Challenge | Problem |
|---|---|
| Sensors | Limited resources and sensor capabilities |
| Scalability | Managing millions of connected devices |
| Privacy | Controlling who can access personal data |
| Security | Protecting connected devices and networks |
| Low Power | Maintaining connectivity for years using limited energy |
| Network Latency | Communication delays |
| Big Data | Processing massive amounts of different data types |
| Interoperability | Connecting devices using different technologies and protocols |

---

## Chapter 2. IoT Ecosystem

### 2.1. Components of the IoT Ecosystem

An **IoT ecosystem** is a collection of hardware, software, networks and services that work together.

| Component | Function |
|---|---|
| IoT Framework | Provides tools for developing IoT solutions |
| IoT Architecture | Defines the structure of the system |
| IoT Core | Contains sensors, actuators, controllers and connectivity |
| IoT Gateway | Connects different networks |
| Cloud | Stores and processes data |
| Analytics | Extracts useful information from data |
| User Interface | Allows users to monitor and control devices |

### 2.2. IoT Framework

An **IoT framework** provides a development environment and infrastructure for building IoT applications.

Main functions: device interoperability, secure connectivity, reliable data transfer and third-party application integration. Components can include sensor systems, gateways, mobile apps, embedded controllers, data-management platforms and analytics platforms.

Examples from the lecture: AWS IoT, Microsoft Azure IoT, Eclipse IoT, IBM Watson IoT, Cisco Ultra IoT, Kaa, RTI Connext DDS, Salesforce IoT Cloud, GE Predix and PTC ThingWorx.

### 2.3. Core Components of IoT

| Component | Function |
|---|---|
| Sensors & Actuators | Collect data and perform physical actions |
| Microcontrollers | Process data and control sensors and actuators |
| Internet Connectivity | Exchange information and control commands |
| Service Platform | Manage devices, applications, data, analytics and security |

### 2.4. IoT Gateway

An **IoT gateway** is a physical device or software program that connects two different types of networks.

- **Protocol conversion:** e.g. Zigbee ↔ Ethernet.
- **Bidirectional communication:** send and receive data.
- **Edge computing:** process data locally.
- **Security:** help protect the IoT network.

```mermaid
flowchart LR
    S[Sensor] <--> G[IoT Gateway]
    C[Camera] <--> G
    A[Actuator] <--> G
    G <--> I[Internet / Cloud]
```

### 2.5. Internet Protocol and IoT Protocol Stack

**Internet Protocol (IP)** is widely used because it is open, standardized, versatile, ubiquitous, scalable, manageable, secure and resilient. However, IoT devices often have limited memory, energy and communication capacity.

| Standard | Size |
|---|---:|
| IPv6 minimum MTU | 1280 bytes |
| IEEE 802.15.4 maximum MAC frame | 127 bytes |
| Available space for IPv6 in lecture example | 102 bytes |

An **adaptation layer** is needed to optimize packet sizes.

| Layer | Traditional Web Stack | Example IoT Stack |
|---|---|---|
| Data Format | HTML, XML, JSON | Binary, JSON, CBOR |
| Application | HTTP, DHCP, DNS | CoAP, MQTT, XMPP, AMQP |
| Transport / Security | TCP, UDP | UDP, DTLS |
| Network | IPv4, IPv6 | IPv6, IP Routing |
| Adaptation | — | 6LoWPAN |
| Data Link | Ethernet, Wi-Fi | IEEE 802.15.4 MAC |
| Physical | Wired/Wireless | IEEE 802.15.4 PHY |

| Term | Meaning |
|---|---|
| WPAN | Wireless Personal Area Network |
| IEEE 802.15.4 | Low-rate WPAN standard |
| LoWPAN | Low-Power WPAN |
| 6LoWPAN | IPv6 over Low-Power WPAN |
| TSCH | Time-Synchronized Channel Hopping |
| 6TiSCH | IPv6 over IEEE 802.15.4e TSCH |
| 6top | 6TiSCH Operation Sublayer |

### 2.6. Cloud Computing in IoT

**Cloud computing** provides remote computing resources for storing, processing and managing IoT data.

Benefits: network scalability, data mobility, faster time to market, security and cost-effectiveness. Cloud services help manage the huge amount of data generated by IoT devices.

### 2.7. Artificial Intelligence in IoT

**AI** enables machines to learn from data and make intelligent decisions.

| Application | Use of AI |
|---|---|
| Smart Home | Automatic HVAC control |
| Industrial IoT | Predictive maintenance, supply chain optimization |
| Agriculture | Smart farming, interruption warnings |
| Autonomous Vehicles | Driving decisions |
| Healthcare | Disease detection and assistive healthcare |

### 2.8. Data Analytics

**IoT analytics** is the process of analyzing data generated by connected devices to obtain useful information.

Main challenges: huge data volume, real-time data flow, different data formats (XML, video, SMS), unstructured data and changing data models and meanings.

**Example:** Analyzing electricity consumption to identify energy waste.

### 2.9. IoT Security

IoT security protects connected devices, networks and data from unauthorized access.

Lecture examples include the 2016 Mirai-related DDoS attack disrupting Internet services in Europe and the US, and a DDoS attack disrupting building heating systems in Finland in 2016.

**DDoS (Distributed Denial of Service):** An attack that overwhelms a system with traffic from multiple sources, making its services unavailable.

### 2.10. User Interface (UI)

A **user interface** allows users to view information and control IoT devices.

A good UI should have a clean design, attractive visualization, interactivity, convenience and ease of use.

**Example:** A mobile application that monitors and controls room temperature.

---

## Chapter 3. Things and Smart Objects

### 3.1. Sensors and Actuators

| Component | Description |
|---|---|
| **Sensor — Input** | Measures a physical quantity and converts it into an analog or digital signal |
| **Actuator — Output** | Receives a control signal and produces a physical action or effect |

**Sensor senses. Actuator acts.**

**Example:** A soil moisture sensor detects dry soil, and a solenoid valve opens to supply water. Other automated systems include smart parking and smart irrigation.

### 3.2. Sensor Classification

| Classification | Types |
|---|---|
| External energy requirement | Active / Passive |
| Placement | Invasive / Non-invasive |
| Distance | Contact / Non-contact |
| Sensing mechanism | Optical, electrical, thermoelectric, electromechanical, piezoresistive, photoelastic, fluid mechanics |
| Sensing parameter | Temperature, pressure, motion, etc. |
| Application | Medical, manufacturing, agriculture |
| Measuring scale | Absolute / Relative |

### 3.3. Types of Sensors

| Sensor Type | Measures or Detects | Examples |
|---|---|---|
| Position | Absolute or relative position; linear, angular or multi-axis | Proximity sensor, potentiometer, inclinometer |
| Occupancy | Presence, even without movement | Radar sensor |
| Motion | Movement | PIR sensor |
| Velocity | Speed of movement | Velocity sensor |
| Acceleration | Change in velocity | Accelerometer |
| Force | Applied force | Tactile sensor |
| Pressure | Force per unit area | Barometer, piezometer |
| Flow | Fluid flow rate | Water meter, anemometer |
| Humidity | Water vapor or moisture; absolute or relative | Hygrometer, soil moisture sensor |
| Light | Presence or intensity of light | LDR, photodetector, flame sensor |
| Radiation | Environmental radiation | Geiger-Müller counter, neutron detector |
| Temperature | Heat or cold; contact or non-contact | Thermometer, temperature gauge, calorimeter |
| Acoustic | Sound | Microphone, hydrophone |
| Chemical | Chemical concentration | Smoke detector, breathalyzer |
| Biosensor | Biological elements (cells, tissues, enzymes, etc.) | Pulse oximeter, ECG, glucose sensor |

**Pressure formula:** $P=F/A$, where P is pressure, F is force and A is area.

#### Common IoT Sensor Modules

| Module | Function |
|---|---|
| MQ135 | Air quality and gas detection |
| DHT11 | Temperature and humidity |
| PIR | Motion detection |
| LDR | Light detection |
| Ultrasonic sensor | Distance measurement |
| IR sensor | Infrared detection |
| Pulse sensor | Pulse measurement |
| Sound sensor | Sound detection |

### 3.4. Sensors in Everyday Devices

**Smart Car:** Cameras, GPS, radar, infrared, ultrasonic, pressure, fuel, inertial, exhaust gas and air-conditioning sensors.

**Smartphone:** Accelerometer, gyroscope, magnetometer, GPS, proximity sensor, camera, microphone, fingerprint sensor, light sensor and barometric sensor.

### 3.5. Actuator Classification

Actuators can be classified by motion type (linear, rotary, one/two/three axes), power output (high, low, micro), binary or continuous output, application area and energy type.

| Energy Type | Examples |
|---|---|
| Mechanical | Lever, screw jack, hand crank |
| Electrical | Thyristor, transistor, diode |
| Electromechanical | AC motor, DC motor, stepper motor |
| Electromagnetic | Electromagnet, linear solenoid |
| Hydraulic | Hydraulic cylinder, pressure control valve |
| Pneumatic | Pneumatic cylinder, air motor |
| Smart Material | Bimetallic strip, piezoelectric bimorph, magnetostrictive material |

Other output devices shown in the lecture include relays, servo motors, LEDs and LCD displays.

**Binary output:** Two stable states, e.g. ON/OFF.

**Continuous output:** Multiple possible output values, e.g. motor position.

### 3.6. Smart Objects

A **smart object** is a physical object containing embedded technology that can sense, communicate and interact with its environment.

```mermaid
flowchart TD
    S[Sensors / Actuators] <--> P[Processing Unit]
    M[Memory] <--> P
    C[Communication Unit] <--> P
    B[Power Source] --> P
```

| Component | Function |
|---|---|
| Sensors/Actuators | Sense and interact with the environment |
| Processing Unit | Acquire and analyze data, coordinate actuators and control device functions |
| Memory | Store programs and application data |
| Communication Unit | Connect to other devices and networks |
| Power Source | Supply electrical energy |

Memory is commonly on-chip flash memory and includes **program memory** and **user memory**.

Smart objects may also contain communication ports, input/output interfaces, timers and counters. TelosB Mote is an example shown in the lecture.

**Resource limitations:** Moderate CPU power, low memory, narrowband communication, unreliable network connections and limited energy.

**Development trends:** Smaller devices, lower energy consumption, higher processing power, better connectivity and increased standardization.

---

## Chapter 4. UART Communication

### 4.1. Serial Communication

**Serial communication** sends data sequentially, one bit at a time.

| Type | Description |
|---|---|
| Synchronous | Sender and receiver share a clock signal |
| Asynchronous | Sender and receiver use independent clocks |

### 4.2. What is UART?

**UART (Universal Asynchronous Receiver Transmitter)** is a method of asynchronous serial communication, used since at least the 1960s. Its communication parameters are configurable, but both devices must use compatible settings.

UART uses two communication signal lines: **TX** (transmit data) and **RX** (receive data).

```text
UART A               UART B
TX  ----------------> RX
RX  <---------------- TX
GND ----------------- GND
```

TX connects to RX; both devices share a ground reference.

### 4.3. Baud Rate and Bit Rate

**Baud rate:** Number of transmitted symbols per second.

**Bit rate:** Number of transmitted bits per second (bps).

$$
\text{Bit Rate}=\text{Baud Rate}\times\text{Bits per Symbol}
$$

Common UART baud rates: 4800, 9600, 19200 and 38400. For ordinary binary UART communication, one symbol carries one bit.

### 4.4. Communication Modes

| Mode | Description | Diagram |
|---|---|---|
| Simplex | One direction only | A → B |
| Half Duplex | Both directions, but not simultaneously | A ↔ B (take turns) |
| Full Duplex | Both directions simultaneously | A ⇄ B |

### 4.5. UART Data Framing

A **UART frame** consists of a start bit, data bits, optional parity bit and stop bit(s).

```text
Idle | Start | D0 D1 D2 D3 D4 D5 D6 D7 | Parity | Stop | Idle
  1  |   0   |       Data (LSB first)  | Optional|  1   |  1
```

| Part | Function |
|---|---|
| Idle State | Transmission line is HIGH (1) |
| Start Bit | LOW (0), signals the start of transmission |
| Data Bits | Usually 8 bits; configurable from 5–9 |
| Parity Bit | Optional error detection bit |
| Stop Bits | HIGH (1), marks the end of transmission |

With parity enabled, the lecture describes 5–8 data bits. A 7-bit frame can be useful for ASCII characters. Data is usually transmitted **Least Significant Bit (LSB)** first.

### 4.6. Parity Bit

A **parity bit** helps detect transmission errors.

- **Even parity:** Total number of 1s, including the parity bit, must be even.
- **Odd parity:** Total number of 1s must be odd.

| Data | Number of 1s | Even parity bit | Odd parity bit |
|---|---:|---:|---:|
| 10110001 | 4 | 0 | 1 |
| 10110000 | 3 | 1 | 0 |

Parity detects errors that change an odd number of bits, but cannot detect every possible error.

### 4.7. UART Synchronization

Because UART has no shared clock, synchronization is performed using start and stop bits. A single transition cannot maintain synchronization indefinitely, and data bits alone may not indicate the start of a frame.

**Start bit:** Provides a HIGH-to-LOW transition so the receiver knows when to start sampling.

**Stop bit:** Returns the line to idle and prepares the receiver for the next frame.

Start and stop bits synchronize communication; they do not define the data length.

```mermaid
flowchart LR
    A[Parallel Data] --> B[Add UART Framing]
    B --> C[Serial Transmission]
    C --> D[Remove Framing]
    D --> E[Parallel Data]
```

The receiver samples data at the configured baud rate, removes start/parity/stop bits, and delivers data to its parallel bus.

### 4.8. Example: 9600 8N1

| Parameter | Value |
|---|---|
| Baud rate | 9600 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |

Total transmitted bits per frame:

$$1+8+1=10\text{ bits}$$

Time per bit:

$$T=\frac{1}{9600}\approx104.17\ \mu s$$

Effective data transfer:

$$\frac{9600}{10}=960\text{ bytes/s}$$

Data transmission efficiency:

$$\frac{8}{10}\times100\%=80\%$$

**ASCII example:** Sending OK requires two UART frames.

| Character | Decimal | Binary |
|---|---:|---|
| O | 79 | 01001111 |
| K | 75 | 01001011 |

### 4.9. Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Only two signal wires | Maximum data size of 9 bits in lecture configuration |
| No shared clock required | No built-in multi-master addressing |
| Configurable data frame | Baud rates must closely match |
| Optional error detection | Limited communication structure |
| Widely used and documented | — |

The lecture gives a maximum baud-rate difference of 10%. Treat this as the lecture's stated figure, not a universal hardware guarantee.

### 4.10. Applications and Standards

UART applications: microcontrollers, GPS receivers, Bluetooth modules, GSM/GPRS modems, RFID and wireless communication systems.

**RS-232:** An early serial communication standard developed in 1962.

Other modern communication standards mentioned: USB, HDMI, DisplayPort, DDR, Ethernet, PCI Express, SATA/SAS and Thunderbolt.

---

## Chapter 5. Smart Home Monitoring

### 5.1. ESP8266 and ThingSpeak

The lecture demonstrates smart home monitoring using **ESP8266**, sensors, Wi-Fi and a cloud server.

- **ESP8266:** A microcontroller with Wi-Fi connectivity.
- **NodeMCU:** A development board used to program and connect the ESP8266.
- **ThingSpeak:** A cloud platform used to collect, store and visualize IoT data.

### 5.2. System Architecture

Five ESP8266 devices operate in a **star topology**.

```mermaid
flowchart LR
    A[ESP2: Light] --> S[ESP1: Local Server]
    B[ESP3: Pulse] --> S
    C[ESP4: Vibration] --> S
    D[ESP5: Temperature and Humidity] --> S
    S --> R[Wi-Fi Router / Internet]
    R --> T[ThingSpeak Cloud]
    T --> U[Web / Mobile User]
```

Every ESP8266 device requires a unique ID.

### 5.3. ThingSpeak Configuration

| Component | Purpose |
|---|---|
| User Account | Access the cloud platform |
| Channel | Store collected data |
| Fields | Store individual sensor measurements |
| Channel ID | Identify the channel |
| Write API Key | Authorize data uploads |
| Private View | View private sensor data |
| Numeric Display | Display current measurements |
| Graphs | Visualize changes over time |

Create an account and channel, configure the fields, select Private View → Add Widgets → Numeric Display, and obtain the Channel ID and Write API Key from the channel's API Keys page. Do not publish real private API keys.

### 5.4. Arduino IDE Configuration

1. Install Arduino IDE.
2. Add the ESP8266 Board Manager URL in File → Preferences → Additional Board Manager URLs.
3. Install **esp8266 by ESP8266 Community** through Tools → Board → Board Manager.
4. Select **NodeMCU 1.0 (ESP-12E Module)** and reopen the IDE.
5. Install the required sensor libraries.
6. Connect each board via USB, select the correct COM port (COM3 in the example), compile and upload the corresponding program.
7. Check Serial Monitor and ThingSpeak results.

ESP8266 Board Manager URL: http://arduino.esp8266.com/stable/package_esp8266com_index.json

Required libraries for DHT11:
- Adafruit DHT Sensor Library (DHT.h).
- Adafruit Unified Sensor.

Libraries can be installed through Library Manager, ZIP import (Sketch → Include Library → Add .Zip Library) or manual extraction into the sketchbook location followed by restarting Arduino IDE.

If the COM port is not detected, install the USB-to-UART bridge driver as described in the lecture.

### 5.5. System Output

**Serial Monitor** displays data from the local server and individual ESP8266 clients. Select the correct port before opening it.

ThingSpeak: Channels → My Channels → Monitoring Four Sensors in Star Topology → Private View.

Graphs display temperature, humidity, light, pulse and vibration. The demonstration shows how sensor data travels from physical devices to a local server, cloud platform and user interface.

---

## Chapter 6. IoT Architecture

### 6.1. What is IoT Architecture?

**IoT architecture** defines the structure and organization of an IoT system. It describes how data is collected, transported, analyzed and acted upon.

Main design factors: scalability, security, constrained devices, massive data, data analysis and support for legacy devices.

### 6.2. Basic Three-Layer Architecture

| Layer | Function |
|---|---|
| 3. Application | Provides application-specific services: smart home, city, healthcare |
| 2. Network | Connectivity, data transmission and processing |
| 1. Perception | Sensors gather information from the physical environment |

```mermaid
flowchart BT
    P[1. Perception Layer] <--> N[2. Network Layer]
    N <--> A[3. Application Layer]
```

The basic model does not fully address compatibility, security, safety, reusability, heterogeneity and interoperability.

### 6.3. Vertical Silos

A **vertical silo** is an isolated system designed for a specific application, with limited communication with other systems.

For example, a building security system and an air-conditioning system may operate separately. A common service layer allows these systems to exchange information.

### 6.4. oneM2M Architecture

**oneM2M**, presented in the lecture as an initiative proposed by ETSI, provides a common service layer to connect heterogeneous IoT devices and applications. It addresses heterogeneity of devices, software and access methods.

```mermaid
flowchart TD
    A[Automotive App] <--> S[Common Service Layer / APIs]
    B[Home App] <--> S
    C[Energy App] <--> S
    S <--> N[Network Layer: Wi-Fi, LoRa, IEEE 802.15.4]
```

| Layer | Function |
|---|---|
| Application Layer | Provides application-specific services |
| Services Layer | Provides common services and APIs |
| Network Layer | Connects devices and communication networks |

**Example:** When a security system detects an empty building, it automatically turns off lights and reduces air-conditioning.

### 6.5. IoT World Forum (IoTWF) Architecture

The **IoTWF architecture**, developed by a committee led by Cisco, IBM, Rockwell Automation and others, divides an IoT system into seven layers.

| Layer | Function |
|---|---|
| 7. Collaboration & Processes | People, communication, business decisions |
| 6. Application | Monitoring, control, reporting |
| 5. Data Abstraction | Data integration and consistent formats |
| 4. Data Accumulation | Capture and store data |
| 3. Edge Computing (Fog) | Filter, compress, analyze and validate data |
| 2. Connectivity | Communication and network transport |
| 1. Physical Devices & Controllers | Sensors, actuators and physical objects |

```mermaid
flowchart BT
    L1[1. Physical Devices and Controllers] <--> L2[2. Connectivity]
    L2 <--> L3[3. Edge Computing]
    L3 <--> L4[4. Data Accumulation]
    L4 <--> L5[5. Data Abstraction]
    L5 <--> L6[6. Application]
    L6 <--> L7[7. Collaboration and Processes]
```

Data flows from edge to center; control flows from center to edge.

**Layer 3:** Data reduction, filtering, cleaning, compression, validation and alert generation. Process information as early and as close to the network edge as possible.

**Layer 4:** Converts event-based data into stored data that can be queried.

**Layer 5:** Integrates different data formats, ensures consistent meanings and checks data completeness.

**Layer 6:** Interprets data through monitoring, reporting and control applications.

**Layer 7:** Shares information to support collaboration and decisions.

Advantages: modularity, multi-vendor support, clearly defined interfaces, interoperability and layered security at transitions between levels.

### 6.6. Simplified IoT Architecture

Two parallel stacks:

| Core IoT Functional Stack | IoT Data Management and Compute Stack |
|---|---|
| Applications | Cloud |
| Communication Network | Fog |
| Things: Sensors and Actuators | Edge |

Security applies across both stacks. The communication stack includes access networks, gateways, backhaul networks, transport and application protocols such as CoAP and MQTT.

#### Edge vs. Fog vs. Cloud Computing

| Feature | Edge | Fog | Cloud |
|---|---|---|---|
| Location | On or near devices | Intermediate network nodes | Remote data centers |
| Latency | Low | Low to medium | Generally higher |
| Computing resources | Limited | Medium | Large |
| Main purpose | Immediate local processing | Aggregation and preprocessing | Large-scale storage and analysis |

---

## Chapter 7. IoT Access Technologies

### 7.1. Communication Criteria

**Access technologies** allow smart objects to communicate with other devices and networks.

Six major selection criteria: range, frequency bands, power consumption, topology, constrained devices and constrained-node networks.

Wireless communication is popular because it supports mobility and easy deployment.

### 7.2. Communication Range

| Range | Distance | Technologies |
|---|---|---|
| Short | Tens of meters | IEEE 802.15.1 Bluetooth, IEEE 802.15.7 Visible Light Communication |
| Medium | Tens to hundreds of meters | IEEE 802.11 Wi-Fi, IEEE 802.15.4 WPAN, IEEE 802.15.4g SUN, Ethernet, narrowband PLC |
| Long | Over 1.6 km | Cellular (2G/3G/4G), LPWA, LoRaWAN, IEEE 802.11ah, optical fiber, broadband PLC |

**LPWA:** Low-Power Wide-Area communication.

**PLC:** Power Line Communication.

**SUN:** Smart Utility Network.

### 7.3. Comparison of Access Technologies

Values from the comparison table on slide 33:

| Technology | Maximum Data Rate | Range | Topology | Frequency | IP at Node |
|---|---:|---:|---|---|---|
| Wi-Fi | 72 Mbps | 100 m | Star | 2.4 GHz | Yes |
| BLE | 2 Mbps | 750 m | P2P / Mesh | 2.4 GHz | No |
| Thread | 250 kbps | 100 m | Mesh / Star | 2.4 GHz | Yes |
| Sub-GHz (TI) | 200 kbps | 4 km | Star | Sub-GHz | No |
| Sigfox | 100 bps | 25 km | Star | Sub-GHz | No |
| Zigbee | 250 kbps | 130 m | Mesh / Star | 2.4 GHz | No |
| LoRa | 50 kbps | 10 km | Star of Stars | Sub-1GHz | No |

Wi-Fi uses access points; BLE commonly uses smartphones. The lecture shows battery life ranging from one year to several years depending on technology and conditions. Actual range, speed and battery life depend on device configuration and environment.

### 7.4. Frequency Bands

Radio spectrum is regulated by organizations such as ITU, FCC and TRAI.

| Feature | Licensed Spectrum | Unlicensed Spectrum |
|---|---|---|
| Access | Usually requires licensed service | Shared access under regulations |
| Interference protection | Regulated | Not guaranteed |
| Examples | Cellular, NB-IoT | Wi-Fi, BLE, Zigbee, LoRa |
| Typical use | Long-range connectivity | Local and low-power networks |

| Technology | Typical Frequency in Lecture |
|---|---|
| Cellular | 900–2100 MHz |
| NB-IoT | 700–900 MHz |
| Wi-Fi | 2.4 GHz, 5 GHz |
| BLE | 2.4 GHz |
| Zigbee | 2.4 GHz and some sub-GHz bands (e.g. 915 MHz) |
| LoRa | 868 MHz and other regional sub-GHz bands |

**ISM:** Industrial, Scientific and Medical radio bands.

### 7.5. Circuit Switching

In **circuit switching**, a communication path is established before data transmission begins.

Examples: traditional telephone networks, PBX systems and data switches.

Disadvantages: connection establishment delay and unused channel capacity.

### 7.6. Power Consumption

| Grid-Powered Nodes | Battery-Powered Nodes |
|---|---|
| Connected to electricity supply | Powered by batteries |
| Fewer energy limitations | Limited energy |
| Less mobile | More flexible and mobile |
| Requires access to power | Requires energy-efficient communication |

Power consumption comparison from slide 131:

| Technology | Standard | Sleep | Idle | TX | RX | Power Supply |
|---|---|---:|---:|---:|---:|---:|
| Bluetooth | IEEE 802.15.1 | 9 µA | 35 mA | 39 mA | 37 mA | 3.3 V |
| Zigbee | IEEE 802.15.4 | 12 µA | 50 mA | 52 mA | 54 mA | 3.3 V |
| Wi-Fi | IEEE 802.11b | 30 µA | 245 mA | 251 mA | 248 mA | 5 V* |
| LoRaWAN | LoRaWAN | 0.1 µA | 1.4 mA | 44 mA | 12 mA | 3.3 V |
| NB-IoT | 3GPP NB-IoT | 3 µA | 6 mA | 220 mA | 46 mA | 3.6 V |

*ESP8266 operates at 3.3 V. These are example current values from the lecture, not universal specifications.

### 7.7. Network Topology

A **network topology** describes how devices are connected.

| Topology | Description |
|---|---|
| Star | All nodes connect to a central coordinator |
| Mesh | Nodes connect through multiple paths |
| Cluster Tree | Nodes are organized into hierarchical groups |

```mermaid
flowchart TD
    subgraph Star
        A[Coordinator] --- B[Node]
        A --- C[Node]
        A --- D[Node]
    end
    subgraph Mesh
        E[Node] --- F[Node]
        F --- G[Node]
        G --- E
        G --- H[Node]
        H --- F
    end
    subgraph Cluster_Tree
        I[Root] --- J[Router]
        I --- K[Router]
        J --- L[Node]
        J --- M[Node]
        K --- N[Node]
    end
```

Short-range and long-range technologies commonly use star topology. Medium-range technologies may use star, mesh or peer-to-peer topology. Indoor Wi-Fi commonly uses star; IEEE 802.15.4, 802.15.4g and IEEE 1901.2a PLC are often deployed as mesh.

**FFD (Full Function Device):** Implements full network functions.

**RFD (Reduced Function Device):** Implements a limited set of network functions for specialized tasks.

### 7.8. Constrained Devices and Networks

A **constrained device** has limited memory, processing power, energy or communication capacity.

An **LLN (Low-Power and Lossy Network)** is a network containing resource-constrained nodes and potentially unreliable communication links.

| Term | Meaning |
|---|---|
| Data Rate | Theoretical transmission speed |
| Throughput | Actual successful data transmission rate |
| Latency | Time delay during communication |
| Determinism | Predictability of communication timing |
| Payload | Useful transmitted data |
| Overhead | Additional protocol information |
| MTU | Maximum Transmission Unit |
| Fragmentation | Dividing large packets into smaller parts |

Actual throughput is generally lower than the theoretical data rate (lecture range: 100 bps to tens of Mbps).

| Technology | Packet Size |
|---|---:|
| IPv6 minimum MTU | 1280 bytes |
| IEEE 802.15.4 frame | 127 bytes |
| LoRaWAN payload in lecture | 19–250 bytes |

**6LoWPAN** helps transmit IPv6 packets over constrained networks. **TSCH** helps address predictable communication timing and latency requirements.

Other access technologies shown in the lecture include WirelessHART, NFC, Z-Wave, HaLow, NWave, NB-IoT, 4G and 5G.

---

## Chapter 8. I2C Communication

### 8.1. What is I2C?

**I2C (Inter-Integrated Circuit)** is a synchronous serial communication protocol introduced by Philips Semiconductor (now NXP) in 1982. The lecture notes that no license has been needed since 2006.

It uses a shared clock to synchronize data transmission, avoiding timing drift associated with independent clocks.

Two signal lines:
- **SDA (Serial Data):** Transfers data.
- **SCL (Serial Clock):** Provides clock synchronization.

```text
                 VCC         VCC
                  |           |
               Pull-up     Pull-up
                  |           |
Master SCL -------+-----------|------- SCL Slave
Master SDA -------------------+------- SDA Slave
Master GND --------------------------- GND Slave
```

Both lines are normally HIGH when the bus is idle.

The **master** (controller) initiates communication and generates the clock. The **slave** (target) responds to its assigned address.

### 8.2. I2C Communication Modes

| Mode | Maximum Speed |
|---|---:|
| Standard Mode | 100 kbps |
| Fast Mode | 400 kbps |
| Fast Mode Plus | 1 Mbps |
| High-Speed Mode | 3.4 Mbps |
| Ultra-Fast Mode | 5 Mbps |

The first three modes have similar implementations with different timing requirements. Higher-speed modes require appropriate controller support.

### 8.3. I2C Start and Stop Conditions

```text
START condition             STOP condition
SCL: ────────── HIGH        SCL: ────────── HIGH
SDA: ─────┐                 SDA:      ┌──── HIGH
          └──── LOW              LOW ─┘
     HIGH → LOW                 LOW → HIGH
```

**START:** SDA changes from HIGH to LOW while SCL remains HIGH.

**STOP:** SDA changes from LOW to HIGH while SCL remains HIGH.

**Idle:** Both SDA and SCL are HIGH.

During normal data transmission, SDA is stable while SCL is HIGH.

### 8.4. I2C Addressing and Data Frame

A standard I2C address field contains **7 address bits + 1 R/W bit**.

| R/W Bit | Operation |
|---|---|
| 0 | Master writes to slave |
| 1 | Master reads from slave |

The Arduino Wire library uses 7-bit device addresses. Addresses 0–7 are reserved according to the lecture, so normal device addresses start from 8 (other reserved addresses also exist).

```text
START | Address | R/W | ACK | Data | ACK/NACK | STOP
       (7 bits)  (1)   (1)  (8 bits)   (1)
```

### 8.5. ACK and NACK

**ACK (Acknowledgement):** The receiver acknowledges the address or data byte. SDA is LOW (0) during the ninth clock pulse.

**NACK (Not Acknowledgement):** SDA remains HIGH (1).

A NACK after an address can indicate that no device responded to that address. A master can also use NACK to indicate that it has finished reading.

### 8.6. I2C Read and Write Operations

| Operation | Data Sender | ACK/NACK Sender (data phase) |
|---|---|---|
| Write | Master | Slave |
| Read | Slave | Master |

Multiple data bytes can be transmitted in one message.

**Example — Writing two bytes:**

```text
START → Address → W(0) → ACK → Data 1 → ACK → Data 2 → ACK → STOP
```

**Example — Reading two bytes:**

```text
START → Address → R(1) → ACK → Data 1 → ACK → Data 2 → NACK → STOP
```

### 8.7. Arduino Wire Library

The **Wire.h** library allows Arduino and NodeMCU devices to communicate using I2C/TWI.

**TWI:** Two-Wire Interface.

| Function | Purpose |
|---|---|
| begin() | Initialize I2C |
| end() | End I2C operation |
| beginTransmission() | Start communication with a device |
| endTransmission() | Complete transmission |
| write() | Send data |
| read() | Read received data |
| requestFrom() | Request data from a device |
| available() | Check available received bytes |
| setClock() | Configure clock speed |
| onReceive() | Register a receive callback |
| onRequest() | Register a request callback |
| setWireTimeout() | Configure timeout |
| getWireTimeoutFlag() | Check timeout status |
| clearWireTimeoutFlag() | Clear timeout status |

**Short example — Master writes data:**

```cpp
#include <Wire.h>

void setup() {
    Wire.begin();

    Wire.beginTransmission(8);
    Wire.write("Hello Arduino");
    Wire.endTransmission();
}

void loop() {}
```

The lecture's practical demonstration shows NodeMCU and Arduino exchanging messages through I2C. The Serial Monitor displays messages such as Hello NodeMCU and Hello Arduino.

---

## Final Review

### UART vs. I2C

| Feature | UART | I2C |
|---|---|---|
| Communication | Asynchronous | Synchronous |
| Clock signal | No shared clock | Shared clock |
| Signal wires | TX, RX | SDA, SCL |
| Addressing | No built-in addressing | Device addresses |
| Synchronization | Start and stop bits | Clock signal |
| Error/response mechanism | Optional parity | ACK/NACK |
| Multiple devices | Mainly point-to-point | Multiple addressed devices |
| Common speed | 9600 baud | 100 or 400 kbps |
| Data transmission | Can be full duplex | Shared bidirectional data line |
| Idle state | TX HIGH | SDA and SCL HIGH |

### Essential Technical Values

| Concept | Value |
|---|---|
| Standard UART data size | 8 bits |
| UART 8N1 frame size | 10 bits |
| 9600 8N1 throughput | 960 bytes/s |
| I2C standard address | 7 bits |
| I2C ACK/NACK | Ninth clock pulse |
| I2C standard mode | 100 kbps |
| I2C fast mode | 400 kbps |
| IPv6 minimum MTU | 1280 bytes |
| IEEE 802.15.4 maximum frame | 127 bytes |
| Basic IoT architecture | 3 layers |
| IoTWF architecture | 7 layers |
| Smart object components | 5 components |
| Smart home demo | 5 ESP8266 devices |

### Essential Formulas

| Formula | Purpose |
|---|---|
| $P=F/A$ | Pressure |
| $R_b=R_s\times k$ | Bit rate = baud rate × bits per symbol |
| $T_{bit}=1/R_b$ | Duration of one bit |
| $N_{frame}=N_{start}+N_{data}+N_{parity}+N_{stop}$ | UART frame size |
| $f=R_b/N_{frame}$ | Effective frame rate |
| $\eta=(N_{data}/N_{frame})\times100\%$ | Transmission efficiency |

---

**Study note:** These notes cover all eight subject areas of the 149-slide lecture. Repeated illustrations, quotations, acknowledgements and individual IDE screenshots are omitted. Interactive diagrams and charts from the chat version are represented as GitHub-compatible Mermaid diagrams, text diagrams, examples and tables. Some short formulas, examples and explanations are supplementary study aids.

**Lecture references:** David Hanes et al., *IoT Fundamentals: Networking Technologies, Protocols, and Use Cases for the Internet of Things* (2018); Mayur Ramgir, *Internet of Things: Architecture, Implementation and Security* (2020); Brock J. LaMeres, *Embedded Systems Design*; VGU IoT lecture slides.
