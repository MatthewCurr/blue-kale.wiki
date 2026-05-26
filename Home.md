# Blue-Kale: Gesture-Based Accessible Music System

## Team Members and Roles

### Matthew Curran (46971733)

#### Responsible for Zephyr Base Station:
- Receiving gesture classifications from the ESP32-CAM development board (via PC) and motion/orientation data from the XIAO sensors nodes via BLE.
- Managing BLE communication between multiple wireless nodes (PC and XIAO boards).
- Processing gesture and translating Accel/Gyro data into pitch. 
- Determining current instrument mode via gesture commands. 
- Actuating Digital Speaker, outputting note based on current mode and pitch, when correct gesture received. 

#### Involvement

Project involvement will focus on the development and integration of the Zephyr base station. I will contribute to the implementation of the BLE communication between the base node, ESP32-CAM module and 'wearable' zephyr mobile nodes, as well as the logic for interpreting gesture and motion data, i.e. "Swipe" -> Mode Change, "Pinch" -> Play Note, Accel/Gyro Angle -> Change Pitch played. My core contribution will be implementing audio output via I2S on the digital speaker, including configuration and wiring. Additionally, I will be involved in testing communication between the nodes, debugging errors and unintended behaviour, and contributing to and updating the wiki and project progress. 

### Jack Boyd (47500037)
#### Responsible for ESP32-CAM Camera Node
- Configuring the ESP32-CAM development board for continuous streaming.
- Implementing wireless video transmission between the ESP32-CAM and external computer.
- Developing computer vision and machine learning pipeline - Gesture Recognition.
- Implementing sending of gesture packets from PC to XIAO base station.

#### Involvement
My involvment of the project includes configuring the ESP32 cam module to send video packets wirelessly using WI-FI either using its own custom network or joining a pre-configured network. I will need figure the optimal resolution so that a machine learning algorithm can accurately identify hand landmarks, but so that it also doesn't not significantly impact the frame rate causing severe input delay.  I will be creating a driver to read the video transmission and piping that into a Machine Learning algorithm (media-Pipe) to determine hand gestures, hand position. This will then be sent to a the base station (Xiao Ble) using JSON format via UART.

### Tianyu Wang (47068434)
#### Responsible for Wearable XIAO Motion Sensor Node:
- Developing the XIAO BLE nRF52840 wearable node for detecting arm orientation and motion.
- Collecting raw accelerometer and gyroscope data using the Zephyr Sensor API.
- Implementing sensor fusion to estimate arm angle from accelerometer and gyroscope readings.
- Detecting motion patterns such as arm movement, shaking, raising, lowering, and stillness using accelerometer data.
- Packaging angle and motion data into a wireless message format and transmitting it to the base station using Bluetooth Low Energy, most likely through Nordic UART Service (NUS) or a custom BLE GATT service.
- Testing sensor accuracy, BLE transmission stability, and real-time responsiveness.

#### Involvement

My involvement in the project focuses on the wearable XIAO BLE nRF52840 motion sensing node. I will be responsible for integrating the accelerometer and gyroscope with Zephyr, sampling raw IMU data, and processing it to estimate the user's arm angle and motion state. Since accelerometer data alone is noisy during movement and gyroscope data can drift over time, I will implement a sensor fusion approach, such as a complementary filter, to combine both sources and produce a more stable angle estimate. I will also develop simple motion detection logic based on acceleration magnitude and direction changes. After processing, the wearable node will transmit angle, motion, and status data to the base station via BLE, most likely using NUS or a custom GATT characteristic. I will contribute to system testing, debugging BLE communication, documenting the sensor node design, and updating the wiki with implementation progress and results.


# Project Overview

## Project Description

This project aims to develop an accessible gesture-controlled music system using embedded systems, wireless communication, and computer vision. The system allows users to create and control music through arm movements and hand gestures rather than relying on physical interaction with an instrument. The project is intended to improve accessibility for users with limited mobility while also exploring alternative methods of musical interaction.

