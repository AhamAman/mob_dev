# Phase 7: Sensors & Motion

> One of the biggest advantages of mobile development is access to device hardware. Sensors allow applications to become context-aware, interactive, and responsive to real-world movement and environmental conditions. This phase introduces the most important Expo Sensors and teaches how production mobile apps leverage hardware capabilities.

---

# 7.1 Understanding Mobile Sensors

Before working with individual sensors, understand how devices collect and expose physical-world data.

## Sensor Fundamentals

### Core Concepts

* [ ] What are Mobile Sensors
* [ ] Why Sensors Exist
* [ ] Hardware vs Software Sensors
* [ ] Sensor Data Streams
* [ ] Sensor Sampling Rates

### Mobile Use Cases

* [ ] Fitness Applications
* [ ] Navigation Applications
* [ ] AR Applications
* [ ] Gaming Applications
* [ ] Accessibility Applications

### Sensor Challenges

* [ ] Battery Consumption
* [ ] Data Accuracy
* [ ] Noise & Calibration
* [ ] Permission Requirements

---

# 7.2 Expo Sensors Overview

Expo provides access to common device sensors through a unified API.

## Expo Sensors Fundamentals

### Understanding Expo Sensors

* [ ] What is Expo Sensors
* [ ] Supported Sensors
* [ ] Installation & Configuration
* [ ] Permission Handling
* [ ] Sensor Lifecycle

### Working with Sensor Data

* [ ] Starting Sensor Listeners
* [ ] Stopping Sensor Listeners
* [ ] Managing Subscriptions
* [ ] Handling Real-Time Updates

### Performance Considerations

* [ ] Sampling Frequency
* [ ] Battery Optimization
* [ ] Efficient State Updates
* [ ] Cleanup Best Practices

---

# 7.3 Accelerometer

The accelerometer measures acceleration forces along device axes.

## Understanding the Accelerometer

### Fundamentals

* [ ] What is an Accelerometer
* [ ] X, Y, Z Axes
* [ ] Gravity Effects
* [ ] Device Orientation Basics

### Reading Sensor Data

* [ ] Accessing Accelerometer Data
* [ ] Understanding Values
* [ ] Real-Time Updates

### Practical Applications

* [ ] Tilt Detection
* [ ] Motion Tracking
* [ ] Gesture-Based Controls
* [ ] Orientation Awareness

### Optimization

* [ ] Sensor Filtering
* [ ] Noise Reduction
* [ ] Sampling Rate Control

---

## Mini Project: Tilt-Based Game

### Features

* [ ] Move Object with Device Tilt
* [ ] Collision Detection
* [ ] Score Tracking
* [ ] Responsive Controls

### Advanced Features

* [ ] Difficulty Levels
* [ ] Physics Simulation
* [ ] High Score Persistence

---

# 7.4 Gyroscope

The gyroscope measures rotational movement.

## Understanding the Gyroscope

### Fundamentals

* [ ] What is a Gyroscope
* [ ] Rotation Tracking
* [ ] Angular Velocity
* [ ] Device Rotation

### Reading Sensor Data

* [ ] Rotation Values
* [ ] Real-Time Motion Tracking
* [ ] Combined Sensor Awareness

### Practical Applications

* [ ] AR Experiences
* [ ] Camera Stabilization
* [ ] Motion Effects
* [ ] Interactive Animations

---

## Mini Project: 3D Card Effect

### Features

* [ ] Device Rotation Tracking
* [ ] 3D Perspective Effects
* [ ] Interactive Card Movement

### Advanced Features

* [ ] Dynamic Shadows
* [ ] Smooth Animations
* [ ] Gesture Integration

---

# 7.5 Magnetometer

The magnetometer detects magnetic fields and helps determine orientation relative to Earth's magnetic field.

## Understanding the Magnetometer

### Fundamentals

* [ ] What is a Magnetometer
* [ ] Magnetic Field Detection
* [ ] Compass Principles

### Data Handling

* [ ] Reading Magnetic Values
* [ ] Direction Calculation
* [ ] Calibration Awareness

### Practical Applications

* [ ] Navigation Apps
* [ ] Compass Features
* [ ] Location Experiences

---

## Mini Project: Compass App

### Features

* [ ] Direction Detection
* [ ] Compass Needle Rotation
* [ ] Cardinal Directions

### Advanced Features

* [ ] Calibration Guidance
* [ ] Enhanced UI
* [ ] Navigation Integration

---

# 7.6 Light Sensor

The light sensor measures ambient environmental light.

## Understanding Ambient Light

### Fundamentals

* [ ] What is a Light Sensor
* [ ] Ambient Light Measurement
* [ ] Brightness Detection

### Practical Applications

* [ ] Auto Theme Switching
* [ ] Display Optimization
* [ ] Accessibility Enhancements

