Smart Attendance Monitoring System (SAMS): An end-to-end, IoT-enabled, serverless automated attendance management platform designed to eliminate manual paper logging in academic environments. Built using an ESP32 microcontroller dev module, an RC522 RFID system and integrated seamlessly with a live Web-Dashboard powered by Firebase Realtime Database. Traditional attendance marking is a time-consuming process prone to manual errors and "proxy" entries and to combat this, SAMS introduces an automated solution using Radio Frequency Identification (RFID) and the ESP32 microcontroller. By scanning a unique passive tag, a student's identity and timestamp are instantly transmitted via Wi-Fi to a centralized database. This background system ensures data integrity and provides a transparent summary of attendance records for both students and administrators.
This project was developed as a final year academic submission under the State Council for Technical Education (SCTE), Assam.

Authors & Team Members:
Aman Saha (AEI/23/CO/003)
Dhiman Goswami (AEI/23/CO/010)
Nilutpal Dey Sarkar (AEI/23/CO/024)
Deepjyoti Rajbongshi (AEI/23/CO(ME)/043)

Guided By: Dr. Maushumi Lahon, Lecturer  
Institution: Assam Engineering Institute, Chandmari, Guwahati-03 
Branch: Computer Engineering
Session: 2023 - 2026

System Architecture Layout: This repository uses a Monorepo structure containing both the embedded firmware applications and the full-stack web dashboard components in a single version-controlled tree.
```
Main
├── documentation/               # ── SAMS Documentation
│   ├── SAMS-Project.pdf
│   └── sams-firebase-structure.json
├── hardware-firmware/           # ── ESP32 Configs  
│   ├── SAMS_ESP32_Firmware.ino 
│   └── circuit.PNG
├── CNAME                        # ── Namecheap Website
├── README.md                    # ── SAMS Abstract
├── index.html                   # ── SAMS Dashboard
```