The system consists of wearable Zephyr-based sensor/mobile nodes containing accelerometers and gyroscopes, an ESP32-CAM module for streaming video data, a computer used for hand gesture recognition, and a central Zephyr base station responsible for processing incoming data and generating audio output. Motion and gesture data are transmitted wirelessly via Bluetooth Low Energy (BLE) to the base station, where sound control logic is performed in real time.

Different combinations of gestures and arm orientations are used to control musical behaviour, including triggering notes, changing pitch, (adjusting volume?), and switching between instrument modes such as piano and synthesizer output. Audio is generated through an I2S digital speaker system connected to the base station.


## Project Block Diagram

```mermaid
graph LR

    subgraph Camera
        C[ESP32<br>Camera]
        CM[ESP32-CAM<br>Development Board]
    end

    subgraph Machine Learning / Gesture Recognition
        PC[PC]
    end

    subgraph Wearable_Node["Wearable Accelerometer / Gyroscope"]
        S[XIAO Sensor Node]
    end

    subgraph Base_Node["Base Processing Node"]
        B[XIAO Base Node]
    end

    subgraph I2S Digital Speaker
        SP[Speaker]
    end

    P[Power Supply]

    P --> CM
    P --> S
    P --> B
    P --> SP

    C -->|Video Stream| CM -->|Video Stream| PC -->|Gesture Data| B

    S -->|Motion Data| B
    B -->|I2S Data| SP
```

### Software Flow Charts
#### Wearable XIAO Node Software Flow

```mermaid
flowchart TD

A(("System Start"))
--> B["Initialise Zephyr<br>drivers and BLE stack"]
--> C["Initialise IMU sensor<br>accel + gyro"]
--> D["Start BLE advertising<br>or connect to base"]
--> E[/"Read accelerometer<br>and gyroscope data"/]
--> F["Apply sensor fusion<br>to estimate angle"]
--> G["Detect motion state"]
--> H["Package data message"]
--> I["Send message via BLE"]
--> J["Wait until next<br>sampling interval"]

J --> E
```

#### Camera Node Software Flow

```mermaid
flowchart TD

A["System Start"]
--> B["Initialise ESP32-CAM"]
--> C["Connect to WiFi"]
--> D["Start camera stream server"]
--> E["Capture video frame"]
--> F["Transmit video stream to PC"]
--> G["Wait for next frame"]

G --> E
```

#### Base Node Software Flow

```mermaid
flowchart TD

    A((Start))

    B[/Receive Gesture Data<br>from PC/]
    C[/Receive Motion Data<br>from Sensor Node/]

    D[Buffer Incoming Data]

    E[Process Data and<br>Determine Gesture]

    F{Gesture detected?}

    G[Map to Music Command<br>Note / Pitch / Mode]

    H[Generate Audio Data]

    I[/Output via I2S<br>to Speaker/]

    J[Wait for next packet]

    A --> B
    B --> C

    C --> D

    D --> E
    E --> F

    F -- Yes --> G --> H --> I --> J
    F -- No --> J

    J --> B
    J --> C
```

## DIKW Pyramid Abstraction

The project can be broken down to the layers of the DIKW (Data, Information, Knowledge, Wisdom) Pyramid as follows:

---
### 1. Data
Raw sensor readings are collected from:
- Accelerometers
- Gyroscopes
- Camera - Video

These inputs consist of numerical motion data, orientation values, and hand positions.

### 2. Information
The raw sensor data is processed using sensor fusion and gesture recognition algorithms (ML) to determine:
- Arm orientation
- Movement direction
- Hand gestures

### 3. Knowledge
The interpreted gestures and orientation are mapped to musical functions such as:
- Triggering notes
- Adjusting pitch
- Switching instruments/modes

The system understands combinations of gestures and arm movements as specific musical commands.

