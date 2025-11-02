# 🌐 SEM: Smart Environment Monitoring System

<div align="center">
  <img src="https://img.shields.io/badge/IoT%20and%20Sensors-00A98F?style=for-the-badge&logo=adafruit&logoColor=white" alt="IoT Badge" />
  <img src="https://img.shields.io/badge/Embedded%20Hardware-0C785C?style=for-the-badge&logo=arduino&logoColor=white" alt="Embedded Hardware Badge" />
</div>

## ✨ Project Overview

The **Smart Environment Monitoring (SEM) System** is a comprehensive solution designed to accurately measure and log various environmental parameters in real-time. This project demonstrates effective integration of multiple sensors with a microcontroller and analog signal conditioning to provide detailed environmental insights.

---

## 🚀 System Architecture & Capabilities

* **Objective:** To design and implement a reliable system for continuous monitoring of air quality, temperature, humidity, and light levels.
* **Integrated Sensors:** The system incorporates multiple sensors, including:
    * **Air Quality Sensor**
    * **Humidity Sensor**
    * **PIR Sensor** (Motion Detection)
    * **Light Sensor**
    * **Temperature Sensor**
* **Analog Conditioning:** Utilizes a **Quad Op-Amp (LM324)** to process and condition analog signals from the sensors, ensuring accurate and stable data input to the microcontroller.
* **Processing Core:** Managed by the **ESP32** microcontroller, chosen for its powerful processing capability and built-in Wi-Fi for potential future cloud connectivity (not implemented in this static version).

---

## 🛠️ Technology Stack

| Category | Component / Tool | Function |
| :--- | :--- | :--- |
| **Microcontroller** | **ESP32** | Main processing unit and sensor interface. |
| **Analog** | **LM324 Quad Op-Amp** | Signal amplification and filtering. |
| **Input/Data** | Multiple Environmental Sensors | Data acquisition (Temperature, Light, Air Quality). |
| **Documentation** | PowerPoint (PPT) & Poster Design | Project presentation and visual summary. |

---

## 📄 Documentation & Presentation

Access the formal documentation and visual summary of the SEM project:

<div align="center">
  <!-- Link assumes the combined PPT/Poster file is uploaded as 'S.E.M' -->
  <a href="./S.E.M" target="_blank">
    <img src="https://img.shields.io/badge/View%20Documentation-004D40?style=for-the-badge&logo=figma&logoColor=white" alt="Documentation Button: S.E.M File" />
  </a>
</div>



## 🤝 Contact

For technical questions or collaboration opportunities:

* **Email:** `rgsrohith.be@gmail.com`

---
## 🏃 Getting Started

Clone the repository to explore the project structure:

```bash
git clone [https://github.com/Your_GitHub_Username/sem-monitoring-system.git](https://github.com/Your_GitHub_Username/sem-monitoring-system.git)
