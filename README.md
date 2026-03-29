# 💧 FlowSureX – Smart Saline Flow Surveillance and Alert System

## 📌 Overview

**FlowSureX** is an IoT-based healthcare solution designed to monitor intravenous (IV) saline flow in real time and alert medical staff when abnormalities occur. The system aims to reduce human error, improve patient safety, and minimize manual supervision in hospital environments.

---

## 🚨 Problem Statement

In hospitals, saline monitoring is often performed manually, which can lead to:

* Delayed detection of empty saline bottles
* Undetected flow interruptions
* Risk of blood backflow and incorrect medication delivery

This increases workload on nurses and can lead to serious patient complications.

---

## 💡 Solution

FlowSureX automates saline monitoring using sensors and embedded systems.
It continuously tracks saline flow and triggers **instant alerts** when:

* Flow stops
* Flow becomes irregular
* Saline bottle is empty

---

## ✨ Key Features

* 🔍 Real-time saline flow detection
* ⚠️ Instant alert system (LED + Buzzer)
* 📟 LCD display for live status monitoring
* 🏥 Nurse station alert board for centralized monitoring
* 💰 Low-cost and easy-to-deploy solution
* 🔌 Works without internet (offline capability)

---

## 🛠️ Tech Stack

### Hardware

* Arduino UNO
* IR Slot Sensor
* Piezo Buzzer
* LED Indicator
* 16x2 LCD Display
* Jumper Wires

### Software

* Arduino IDE
* Embedded C
* LiquidCrystal I2C Library

---

## ⚙️ System Architecture

The system consists of three main modules:

1. **Flow Detection Unit**

   * IR sensor detects saline drops

2. **Signal Processing Unit**

   * Arduino processes sensor data

3. **Alert System**

   * LED + Buzzer + LCD display alerts
   * Nurse station board shows bed/room details

---

## 🔄 Working Principle

1. IR sensor monitors saline drops in the drip chamber
2. Arduino continuously reads sensor data
3. If abnormal flow is detected:

   * Buzzer sounds
   * LED turns ON
   * LCD displays alert message
4. Nurse responds immediately

---

## 📊 Test Scenarios

The system was tested under different conditions:

* ✅ Normal flow
* ❌ No flow
* ⚡ Fast flow
* 🐢 Slow flow
* 🚫 Empty bottle

---

## 🧪 Results

* High detection accuracy
* Fast response time
* Reliable alert system
* Reduced dependency on manual monitoring

---

## ⚠️ Challenges Faced

* Sensor calibration under different lighting conditions
* Avoiding false alerts
* Ensuring reliability in noisy hospital environments
* Designing user-friendly alerts

---

## 🚀 Future Improvements

* 📱 Mobile app integration
* ☁️ Cloud-based monitoring
* 🤖 AI-based anomaly detection
* 📡 Wireless communication system
* 📊 Data analytics dashboard


---

## 🎯 Impact

* Enhances patient safety
* Reduces nurse workload
* Enables real-time monitoring
* Suitable for low-resource hospitals