### 4. Wisdom
The final system enables users with limited mobility to interact with music in a more accessible manner. By translating body movements into music, the project demonstrates how embedded systems and machine learning can improve accessibility and creative interaction.

---

### Example Operation Scenario
A user raises their arm while performing a pinch gesture detected by the camera. The wearable sensor node detects the arm angle, while the ESP32-CAM recognises the pinch gesture. The base station combines both inputs to trigger a piano note whose pitch depends on the arm orientation. A second gesture (swipe) can change the instrument mode to a synthesizer sound.

Raw Data -> Gesture Interpretation -> Music Command -> Accessible Music System 

## Sensor Integration

The wearable sensor node uses the XIAO BLE nRF52840 board to collect motion and orientation data from the user's arm. The board contains an inertial measurement unit (IMU), which provides accelerometer and gyroscope readings. These readings are used to estimate the user's arm angle and detect motion events.

### Accelerometer

The accelerometer measures linear acceleration along the X, Y, and Z axes. In this project, accelerometer data is used for two main purposes:

1. Estimating the static tilt angle of the user's arm relative to gravity.
2. Detecting motion events such as sudden movement, shaking, raising, lowering, or stillness.

When the user's arm is relatively stationary, the accelerometer can provide a reliable estimate of orientation because gravity is the dominant acceleration. However, during fast motion, the accelerometer becomes noisy because it also measures movement acceleration.

### Gyroscope

The gyroscope measures angular velocity around the X, Y, and Z axes. It is useful for tracking fast changes in arm angle because it responds quickly to rotation. However, gyroscope integration can accumulate drift over time. Therefore, the gyroscope cannot be used alone for long-term angle estimation.

### Sensor Fusion

To improve angle estimation, the project combines accelerometer and gyroscope data using a complementary filter. The gyroscope provides short-term responsiveness, while the accelerometer provides long-term correction against drift.

A simplified complementary filter can be expressed as:

```text
angle_gyro = previous_angle + gyro_rate * dt
angle_accel = atan2(accel_axis_1, accel_axis_2)
fused_angle = alpha * angle_gyro + (1 - alpha) * angle_accel
where
dt = sampling time interval
alpha = filter weighting factor, for example 0.95 to 0.98
```

The fused angle is then used by the base station to control musical pitch. For example, a higher arm angle can correspond to a higher pitch, while a lower arm angle can correspond to a lower pitch.

### Motion Detection

In addition to angle estimation, the wearable node detects motion using acceleration magnitude:

```text
accel_magnitude = sqrt(ax^2 + ay^2 + az^2)
```

The motion state can be classified using threshold-based logic:

```
If acceleration change is small:
    motion_state = STILL
If acceleration increases above a motion threshold:
    motion_state = MOVING
If acceleration changes rapidly over a short period:
    motion_state = SHAKE
If fused angle increases consistently:
    motion_state = ARM_RAISING
If fused angle decreases consistently:
    motion_state = ARM_LOWERING
```

### Camera 

The project also integrates an ESP32-CAM module to provide vision-based hand gesture recognition. The camera captures a continuous video stream of the user's hand movements and transmits the frames wirelessly to an external computer. Due to the computational limitations of the ESP32 development board, the machine learning-based gesture recognition is performed on the computer rather than directly on board.

The camera system is responsible for detecting hand gestures to control the music system, including:
- Pinch gestures for triggering notes.
- Swipe gestures for changing instrument modes.
- Open and closed-hand gestures for additional controls. 

## Wireless Network Communication

The system uses Bluetooth Low Energy (BLE) as the main communication method between the wearable XIAO sensor nodes and the Zephyr base station. Each wearable node acts as a BLE peripheral device, while the base station acts as the BLE central device. The base station receives motion and gesture-related data from multiple nodes and combines this information with gesture recognition results from the ESP32-CAM pipeline.

