# Security Onion SIEM & Threat Hunting Platform

![SIEM](https://img.shields.io/badge/SIEM-Security%20Onion-red)

## Overview

This project demonstrates the deployment and operation of a Security Onion platform for Security Information and Event Management (SIEM), Network Security Monitoring (NSM), and Threat Hunting.

The project simulates a small enterprise network where Security Onion functions as the central monitoring platform, collecting and correlating network telemetry to detect, investigate, and validate malicious activity.

## Objectives

- Deploy a Security Onion monitoring platform
- Configure network visibility across multiple hosts
- Detect malicious network activity using Suricata
- Investigate security events through centralized log analysis
- Perform threat hunting using network and endpoint telemetry
- Validate IDS alerts through packet analysis

## Repository Structure

```text
security-onion/
│
├── img/
│   └── topology.png 
│
├── Group7_FinalReport.pdf
│
├── LICENSE
│
└── README.md
```

## Network Topology

![Topology](img/topology.png)

---

## Demo

<https://drive.google.com/drive/folders/1nuw2-vEpGuQg6_JZD1JRX2KrWp0MpUmj?usp=sharing>

## Technology Stack

- Security Onion 3.1
- Suricata IDS
- Zeek
- Elasticsearch
- Kibana
- Elastic Agent
- Security Onion Hunt
- Cases
- Wireshark
- VMware Workstation
- Kali Linux
- Ubuntu Server
- Windows 11

## Implementation

### SIEM Deployment

Deployed Security Onion as the central monitoring platform for collecting, indexing, and visualizing security telemetry across multiple systems.

Configuration included:

- Sensor deployment
- Log collection
- Network monitoring
- Dashboard configuration
- Case management

### Intrusion Detection

Validated Suricata IDS by generating common attack traffic against Linux services and vulnerable web applications.

Detection coverage included:

- Network reconnaissance
- Port scanning
- Service enumeration
- SSH brute-force attacks
- SQL Injection
- Cross-Site Scripting (XSS)

### Log Analysis Operations

Centralized logs from multiple data sources using the Elastic Stack.

Analysis capabilities included:

- Event correlation
- Source and destination filtering
- Timeline analysis
- Alert enrichment
- Dashboard visualization

### Threat Hunting Operations

Performed hypothesis-driven investigations by pivoting from indicators of compromise to related security events.

Threat hunting activities included:

- IOC searches
- IP investigation
- Port analysis
- Rule analysis
- Timeline reconstruction
- Event correlation

### Packet Analysis

Validated IDS alerts through full packet inspection.

Investigation included:

- PCAP retrieval
- TCP session analysis
- HTTP request inspection
- SSH traffic analysis
- Payload verification

## Validation & Testing

| Attack | Detection | Investigation |
| --------- | ----------- | --------------- |
| Nmap Reconnaissance | ✅ | ✅ |
| Port Scanning | ✅ | ✅ |
| Service Enumeration | ✅ | ✅ |
| SSH Brute Force | ✅ | ✅ |
| SQL Injection | ✅ | ✅ |
| Cross-Site Scripting (XSS) | ✅ | ✅ |

## Key Findings

- Security Onion provides centralized visibility into network activity through integrated SIEM and NSM capabilities.
- Correlating Suricata alerts with Zeek metadata and Elastic logs significantly improves incident investigation.
- Dashboard visualizations simplify alert triage and security monitoring.
- Threat hunting workflows enable rapid reconstruction of attacker activity.
- Packet capture analysis provides forensic evidence to validate IDS alerts and investigate network-based attacks.

## Skills Developed

### Security Operations

- SIEM Administration
- Security Monitoring
- Alert Triage
- Case Management

### Threat Hunting

- IOC Investigation
- Event Correlation
- Timeline Reconstruction
- Hypothesis-Driven Hunting

### Network Security

- Intrusion Detection
- Network Traffic Analysis
- PCAP Analysis
- Attack Detection

### Log Analysis

- Elastic Stack
- Kibana Dashboards
- Zeek Analysis
- Centralized Log Management

### Offensive Security

- Nmap Reconnaissance
- SSH Brute Force Simulation
- SQL Injection Testing
- Cross-Site Scripting (XSS)

### Digital Forensics

- Packet-Level Investigation
- HTTP Analysis
- SSH Session Analysis
- Evidence Validation
