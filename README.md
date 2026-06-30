# IoT Based Anti-Theft Flooring System

## 📌 Overview
This project is designed to detect unauthorized entry using weight detection and motion sensing.

## 🎯 Components
- Raspberry Pi 4
- HX711 Amplifier Module
- Load Cell (5kg)
- IR Sensor
- Camera Module
- Buzzer

## ⚙️ Working
- Load cell detects weight on floor
- IR sensor detects motion
- Raspberry Pi processes data
- If threshold exceeds → buzzer + alert

## 🔌 Setup
1. Connect components as per circuit diagram
2. Install dependencies:
   pip3 install -r requirements.txt
3. Run:
   python3 main.py

## 📷 Output
System triggers alarm when intrusion detected.

## 🚀 Future Scope
- Cloud integration
- Mobile notification
- Face recognition