The ESP32-CAM module streams video frames to an external computer over WiFi using a video stream. The external computer performs machine learning-based gesture recognition using computer vision techniques before transmitting the recognised gesture result to the Zephyr base station XIAO board via BLE. 

The main wireless data transmitted from the XIAO wearable node includes:

- Node ID
- Timestamp
- Fused arm angle
- Raw or processed accelerometer data
- Raw or processed gyroscope data
- Detected motion state
- Battery or node status if available

Meanwhile, the main wireless data transmitted from the PC via BLE include:

- Gesture ID
- Timestamp

The initial implementation for BLE communication is expected to use Nordic UART Service (NUS), because it provides a simple UART-like BLE communication channel. If more structured data transfer is required later, a custom BLE GATT service may be implemented.

### Network Topology

```text
+-----------------------+              BLE / NUS           +----------------------+
| XIAO Wearable Node 1  |  ----------------------------->  |                      |
| Accelerometer + Gyro  |                                  |                      |
| Angle + Motion Data   |                                  |                      |
+-----------------------+                                  |                      |
                                                           |                      |
+-----------------------+              BLE / NUS           |                      |
| XIAO Wearable Node 2  |  ----------------------------->  |                      |
| Accelerometer + Gyro  |                                  | Zephyr Base Station  |
| Angle + Motion Data   |                                  |                      |
+-----------------------+                                  | Receives sensor data |
                                                           | Processes gestures   |
                                                           | Generates sound      |
+-----------------------+    BLE / NUS Gesture Data        | Controls speaker     |
|      PC Gesture       |  ----------------------------->  |                      |
|      Recognition      |                                  +----------+-----------+
|                       |                                             |
+-----------+-----------+                                             | I2S
            ^                                                         v
            | WiFi                                         +----------------------+
            |                                              | MAX98357 Speaker     |
+-----------------------+                                  +----------------------+
|   ESP32-CAM Module    |
|     Video Stream      |
+-----------+-----------+

```

### BLE Message Format

The wearable node sends a compact message containing the current motion state and angle estimate. A possible message format is:

```text
NODE_ID, TIMESTAMP_MS, ANGLE_DEG, MOTION_STATE, AX, AY, AZ, GX, GY, GZ
```

Example:

```text
1, 15230, 43.5, ARM_RAISING, 0.12, 0.85, 0.41, 1.20, -0.15, 0.08
```

The gesture recognition system will transmit a simplified gesture packet such as:

```text
GESTURE_ID, TIMESTAMP_MS
```

Example:

```text
PINCH, 18342
```

The fields are defined as follows:

| Field | Description |
|---|---|
| NODE_ID | Identifies which wearable node sent the data |
| TIMESTAMP_MS | Local timestamp in milliseconds |
| ANGLE_DEG | Fused arm angle calculated from accelerometer and gyroscope |
| MOTION_STATE | Classified motion state, such as STILL, MOVING, SHAKE, ARM_RAISING, or ARM_LOWERING |
| AX, AY, AZ | Accelerometer readings |
| GX, GY, GZ | Gyroscope readings |
| GESTURE_ID | Gesture recognised by the computer vision algorithm

For the final implementation, the data may be transmitted either as a comma-separated string for easier debugging or as a binary packet for lower bandwidth and faster processing.

### Message Protocol Diagram

#### XIAO Sensor Node

```text
XIAO Wearable Node                         Zephyr Base Station
        |                                           |
        |--- BLE advertising ---------------------->|
        |                                           |
        |<-- Connection established ----------------|
        |                                           |
        |--- Send sensor packet ------------------->|
        |    NODE_ID, angle, motion, accel, gyro    |
        |                                           |
        |--- Send updated sensor packet ----------->|
        |    NODE_ID, angle, motion, accel, gyro    |
        |                                           |
        |                                           |--- Map angle to pitch
        |                                           |--- Combine with gesture mode
        |                                           |--- Generate audio output
        |                                           |
        |<-- Optional ACK / status response --------|
        |                                           |
```

