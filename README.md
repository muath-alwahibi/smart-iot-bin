🗑️ IoT Smart Waste Management System

Advanced Diploma Final Project — University of Technology and Applied Sciences (UTAS)

An IoT-based smart waste bin system that monitors fill levels in real time, detects gas, and enables remote monitoring through a web/mobile dashboard — eliminating the need for fixed-schedule waste collection.

🔧 Hardware Used
ComponentPurposeESP32Main microcontroller with built-in Wi-FiUltrasonic SensorMeasures waste fill level inside the binInfrared SensorDetects bin lid open/close eventsGas SensorMonitors air quality and harmful gas levelsWi-Fi / GSM ModuleTransmits data to cloud in real time

⚙️ How It Works

Sensors continuously monitor fill level, lid activity, and gas presence inside the bin
ESP32 collects sensor data and transmits it via Wi-Fi to a cloud platform
A web/mobile dashboard displays real-time bin status across multiple locations
Alerts are triggered when bins reach capacity or gas levels become unsafe
Waste collection routes are optimised based on actual fill data — not fixed schedules


🎯 Key Features

Real-time monitoring — live fill level and gas data streamed to dashboard
Remote access — monitor bin status from anywhere via web or mobile interface
Smart alerts — automatic notifications when bins need collection
Multi-sensor integration — ultrasonic + IR + gas sensors working together
Route optimisation — data-driven collection scheduling to reduce fuel and time waste


🧩 System Architecture
[Ultrasonic Sensor] ─┐
[IR Sensor]         ──┤─► ESP32 ──► Wi-Fi/GSM ──► Cloud Platform ──► Dashboard
[Gas Sensor]        ─┘

🏆 Project Outcomes

Demonstrated a cost-effective alternative to commercial smart bin systems (e.g. Bigbelly)
Reduced dependency on manual inspection and fixed collection schedules
Scalable architecture designed for urban deployment across multiple bin locations


👥 Team

Zubaida Mohammed Al-Muqaibli
Maadh Ahmed Al-Wahaibi
Mohammed Waheed Al-Balushi

Supervisor: Ms. Ann Mary Varghese, UTAS
