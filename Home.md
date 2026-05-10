# Blue-Kale: Gesture-Based Accessible Music System

## Team Members and Roles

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



