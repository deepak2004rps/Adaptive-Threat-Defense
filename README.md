# Adaptive-Threat-Defense

Adaptive Threat Defense: Integrating Wazuh with SOAR for Automated Response

---
## Repository Notice

This repository is a **public view-only repository** created to provide an overview and understanding of the project architecture, objectives, and current implementation status.

The **main development repository is currently private**, as the project is still under active development and evaluation. To maintain code integrity, academic compliance, and controlled iteration during the ongoing phase of the project, implementation details and source code are not publicly exposed at this time.

This public repository is intended for:
- Understanding the project concept and design
- Reviewing the tools and technologies used
- Tracking the current implementation progress
- Evaluating the overall approach and future scope

Once the project reaches completion, relevant components of the implementation may be selectively made public.

---
## Objective
To design and implement an open-source Security Operations Center (SOC) automation framework that enables automated threat detection, enrichment, and response, while retaining human analyst control for critical decisions.

---

## Tools and Technologies
- Wazuh – Security Information and Event Management (SIEM)
- Shuffle – Security Orchestration, Automation, and Response (SOAR)
- Sysmon – Endpoint telemetry for Windows
- Docker and Docker Compose – Containerized deployment
- Linux and Windows Virtual Machines – Test environment
- Mimikatz – Controlled attack simulation (defensive testing only)

---

## High-Level Architecture

Endpoints (Windows / Linux)  
↓  
Wazuh Agents  
↓  
Wazuh Manager (SIEM)  
↓  
Shuffle (SOAR via Webhooks)  
↓  
Automated Enrichment and Response  

---

## Implemented Features

### 1. Log Collection and Monitoring
- Wazuh agents deployed on both Windows and Linux endpoints
- Sysmon is configured on Windows systems to capture process creation and security events
- Logs successfully forwarded to and indexed by the Wazuh Manager
- Centralized visibility of endpoint activity achieved through Wazuh dashboards

---

### 2. Threat Detection
- Custom Wazuh detection rules implemented
- Detection of credential dumping behavior using Sysmon telemetry
- Mimikatz execution successfully detected in a controlled environment
- Alerts mapped to MITRE ATT&CK technique T1003 (Credential Dumping)

---

### 3. SOAR Automation using Shuffle
- Wazuh alerts forwarded to Shuffle using webhooks
- Shuffle workflows created for automated alert handling
- Alert data parsed and processed within Shuffle playbooks
- Automated actions triggered based on alert severity
- Shuffle is deployed and managed using Docker containers

---

### 4. End-to-End Validation
- Mimikatz executed in an isolated lab environment for defensive validation
- Wazuh successfully generated alerts upon detection
- Alerts forwarded to Shuffle in real time
- Automated workflows executed as expected
- Complete detection-to-response pipeline validated

---

## Current Limitations
- TheHive case management integration is not yet completed
- No AI or machine learning–based threat scoring implemented
- Limited performance metrics and false-positive evaluation
- Manual analyst feedback loop not yet incorporated

---

## Future Enhancements
- Integration of TheHive for structured incident and case management
- Implementation of a manual override and analyst feedback mechanism
- Introduction of AI and machine learning models for adaptive threat detection
- Improved alert prioritization and severity scoring
- Expansion to cloud and large-scale environments

---

## Project Status
Phase: Core Detection and SOAR Automation Completed  
Next Phase: Case Management and Adaptive Intelligence
