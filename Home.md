Welcome to the BGP-Hijack-Route-Change-Monitor wiki!
# BGP Hijack & Route-Change Monitor Wiki

Welcome to the official documentation wiki for **BGP Hijack & Route-Change Monitor**.

This project is a Python-based BGP security monitoring platform designed to identify suspicious Border Gateway Protocol (BGP) routing activities, including prefix hijacking, sub-prefix hijacking, unexpected upstream changes, and route instability.

The system monitors real-time routing updates through RIPE RIS Live, analyzes Autonomous System (AS) paths, performs RPKI route-origin validation, and generates security alerts through a web-based monitoring dashboard.

## 📌 Project Overview

The primary objective is to improve visibility into suspicious BGP routing activities and help identify potential Internet routing security incidents.

The platform supports:
- Real-time BGP route monitoring.
- Prefix and sub-prefix hijack detection.
- Unexpected upstream AS detection.
- Origin AS change detection.
- Route flapping monitoring.
- RPKI-based route-origin validation.
- AS path analysis and normalization.
- Security alert generation and logging.
- Synthetic attack simulation and benchmarking.

## 📚 Wiki Documentation

Use the following pages to understand the project:

### 1. Getting Started
Installation instructions, environment setup, dependencies, and initial configuration.

### 2. Understanding BGP Attacks
Explanations of:
- BGP Prefix Hijacking
- Sub-Prefix Hijacking
- Unexpected Upstream AS
- Origin AS Changes
- Route Flapping
- RPKI Validation

Includes attack descriptions, examples, and potential real-world impacts.

### 3. System Architecture
Technical architecture, monitoring pipeline, detection engine, and data flow.

### 4. Detection Mechanisms
Detailed explanations of detection logic, AS path processing, RPKI validation, and anomaly identification.

### 5. Installation and Configuration
Python environment setup, `requirements.txt`, and `config.toml` configuration.

### 6. Usage Guide
Offline demonstration, live BGP monitoring, dashboard access, and performance benchmarking.

### 7. Testing and Evaluation
Unit testing, synthetic attack scenarios, performance measurements, and detection validation.

### 8. Limitations and Future Improvements
Current project limitations, potential improvements, and future development plans.

## 🛠️ Technology Stack

- Python
- RIPE RIS Live
- WebSockets
- RPKI
- HTML, CSS, JavaScript
- Server-Sent Events (SSE)
- TOML
- GitHub Actions

## 🚧 Project Status

**Current development focus:**

- BGP route monitoring.
- Routing anomaly detection.
- RPKI validation.
- Real-time security alerting.
- Dashboard visualization.
- Automated testing.

## 🎯 Project Goal

To develop a lightweight and extensible BGP security monitoring platform that identifies suspicious routing behavior, improves routing visibility, and supports the investigation of potential BGP hijacking incidents.

---

**Project:** BGP Hijack & Route-Change Monitor  
**Category:** Network Security / BGP Routing Security  
**Language:** Python

*This wiki serves as the central documentation space for the project.*