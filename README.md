**Capstone Project-I | Department of Mechanical Engineering, IIT Ropar**  
**Supervisor:** Prof. Harpreet Singh

# Smart Walking Aid Stick

## Project Overview
A portable, hardware-focused prototype developed to improve obstacle awareness and navigation for visually impaired and elderly users. The project emphasizes physical design, compact hardware assembly, and mechanical integration of sensing and feedback elements to produce a field-testable walking aid.

## Key Features
- Real-time obstacle detection using proximity sensors  
- GPS-based navigation assistance for outdoor routing and location awareness  
- Voice-based destination input for hands-free operation  
- Vibration-based directional feedback to guide the user  
- Buzzer-based obstacle alerts for immediate warning

## Major Components
- Raspberry Pi 3  
- Arduino Uno  
- NEO-6M GPS module  
- Ultrasonic sensor(s)  
- IR sensor(s)  
- Vibration motor(s)  
- Buzzer  
- Microphone  
- Battery power supply

## Engineering & Technologies
- Mechanical product and prototype development with focus on compact, portable assembly and component integration.  
- Embedded electronics and control for sensing and haptic feedback.  
- Raspberry Pi 3 used for higher-level functions (GPS handling, voice input, route calculation, navigation) — programmed in Python.  
- Arduino Uno used for low-level sensor monitoring, obstacle detection, buzzer alerts, and vibration motor control — developed in Embedded C.  
- Raspberry Pi ↔ Arduino communication implemented over serial interface.

## Working Principle
Sensors mounted on the stick (ultrasonic and IR) continuously monitor the immediate environment for obstacles. The Arduino reads these sensors and provides timely local responses (buzzer alerts and vibration motor activation) for nearby hazards. The Raspberry Pi handles location services and user interaction: it receives GPS data, accepts voice destination input, computes navigation directions, and sends guidance commands to the embedded controller. Haptic (vibration) feedback conveys directional cues while the buzzer signals immediate obstacles. All electronics are integrated into a compact, portable mechanical housing designed for field use.

## Testing
Prototype testing was performed under real-time navigation conditions at IIT Ropar. Tests demonstrated obstacle detection, GPS-based navigation assistance, voice-based destination input, and vibration-assisted directional guidance. The evaluation focused on mechanical integration, robustness of sensor placement, and the reliability of hardware assembly in realistic use scenarios.