#### Camera Node
```text
ESP32-CAM                  PC Gesture Recognition           Zephyr Base Station
     |                                  |                               |
     |--------- Video stream ---------->|--- BLE advertising ---------->|
     |                                  |                               |
     |                                  |<-- Connection established ----|
     |                                  |                               |
     |                                  |                               |
     |                                  |--- BLE gesture packet ------->|
     |                                  |    PINCH / SWIPE / OPEN_HAND  |               
```

### Required Data Rate

The wearable node does not need to transmit raw IMU data at a very high rate. A practical target is approximately 20 to 50 packets per second. This is fast enough for responsive musical control while keeping BLE traffic manageable. If the data rate becomes too high, the node can process sensor fusion locally and transmit only the fused angle and motion state.

The ESP32-CAM video stream requires a significantly higher data rate than the wearable nodes. Because of this, video frames are transmitted over WiFi rather than BLE. The computer vision system processes the video stream locally and only transmits lightweight gesture classification results to the Zephyr base station via BLE, reducing wireless bandwidth usage and embedded processing requirements.

## Algorithm Schemes Used

The wearable sensor node uses two main algorithmic components: sensor fusion and motion classification.

### 1. Sensor Fusion for Arm Angle Estimation

The angle of the user's arm is estimated using data fusion from the accelerometer and gyroscope. The accelerometer provides a gravity-based angle estimate, while the gyroscope provides angular velocity. A complementary filter combines both readings.

The algorithm is:

```text
1. Read accelerometer data ax, ay, az.
2. Read gyroscope data gx, gy, gz.
3. Calculate accelerometer-based angle using atan2.
4. Integrate gyroscope angular velocity over time.
5. Combine both estimates using a complementary filter.
6. Output the fused angle in degrees.
```

The complementary filter is suitable for this project because it is lightweight, real-time capable, and practical for an embedded system running Zephyr RTOS.

### 2. Motion Detection from Accelerometer Data

Motion detection is based on acceleration magnitude and changes in fused angle. The system can detect whether the user's arm is still, moving, shaking, raising, or lowering.

A simplified motion classification algorithm is:

```text
accel_magnitude = sqrt(ax^2 + ay^2 + az^2)
delta_accel = abs(accel_magnitude - previous_accel_magnitude)
delta_angle = fused_angle - previous_fused_angle

If delta_accel < still_threshold:
    motion_state = STILL

Else if delta_accel > shake_threshold:
    motion_state = SHAKE

Else if delta_angle > angle_change_threshold:
    motion_state = ARM_RAISING

Else if delta_angle < -angle_change_threshold:
    motion_state = ARM_LOWERING

Else:
    motion_state = MOVING
```

This approach is intentionally lightweight so that it can run directly on the wearable XIAO node without requiring external processing.

### 3. Mapping Angle and Motion to Music Control

The base station uses the received angle and motion state to control sound generation. For example:

| Sensor Output | Music Function |
|---|---|
| Low arm angle | Lower pitch |
| High arm angle | Higher pitch |
| Pinch gesture + valid angle | Play note |
| Swipe gesture | Change instrument mode |
| Shake motion | Optional effect or mode change |
| Still state | Hold or stop note depending on gesture state |

This creates a direct relationship between user movement and musical output.

## Machine Learning Algorithm

The project uses a computer vision and machine learning pipeline to recognise hand gestures from the ESP32-CAM video stream. Due to the limited processing capability of the ESP32-CAM module, machine learning is performed on an external computer rather than directly on the embedded device.

The ESP32-CAM continuously streams video frames over WiFi to a computer running a gesture recognition application. The application uses MediaPipe Hands and OpenCV to detect hand landmarks and classify gestures in real time.

### Hand Landmark Detection

MediaPipe Hands is used to detect and track key points on the user's hand. The model identifies multiple hand landmarks including:

