# Blue-Kale: Gesture-Based Accessible Music System

## Project Overview

## Team Members and Roles

## Equipment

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