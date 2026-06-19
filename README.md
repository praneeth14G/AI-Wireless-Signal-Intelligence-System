# AI-Wireless-Signal-Intelligence-System

## For Real-Time Threat Detection

Developed an intelligent wireless security monitoring platform that leverages Deep Learning and Machine Learning techniques to perform real-time signal classification, network traffic analysis, Bluetooth device discovery, and anomaly detection. The system eliminates the dependency on expensive Software Defined Radio (SDR) hardware by utilizing a software-centric architecture, making advanced wireless threat detection more accessible, scalable, and cost-effective.

## Overview

As wireless communication technologies continue to expand across enterprise networks, IoT ecosystems, and smart environments, detecting malicious activity and abnormal communication patterns has become increasingly challenging. This project addresses these challenges by integrating signal intelligence, network monitoring, and anomaly detection into a unified framework capable of identifying suspicious activities in real time.

The platform combines a Convolutional Neural Network (CNN) trained on the RadioML 2018.01A dataset for modulation classification with an Isolation Forest model for anomaly detection, providing comprehensive visibility into wireless communication environments.

## Key Features

### Signal Intelligence & Classification
- Built a deep learning-based CNN model for automatic modulation recognition.
- Trained on the RadioML 2018.01A dataset containing 24 wireless modulation schemes.
- Extracts meaningful features directly from raw IQ signal data without manual feature engineering.
- Achieves robust performance across varying signal-to-noise ratio (SNR) conditions.

### Real-Time Network Monitoring
- Captures and analyzes live network traffic using raw socket programming.
- Monitors TCP, UDP, and ICMP communication protocols.
- Tracks communication sessions, packet frequency, transmission patterns, and protocol distributions.
- Provides detailed visibility into device interactions and network behavior.

### Bluetooth Device Discovery
- Implements Bluetooth Low Energy (BLE) scanning using Bleak.
- Detects nearby wireless devices in real time.
- Monitors RSSI values for proximity estimation.
- Identifies unknown or potentially unauthorized devices within the monitored environment.

### Intelligent Threat Detection
- Utilizes Isolation Forest for unsupervised anomaly detection.
- Detects unusual traffic patterns and communication behaviors without relying on predefined attack signatures.
- Generates severity-based alerts (Low, Medium, High, Critical).
- Supports early detection of suspicious network activities and potential security threats.

### Interactive Visualization Dashboard
- Developed a responsive Streamlit dashboard for real-time monitoring.
- Displays signal classifications, protocol distributions, packet statistics, device activity, and anomaly alerts.
- Enables security analysts and network administrators to interpret complex data through intuitive visualizations.

## System Architecture

The system consists of five core modules:

1. Signal Classification Module (CNN)
2. Network Packet Monitoring Module
3. Bluetooth Device Detection Module
4. Anomaly Detection Engine (Isolation Forest)
5. Streamlit-Based Visualization Dashboard

Together, these modules provide a multi-layered approach to wireless intelligence by combining signal-level analysis with network-level behavioral monitoring.

## Technology Stack

### Programming Languages
- Python

### Machine Learning & AI
- TensorFlow
- Keras
- Scikit-Learn
- CNN (Convolutional Neural Networks)
- Isolation Forest

### Networking & Security
- Scapy
- Raw Socket Programming
- Bluetooth Low Energy (BLE)

### Data Processing & Visualization
- NumPy
- Pandas
- Matplotlib
- Streamlit

### Additional Tools
- h5py
- Bleak
- tqdm
- Colorama

## Technical Highlights

- Designed an end-to-end wireless threat intelligence framework.
- Reduced reliance on costly SDR hardware through a software-defined approach.
- Integrated signal classification, packet monitoring, Bluetooth scanning, and anomaly detection into a single platform.
- Enabled real-time processing and visualization of wireless communication activity.
- Developed a scalable architecture capable of deployment on standard computing systems.
- Implemented unsupervised threat detection to identify previously unseen attack patterns.

## Results

- Achieved high signal classification accuracy on the RadioML dataset.
- Successfully detected and analyzed live network communication sessions.
- Identified anomalous ICMP communication patterns through Isolation Forest.
- Delivered real-time insights with minimal computational overhead.
- Demonstrated the feasibility of hardware-independent wireless security monitoring.

## Potential Applications

- Wireless Intrusion Detection Systems (WIDS)
- Enterprise Network Security Monitoring
- IoT Security & Device Monitoring
- Smart City Infrastructure Protection
- Security Operations Centers (SOC)
- Cyber Threat Intelligence Platforms
- Academic and Research Environments

## Future Enhancements

- 5G NR Signal Classification Support
- Deep Packet Inspection (DPI) Integration
- Federated Learning for Privacy-Preserving Training
- Cloud-Based Deployment (AWS/Azure)
- SIEM Integration (Splunk, ELK Stack)
- GPS-Based Device Localization
- Mobile Application Support

---

**Skills Demonstrated:** Deep Learning, Machine Learning, Cybersecurity, Wireless Communication, Network Analysis, Signal Processing, Anomaly Detection, Computer Vision Concepts, Python Development, Data Visualization, Real-Time Systems, Streamlit, TensorFlow, Scikit-Learn, Network Programming.