### Data Processing

* [ ] Light Level Thresholds
* [ ] Dynamic UI Adjustments
* [ ] Sensor Calibration Awareness

---

## Mini Project: Auto Theme Switcher

### Features

* [ ] Ambient Light Detection
* [ ] Automatic Dark Mode
* [ ] Automatic Light Mode

### Advanced Features

* [ ] User Preferences Override
* [ ] Smooth Theme Transitions
* [ ] Custom Brightness Rules

---

# 7.7 Pedometer

The pedometer tracks steps and physical activity.

## Understanding Activity Tracking

### Fundamentals

* [ ] What is a Pedometer
* [ ] Step Detection
* [ ] Activity Monitoring

### Data Collection

* [ ] Reading Step Counts
* [ ] Daily Tracking
* [ ] Historical Data Awareness

### Practical Applications

* [ ] Fitness Apps
* [ ] Health Monitoring
* [ ] Habit Tracking

---

## Mini Project: Step Counter

### Features

* [ ] Real-Time Step Count
* [ ] Daily Progress Tracking
* [ ] Goal Monitoring

### Advanced Features

* [ ] Weekly Statistics
* [ ] Streak Tracking
* [ ] Achievement System

---

# 7.8 DeviceMotion

DeviceMotion combines multiple sensors to provide richer motion data.

## Understanding Device Motion

### Fundamentals

* [ ] What is DeviceMotion
* [ ] Combined Sensor Data
* [ ] Motion Awareness

### Motion Detection

* [ ] Acceleration
* [ ] Rotation
* [ ] Orientation

### Practical Applications

* [ ] Shake Gestures
* [ ] Interactive Experiences
* [ ] Motion-Based Triggers

---

## Mini Project: Shake Detection

### Features

* [ ] Detect Device Shake
* [ ] Trigger App Actions
* [ ] Custom Motion Thresholds

### Advanced Features

* [ ] Multiple Gesture Detection
* [ ] Undo via Shake
* [ ] Shake-to-Refresh

---

# 7.9 Sensor Data Processing

Raw sensor data is often noisy and requires processing.

## Data Handling

### Fundamentals

* [ ] Understanding Sensor Noise
* [ ] Data Filtering
* [ ] Smoothing Techniques

### Optimization

* [ ] Efficient State Updates
* [ ] Debouncing
* [ ] Throttling

### Reliability

* [ ] Calibration Awareness
* [ ] Error Handling
* [ ] Missing Sensor Support

---

# 7.10 Permissions & Privacy

Sensors often require user permissions.

## Permission Management

### Fundamentals

* [ ] Permission Requests
* [ ] Permission States
* [ ] Graceful Degradation

### Privacy Awareness

* [ ] User Consent
* [ ] Data Transparency
* [ ] Platform Guidelines

---

# Practice Checklist

* [ ] Access accelerometer data
* [ ] Access gyroscope data
* [ ] Access magnetometer data
* [ ] Access light sensor data
* [ ] Access pedometer data
* [ ] Access DeviceMotion data
* [ ] Manage sensor subscriptions
* [ ] Handle permissions properly
* [ ] Filter noisy sensor data
* [ ] Build sensor-driven UI interactions

---

# Sensor Projects

## Beginner

* [ ] Device Orientation Viewer
* [ ] Motion Visualizer
* [ ] Compass Application

## Intermediate

* [ ] Step Counter
* [ ] Auto Theme Switcher
* [ ] Motion-Controlled UI

## Advanced

* [ ] Tilt-Based Game
* [ ] Interactive 3D Card Effect
* [ ] Fitness Tracking Dashboard

---

# Completion Checklist

Before moving to Device Features & Native Capabilities, you should be able to:

* [ ] Explain how mobile sensors work
* [ ] Access Expo sensor APIs confidently
* [ ] Process real-time sensor data
* [ ] Handle permissions correctly
* [ ] Optimize sensor performance
* [ ] Build motion-aware interfaces
* [ ] Create sensor-driven interactions
* [ ] Design context-aware mobile experiences

---

# Veteran Concepts

## Advanced Motion Systems

* [ ] Sensor Fusion
* [ ] Motion Prediction
* [ ] Gesture Recognition
* [ ] Activity Classification

## Performance Engineering

* [ ] Battery-Efficient Sensor Usage
* [ ] Dynamic Sampling Rates
* [ ] Background Sensor Processing

## Production Applications

* [ ] Fitness Platforms
* [ ] Navigation Systems
* [ ] AR/VR Experiences
* [ ] Accessibility Solutions

---

# Next Phase

➡️ Phase 8: Device Features & Native Capabilities

* Camera
* Image Picker
* Media Library
* Notifications
* Location & Maps
* Contacts
* Sharing
* Biometrics
* Permissions Management
