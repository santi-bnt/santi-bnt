<div align="center">

# Santiago Benavent

### Robotics and Digital Systems Engineering Student

**Software Engineering • Embedded Systems • Robotics • FPGA / Digital Design**

[![Portfolio](https://img.shields.io/badge/Portfolio-santi--bnt.vercel.app-007AFF?style=flat-square&logo=vercel&logoColor=white)](https://santi-bnt.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-santi--bnt-181717?style=flat-square&logo=github)](https://github.com/santi-bnt)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Santiago%20Benavent-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/santiago-benavent)

</div>

---

## About Me

I am a Robotics and Digital Systems Engineering student at Tecnológico de Monterrey, graduating in June 2028.

I build systems that connect software with the physical world, working across embedded systems, robotics, backend development, digital design, real-time control, and intelligent applications.

My projects range from full-stack software platforms and distributed embedded systems to robotic mechanisms, FPGA development, computer vision, conversational AI, and custom electronics.

I am particularly interested in software engineering, embedded systems, robotics, AI, FPGA development, and hardware-software integration.

---

## Technical Skills

### Programming

`Python` `C++` `C` `TypeScript` `Verilog`

### Software and Backend

`Next.js` `React` `FastAPI` `Flask` `Node.js` `REST APIs` `PostgreSQL` `MySQL` `Redis` `Firebase` `Supabase`

### Embedded Systems

`Raspberry Pi` `ESP32` `ESP32-S3` `STM32F401` `Arduino` `FRDM-KL25Z` `FreeRTOS`

### Hardware and Digital Design

`FPGA` `Intel MAX 10` `KiCad` `Digital Logic` `Electronics` `PWM`

### Communication and Control

`UART` `I2C` `BLE` `MQTT` `WebSockets` `PID Control`

### AI and Computer Vision

`OpenCV` `MediaPipe` `Gemini Live`

### Development and Systems

`Linux` `Git` `GitHub Actions` `Vercel`

---

## Featured Projects

### [Internship Radar — Internship and Research Discovery Platform](https://github.com/santi-bnt/internship-radar)

Full-stack platform for discovering, evaluating, and tracking internship and research opportunities.

The system combines opportunity discovery, profile-based matching, eligibility evaluation, application tracking, and workflows for managing tailored resume versions.

**Technical highlights:**

- Opportunity discovery and normalization across multiple sources.
- Profile-based matching and eligibility evaluation.
- Persistent application tracking and resume version management.
- Structured resume tailoring and LaTeX document generation.

**Technologies:** `Python` `FastAPI` `PostgreSQL` `Next.js` `TypeScript` `REST APIs`

[Source Code](https://github.com/santi-bnt/internship-radar) · [Project Details](https://santi-bnt.vercel.app/projects/internship-radar)

---

### [C.U.T.Y. — Desktop Companion Robot](https://github.com/santi-bnt/C.U.T.Y)

**C.U.T.Y. — Cute Utility That Yaps** is an expressive desktop companion robot developed as a team project around a Raspberry Pi 5 and STM32F401 architecture.

The system integrates conversational AI, real-time voice interaction, animated facial expressions, camera-based face tracking, touchscreen interaction, and custom electronics.

**Technical highlights:**

- Real-time conversational AI using Gemini Live.
- Computer vision and camera-based face tracking.
- Raspberry Pi and STM32 communication through UART.
- FreeRTOS-based motion control and guarded servo actuation.
- Custom two-layer carrier PCB designed in KiCad.
- Interactive web-based digital twin.

**Technologies:** `Python` `C` `Raspberry Pi 5` `STM32F401` `FreeRTOS` `OpenCV` `Gemini Live` `UART` `KiCad`

[Source Code](https://github.com/santi-bnt/C.U.T.Y) · [Project Details](https://santi-bnt.vercel.app/projects/cuty)

---

### [T.U.K.I. — Robotic Hand and Interactive Digital Twin](https://github.com/santi-bnt/T.U.K.I.)

Robotic hand project combining computer vision, gesture tracking, an interactive digital twin, mechanical design, and embedded motion-control firmware.

The system explores the translation of human hand movements into normalized finger-position commands, with a separate embedded control architecture for physical actuation.

**Technical highlights:**

- Real-time hand landmark tracking using MediaPipe.
- Per-finger calibration and One Euro filtering.
- Interactive 3D digital twin with gesture control and motion playback.
- ESP32 and FRDM-KL25Z communication through UART.
- PWM-based servo control with motion ramps and watchdog protection.
- Custom 3D-printed mechanical components.

**Technologies:** `TypeScript` `Next.js` `React Three Fiber` `MediaPipe` `C` `ESP32` `FRDM-KL25Z` `UART` `PWM`

[Source Code](https://github.com/santi-bnt/T.U.K.I.) · [Project Details](https://santi-bnt.vercel.app/projects/tuki)

---

### [SkiliAir — Air Quality Monitoring System](https://github.com/santi-bnt/raspberrypi-air-quality-monitor)

Raspberry Pi-based air-quality monitoring system that measures PM2.5 and PM10 sensor data and exposes live measurements through a Flask REST API.

The system combines environmental sensing, historical data storage, live visualization, local indicators, and threshold-based hardware control.

**Technical highlights:**

- Real-time particulate matter measurements.
- MySQL database for historical sensor readings.
- Flask REST API and live data visualization.
- LCD output and GPIO-based hardware control.
- Threshold-based LED, buzzer, and ventilation control.

**Technologies:** `Python` `Flask` `MySQL` `Raspberry Pi` `Linux` `I2C` `REST APIs`

[Source Code](https://github.com/santi-bnt/raspberrypi-air-quality-monitor) · [Project Details](https://santi-bnt.vercel.app/projects/skiliair)

---

### [DC Motor Position Control System with WebXR Interface](https://github.com/santi-bnt/Analysis-of-Control-Systems/tree/main/Project)

Real-time motor position-control system built around an ESP32 and FreeRTOS.

The controller uses incremental encoder feedback, a 10 ms control loop, configurable P/PI/PID control, and PWM actuation through a BTS7960 motor driver.

A web dashboard and Meta Quest WebXR interface provide remote setpoint control and real-time telemetry.

**Technical highlights:**

- 10 ms FreeRTOS control task.
- Incremental encoder feedback.
- Configurable P, PI, and PID control.
- PWM actuation through a BTS7960 motor driver.
- MQTT-based communication and telemetry.
- Interactive Meta Quest WebXR interface.

**Technologies:** `C++` `ESP32` `FreeRTOS` `PID` `PWM` `MQTT` `WebSockets` `REST APIs` `WebXR`

[Source Code](https://github.com/santi-bnt/Analysis-of-Control-Systems/tree/main/Project) · [Project Details](https://santi-bnt.vercel.app/projects/dc-motor-control)

---

### [Remote PC — Secure IoT Computer Power Control](https://github.com/santi-bnt/remote-pc-open)

Hardware-software integration project designed to remotely request a computer power-button press through an authenticated web dashboard and an ESP32-controlled servo mechanism.

The architecture separates command authorization, delivery, device execution, and reported computer status.

**Technical highlights:**

- Mobile-friendly Next.js dashboard with Google authentication.
- HMAC-authenticated device requests.
- Redis-backed command lifecycle and atomic command consumption.
- MQTT/TLS notifications and authenticated HTTPS communication.
- Command expiration, duplicate prevention, and guarded servo actuation.
- Automated firmware and software testing.

**Technologies:** `TypeScript` `Next.js` `Redis` `ESP32` `C++` `MQTT` `HTTPS` `HMAC` `GitHub Actions`

[Source Code](https://github.com/santi-bnt/remote-pc-open) · [Project Details](https://santi-bnt.vercel.app/projects/remote-pc)

---

## More Projects

### [satzivo — German Language Learning Platform](https://github.com/santi-bnt/satzivo)

Full-stack language-learning platform focused on German practice and Goethe A2 exam preparation.

The application integrates interactive exercises, timed exams, flashcards, progress tracking, and configurable AI-assisted writing and speaking feedback.

**Technical highlights:**

- Interactive practice and timed exam modes.
- Spaced-repetition flashcard system.
- User-scoped progress and session persistence.
- Supabase authentication and row-level security.
- Writing and speaking feedback workflows.

**Technologies:** `React` `TypeScript` `Node.js` `Express` `Supabase` `PostgreSQL` `REST APIs`

[Source Code](https://github.com/santi-bnt/satzivo) · [Project Details](https://santi-bnt.vercel.app/projects/satzivo)

---

### [FPGA Digital Design and Simulation](https://github.com/santi-bnt/Verilog)

Digital-design work using Verilog and Intel MAX 10 FPGA hardware, including RTL development, finite-state machines, UART communication, testbench simulation, and an accelerometer-related academic project.

**Technical highlights:**

- Verilog RTL development.
- UART transmitter and receiver state machines.
- Testbench-based functional verification.
- Digital logic and sequential circuit design.
- Intel MAX 10 FPGA development using Quartus.

**Technologies:** `Verilog` `FPGA` `Intel MAX 10` `Quartus` `Digital Logic` `UART`

[Source Code](https://github.com/santi-bnt/Verilog) · [Project Details](https://santi-bnt.vercel.app/projects/fpga-digital-design)

---

### [Tic-Cat-Toe — Cartesian Robot for Meta Quest](https://github.com/santi-bnt/Analysis-of-Control-Systems/tree/main/game)

Team-developed physical Cartesian robot integrated with a Meta Quest tic-tac-toe experience.

The system uses two ESP32 controllers, BLE communication, checksummed UART messages, encoder-based PID motion control, automatic homing, and sensor-based game-cell detection.

**Technical highlights:**

- Dual-controller embedded architecture.
- BLE communication with Meta Quest.
- UART coordination between X-axis and Y-axis controllers.
- Encoder-based PID position control.
- Automatic homing and LDR-based cell detection.

**Technologies:** `C++` `Arduino` `ESP32` `ESP32-S3` `BLE` `UART` `PID`

[Source Code](https://github.com/santi-bnt/Analysis-of-Control-Systems/tree/main/game) · [Project Details](https://santi-bnt.vercel.app/projects/tic-cat-toe)

---

### [MATT — Web-Controlled Writing Robot](https://github.com/santi-bnt/-MATT-)

Web-controlled writing robot integrating an ESP32 and FRDM-KL25Z controller through UART, with a Firebase-backed interface for remote robot control.

The architecture connects browser-based writing commands to embedded communication and motion-control hardware.

**Technical highlights:**

- Browser-based writing interface.
- Firebase-backed command queue.
- ESP32 wireless communication bridge.
- UART communication with the FRDM-KL25Z.
- Command status, cancellation, and timeout handling.

**Technologies:** `C` `C++` `ESP32` `FRDM-KL25Z` `Firebase` `UART`

[Source Code](https://github.com/santi-bnt/-MATT-) · [Project Details](https://santi-bnt.vercel.app/projects/matt)

---

## Education

**Tecnológico de Monterrey**

B.S. in Robotics and Digital Systems Engineering

Expected Graduation: **June 2028**

---

## Certifications

- **Python for Everybody** — University of Michigan
- **Exploring Networking with Cisco Packet Tracer** — Cisco Networking Academy
- **Getting Started with Cisco Packet Tracer** — Cisco Networking Academy

---

## Current Focus

- Building full-stack tools and intelligent software systems.
- Developing embedded and robotic systems that interact with real hardware.
- Strengthening algorithms, data structures, and software architecture.
- Expanding my experience in real-time control, FPGA design, computer vision, and embedded development.
- Improving software testing, system reliability, and hardware-software integration.
- Pursuing 2027 internship and research opportunities in software engineering, robotics, embedded systems, AI, FPGA, and hardware validation.

---

<div align="center">

### Explore My Work

[**Portfolio**](https://santi-bnt.vercel.app/) •
[**GitHub**](https://github.com/santi-bnt) •
[**LinkedIn**](https://www.linkedin.com/in/santiago-benavent)

**Open to 2027 Internship and Research Opportunities**

</div>