- Fingertips
- Finger joints
- Palm reference points
- Wrist position

These landmarks provide a simplified representation of the hand that can be processed efficiently without requiring full image classification.

The gesture recognition pipeline follows these stages:
```text
Video Frame
    ->
Hand Detection
    ->
Hand Landmark Extraction
    ->
Gesture Classification
    ->
BLE Gesture Transmission
```

### Gesture Classification

The system classifies gestures using geometric relationships between detected hand landmarks.

Examples include:

#### Pinch Detection
A pinch gesture is detected when the distance between the thumb tip and index fingertip falls below a defined threshold:

```text
distance = sqrt((x_thumb - x_index)^2 + (y_thumb - y_index)^2)

If distance < pinch_threshold:
    gesture = PINCH
```

The Pinch gesture will be used to trigger a musical note.

#### Swipe Detection
Swipe gestures are detected by tracking the movement direction of the hand over consecutive video frames. A large horizontal displacement over a short period will indicated either a:
- Swipe Left
- Swipe Right

Swipe Gestures are used to change instrument modes.

#### Additional Gestures

Depending on project progress, additional hand gestures may be added for further music controls such as an open/closed hand.

## Zephyr RTOS Advanced Libraries and Kernel Features

The project makes use of several advanced Zephyr RTOS libraries and kernel features:

### Bluetooth Low Energy (BLE) 
Zephyr’s integrated BLE stack is used to enable wireless communication between the wearable sensor nodes and the central base station. The mobile nodes transmit accelerometer and gyroscope data to the base node in real time using BLE GATT services.

### Sensor Subsystem API
The Zephyr Sensor API is used to interface with onboard accelerometer and gyroscope sensors on the XIAO BLE nRF52840 boards. The API provides a standardised framework for sensor configuration, sampling, and data acquisition.

### I2S Audio Driver
The Inter-IC Sound (I2S) driver is used on the base station to interface with the MAX98357 speaker. This enables digital audio generated musical notes.

### Kernel Threads
Zephyr kernel threads are used to separate system functionality into concurrent tasks, including:
- BLE communication
- Sensor sampling
- Gesture processing
- Audio generation

This allows these subsystems to run at the same time without blocking one another. 

### Message Queues and Synchronisation
Zephyr message queues (`k_msgq`) and synchronization primitives such as semaphores are used to safely transfer sensor and gesture data between threads while preventing race conditions.

## Project Deliverables and Key Performance Indicators

This project has determined the following deliverables and associated key performance indicators:

### Real-time Audio Generation
**KPI: Audio Latency**
To achieve efficient audio generation, the audio response latency between gesture action and sound output must be minimal. A low latency is significant for maintaining usability in an interactive music system, as delays would reduce the practicality of the project. 

