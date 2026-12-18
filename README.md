<h1 align="center">Pratik Gupta</h1>

<p align="center">
  <b>Software Engineering @ Western University</b><br>
  Building at the intersection of AI, robotics, and cloud infrastructure
</p>

<p align="center">
  <a href="https://pratikngupta.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-222?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="https://linkedin.com/in/pratikngupta">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:pratikngupta@outlook.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

## About

Software Engineering student with a focus on **machine learning**, **autonomous systems**, and **scalable infrastructure**. I build end-to-end systems — from training vision models to deploying them on edge devices, from designing embedded control loops to orchestrating cloud-native services.

Currently exploring how far you can push computer vision on commodity hardware, and what happens when you bring ML pipelines closer to the metal.

---

## What I'm Building

<table>
<tr>
<td width="50%">

### Canada Basketball *(Capstone)*
**Software Developer & Product Owner**

Automated broadcast analysis platform using RF-DETR, SAM 2, and custom Vision-Language Models. Converts 2D video to 3D court positions with millisecond-precision clock sync.

</td>
<td width="50%">

### Motorshield — Western Cyber Society
**AI Engineer**

Predictive maintenance platform for industrial motors. End-to-end pipeline: Simulink → TimescaleDB → CNN/Transformer models (~464k params). **Industry Choice Award** at Canadian Tech Summit.

</td>
</tr>
<tr>
<td width="50%">

### Western Aero Design
**Software Lead**

Autonomous VTOL mission system with PX4 flight controller, LoRa telemetry, and embedded Linux. Competed at SAE Aero Design 2026 (Tampa, FL).

</td>
<td width="50%">

### Homelab & Smart Home
**Personal Project**

Self-hosted platform (Docker, Traefik, Cloudflare, CrowdSec, Google OAuth SSO) with four custom projects:

- **Smart-Garage** — Camera-based garage door position tracking using printed ArUco fiducial markers, with motion-driven polling and a miss ladder that never fabricates positions
- **Front Door Camera** — Lock-state detection via dual-template normalized cross-correlation (OpenCV NCC), fused with a HA contact sensor; burst recheck on open-to-closed transitions
- **Tapo Doorbell Sniffer** — MQTT bridge for TP-Link Tapo doorbell press events
- **SMS Relay** — FastAPI + SQLite SMS ingestion gateway with Cloudflare Tunnel, SMTP forwarding, and live web dashboard

</td>
</tr>
</table>

---

## Highlights

- **Industry Choice Award** — Canadian Tech Summit (Motorshield)
- **Published at CUCAI 2023** — *"Classifying Motor Imagery from Open-Source Datasets"*
- **3rd Place Presentation** · **4th Place Technical Report** — SAE Aero Design 2026
- **$150K+ annual savings** identified at Ajinomoto Foods (CO-OP)
- **Dean's Honors List** · Western University Distinction Scholarship (Top 10%)

---

## Tech Stack

**ML & AI**
`PyTorch` · `TensorFlow` · `CNNs` · `Transformers` · `LSTM/GRU` · `Predictive Maintenance` · `Feature Engineering`

**Robotics & Embedded**
`PX4` · `Raspberry Pi` · `LoRa` · `Embedded Linux` · `SPI/I2C/UART` · `ROS`

**Cloud & DevOps**
`Docker` · `Kubernetes` · `AWS` · `Traefik` · `Cloudflare` · `Git` · `CI/CD`

**Languages**
`Python` · `Java` · `JavaScript/TypeScript` · `C++` · `Bash`

**Data & Frameworks**
`TimescaleDB` · `Next.js` · `React` · `MQTT` · `PostgreSQL`

---

## Featured Projects

### 3x3 Basketball Analysis System
Automated broadcast analysis pipeline for Canada Basketball. Uses **RF-DETR** for player detection, **SAM 2** for segmentation, and **ByteTrack** for tracking. Converts 2D video to 3D court positions via homography with millisecond-precision OCR clock synchronization.

### Motorshield — Predictive Maintenance Platform
End-to-end motor fault detection system. Pipeline: `Simulink simulation → TimescaleDB → CNN/Transformer models (~464k parameters)`. Awarded **Industry Choice Award** at Canadian Tech Summit.

### Customer Purchase Recommendation System
96% accuracy recommendation engine built with **TensorFlow**, deployed on **AWS EC2**. Collaborative filtering approach with real-time inference.

### Home Server Infrastructure & Smart Home
Self-hosted platform running Docker, Traefik, Cloudflare, CrowdSec, and Google OAuth SSO. Includes four custom projects:

- **Smart-Garage** — Garage door position tracking via printed ArUco markers read by a camera. Hot-reloaded calibration, motion-driven polling (0.8s moving vs 3.0s idle), and a miss ladder that holds last-known state instead of fabricating positions. MQTT discovery into Home Assistant.
- **Front Door Camera** — Lock-state detection using dual-template normalized cross-correlation (OpenCV `TM_CCOEFF_NORMED`) over a grayscale ROI crop. Fused with a Home Assistant contact sensor: door-open outranks the camera, open-to-closed triggers a burst recheck every 20s for 60s. Lighting-invariant (NCC scores unchanged under 2x and 0.5x brightness).
- **Tapo Doorbell Sniffer** — Lightweight MQTT bridge that publishes TP-Link Tapo doorbell press events to a configurable topic with LWT availability.
- **SMS Relay** — FastAPI + SQLite SMS ingestion gateway. Receives payloads from Android forwarder devices over LAN or public Cloudflare Tunnel, forwards via SMTP email, and provides a live web dashboard.

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=pratikngupta&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="160"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pratikngupta&layout=compact&theme=tokyonight&hide_border=true" height="160"/>
</p>

---

<p align="center">
  <i>Always open to interesting conversations about AI, robotics, and building cool things.</i>
</p>