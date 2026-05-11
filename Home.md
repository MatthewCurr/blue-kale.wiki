# Blue-Kale: Gesture-Based Accessible Music System

## Team Members and Roles

### Matthew Curran (46971733)

#### Responsible for Zephyr Base Station:
- Receiving Gestures and Accelerometer/Gyro data from esp32-cam and mobile zephyr boards via BLE. 
- Processing sound 'mode' and translating Accel/Gyro data into pitch.
- Actuating Digital Speaker, outputting note based on current mode and pitch, when correct gesture received. 

#### Involvement

Project involvement will focus on the development and integration of the Zephyr base station. I will contribute to the implementation of the BLE communication between the ESP32-CAM module and the 'wearable' zephyr mobile nodes, as well as the logic for interpreting gesture and motion data, i.e. "Swipe" -> Mode Change, "Pinch" -> Play Note, Accel/Gyro Angle -> Change Pitch played. My core contribution will be implementing audio output via I2S on the digital speaker, including configuration and wiring. Additionally, I will be involved in testing communication between the nodes, debugging errors and unintended behaviour, and contributing to and updating the wiki and project progress. 

### Jack Boyd (47500037)



### Tianyu Wang (47068434)



# Project Overview

## Project Description

## Project Block Diagram

## DIKW Pyramid Abstraction

## System Integration

Details of full System integration

## Wireless Network Communication

Wireless Communication Architecture with Message protocol diagram. 

### Message Protocol Diagram

## Machine Learning Algorithm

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

Need to have 5 or more KPI's described in detail. 

### Real-time Audio Generation
**KPI: Audio Latency**
To achieve efficient audio generation, the audio response latency between gesture action and sound output must be minimal. 
 

## Gantt Chart

Project Timeline. 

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