**Success Criteria**
- Audio latency below 200ms between gesture detection and speaker output.
- Consistent audio response between gesture action. (i.e. doesn't skip gestures too close in time)

### Reliable Wireless Communication
**KPI: BLE Packets Sent**
Bluetooth communication between the mobile nodes, base and ESP32/Computer must reliably transmit data. As the project makes use of multiple subsystems operating at the same time, strong communication is necessary in ensuring data is processed correctly.

 **Success Criteria**
- No major communication dropouts in a 5-minute period. (If dropouts occur, system must reconnect) 
- Packet reception rate greater than 90%

### Functional Multi-Mode Music System
**KPI: Sound Mode Switching**
The system should support multiple sound modes controlled via a gesture. Multiple modes increase the functionality and expressive capabilities of the music interface. 

**Success Criteria**
- Minimum of two selectable instrument modes implemented (i.e. Piano, Synth). 
- Mode switching occurs successfully when given the dedicated gesture. 

### Hand Height Controlled Pitch
**KPI: Hand Height -> Pitch Mapping**
The gesture nodes should accurately estimate the hand height in reference to the camera frame using computer vision. Accurate measurement is important for reliable pitch and volume control, with large errors resulting in incorrect sound output.

**Success Criteria**
- Hand height remains stable with minimal jitter during steady hand positions.
- The mapped pitch increases/decreases consistently as hand height increases/decreases, with no cases where raising the hand results in a lower pitch and vice versa. 

### Accurate Gesture Recognition
**KPI: Gesture Classification Accuracy**
The computer vision system should correctly identify the predefined hand gesture used in music control. Accurate gesture recognition is one of the core component's of the project, with poor performance leading to incorrect, unstable or no note triggering. 

**Success Criteria**
- Recognition Accuracy of at least 90% across music gestures: Pinch, Swipe, etc

## Gantt Chart
The project timeline has been expressed as a Gantt chart below.

```mermaid
gantt
    title Blue-Kale Project Timeline
    dateFormat YYYY-MM-DD
    axisFormat %d-%m

    section Planning and Research
    Finalise Project Requirements :done, a1, 2026-05-09, 4d
    Complete Project Wiki to Milestone Level :done, a2, 2026-05-09, 4d
    Project Milestone Due :milestone, a3, 2026-05-13, 0d
    Research BLE Communication Architecture :active, a4, 2026-05-11, 5d
    Research Gesture Recognition Methods :crit, a5, 2026-05-11, 5d
    Research IMU Sensor Fusion Techniques :a6, 2026-05-11, 5d

    section Hardware and Config Setup
    Configure ESP32-CAM and PC :b2, 2026-05-13, 5d
    Configure XIAO BLE Sensor Nodes :b3, 2026-05-13, 5d
    Configure I2S Audio Output on Base Node :active, b4, 2026-05-10, 5d

    section Matthew Curran
    Implement BLE Communication Between XIAO boards :c1, 2026-05-13, 5d
    Implement BLE Communication between Base node and PC :c2, 2026-05-13, 7d
    Implement Instrument Mode Switching Logic :c3, 2026-05-15, 3d
    Implement Audio Note Generation :c4, 2026-05-10, 5d
    Integrate BLE Communication with Audio Note Generation :c5, after c4, 4d
    Audio Latency and Stability Testing :c6, after c5, 4d

    section Jack Boyd
    Develop Gesture Detection Pipeline :d1, 2026-05-13, 7d
    Implement Gesture classification logic :d2, 2026-05-15, 4d
    Gesture Recognition Accuracy Testing :d3, after d2, 3d
    Implement sending gesture data to base node: 2026-05-16, 5d
    
    section Tianyu Wang
    Implement Accelerometer and Gyroscope Sampling :e1, 2026-05-13, 5d
    Implement Sensor Fusion and Arm Angle Detection :e2, 2026-05-14, 7d
    Implement Sending Motion Data to Base Station :e3, 2026-05-16, 5d
    Sensor Fusion and Pitch Stability Testing :e4, 2026-05-18, 5d

    section Full System Integration and Testing
    Integrate Gesture Recognition with Base Station :f1, 2026-05-20, 3d
    Integrate Wearable Sensor Nodes with Audio System :f2, 2026-05-20, 2d
    All Systems Simultaneous Testing - Base Node Receiving Both Gesture and Motion Data. :f3, after f2, 3d
    Internal Full System Demo :milestone, f4, after f3, 0d
    BLE Reliability and Latency Testing :f5, after f2, 4d

    section Finalisation
    Poster Creation :g2, 2026-05-20, 7d
    Debugging and Performance Optimisation :g1, 2026-05-23, 4d
    Final Documentation and Wiki Updates :g2, 2026-05-25, 2d
    Final Project Demonstration :milestone, g4, 2026-05-27, 0d
```

# Equipment

The project makes use of the following equipment:

### XIAO BLE nRF52840 Boards (3×)
- **1× Base Node**
  - Receives data from the mobile nodes
  - Actuates the speaker output

- **2× Mobile Nodes**
  - Operate as accelerometer and gyroscope sensor nodes
  - Send arm angle and motion data to the base node

### ESP32-CAM Development Board
- Used for computer vision-based gesture recognition
- Captures video input and offloads processing to an external computer
- Machine learning is used to recognise gestures before transmitting the detected gesture to the base node

### Digital Speaker  
**MAX98357 Speaker Audio Platform Evaluation Expansion Board**
- Outputs sound at varying frequencies based on received gestures

# Project Progress

## 10/05 - MC
Software/Hardware
- Initial Base Folder Structure and base node KCONFIG. 
- Added audio file and header file for modularisation
- Initial Configuration and setup of I2S with board device tree overlay.

Wiki
- Added Equipment section of wiki
- Added Advanced RTOS/Kernel section of wiki

## 11/05 - MC
Wiki
- Added DIKW section of wiki
- Added Project Description
- Added Own responsibility and involvement to Team Members section of wiki.

## 12/05 - MC
Wiki
- Added 5 KPI's to wiki. 
- Added Block Diagram using mermaid. 
- Added Software flowchart for the base node. 
- Added Project Timeline as a Gantt Chart

## 12/05 - TW
Wiki
- Added Own responsibility and involvement to Team Members section of wiki.
- Added Software flowchart for mobile/sensor node. 
- Added Sensor Integration (Accel/Gyro) section.
- Added Wireless Network Communication section, and Message Protocol Diagram.
- Added Data Fusion Algorithm to Algorithms used. 

## 13/05 - MC
Wiki
- Added Software flowchart for camera node.
- Updated Software flowchart for sensor node to use mermaid. 
- Added Camera to Sensor Integration
- Added Camera to Wireless Network Communication
- Added Machine Learning Algorithm Section
- Added Camera Role Responsibilities.

## 13/05 - JB
Software/Hardware
- Implemented Wifi Camera Connection using HTTP Stream.
- Added Camera Resolution Configurations.
- Established OpenCV video stream capture. 

Wiki
- Added Own responsibility and involvement to Team Members section of wiki.

## 14/05 - JB
Software/Hardware
- Integrated MediaPipe Hand Landmarker for real-time hand detection. 
- Implemented 21-point hand landmark processing.

## 20/05 - MC
Software/Hardware
- Implemented PWM-based audio system (replacing I2S)
- Added Initial Audio Playback and Note generation.
- Added Stop Note and Non-blocking audio playback. 
- Updated Board Overlay for PWM speaker. 

## 20/05 - TW
Software/Hardware
- Implemented IMU Sensor Integration
- Added Gyroscope and Motion detection
- Implemented BLE Communication for Sensor Node
- Added Debug Shell

## 20/05 - JB
Software/Hardware
- Implemented Gesture Classification using hand landmark distances.
- Added Pinch Detection.
- Added Fist Detection.

## 22/05 - MC
Software/Hardware
- Implemented Sensor Data Receiving System 
- Initial Implementation of PC Receiver System
- Added Message Structs for device communication.

## 25/05 - JB
Software/Hardware
- Implemented Serial Communication to Base node.

## 25/05 - TW
Software/Hardware
- Converted Angle Handling to radians.
- Added Sensor Fusion improvements.

## 25/05 - MC
Software/Hardware
- Implemented PC Receiver System (UART)
- Debugging (K_FOREVER -> K_NO_WAIT)
- Added Angle to Frequency Conversion
- Added Angle to Volume Conversion

## 26/05 - JB
Software/Hardware
- Updated Serial Communication (Fixed Errors) 
- Updated Serial Message to include Sound Mode. 

Wiki
- Updated Project README with Documentation and Usage.

## 26/05 - MC
- Implemented USB Mass Storage Support
- Updated Gesture and Sensor Message Struct definitions.
- Added Watchdog Config/Driver for Reliability and Robustness. 

