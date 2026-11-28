# 🛡️ Wazuh SIEM Threat Detection & Incident Response Lab

<p align="center">
  <img src="https://img.shields.io/badge/Security-Blue%20Team-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SIEM-Wazuh-00A98F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Threat%20Detection-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>A hands-on Security Operations Center (SOC) home lab focused on threat detection, security monitoring, attack simulation, and incident investigation.</b>
</p>

---

## 📌 Project Overview

This project demonstrates the practical implementation of a **Wazuh SIEM home lab** to simulate real-world SOC operations.

The lab focuses on developing custom detection rules, monitoring security events, analyzing alerts, and investigating simulated attack activities using the MITRE ATT&CK framework.

I developed and tested **4 custom detection rules**, each mapped to relevant MITRE ATT&CK techniques. All four simulated attack scenarios were successfully detected.

### 🎯 Project Highlights

- Built and configured a Wazuh SIEM home lab.
- Developed 4 custom detection rules.
- Mapped detection rules to MITRE ATT&CK.
- Simulated attack activities to validate detection capabilities.
- Achieved 4 out of 4 successful detections.
- Practiced alert triage, log analysis, and IOC investigation.
- Explored incident escalation and SOC workflows.

---

## 🏗️ Lab Architecture

The following diagram illustrates the basic workflow of the SIEM detection lab.

```mermaid
flowchart TD
    A["Simulated Attack Activity"] --> B["Endpoint / Log Sources"]
    B --> C["Wazuh Agent"]
    C --> D["Wazuh Manager"]
    D --> E["Custom Detection Rules"]
    E --> F["Security Alerts"]
    F --> G["Alert Triage & Investigation"]
    G --> H["IOC Analysis"]
    H --> I["Incident Documentation & Escalation"]
```

---

## 🛠️ Tools & Technologies

| Tool / Framework | Purpose |
|---|---|
| Wazuh SIEM | Security monitoring and threat detection |
| MITRE ATT&CK | Adversary tactics and techniques mapping |
| Custom Detection Rules | Identifying suspicious activities |
| Log Analysis | Investigating system and security events |
| Attack Simulation | Testing detection capabilities |
| IOC Analysis | Investigating indicators of compromise |

---

## 🔍 Custom Detection Engineering

Developed four custom Wazuh detection rules and mapped them to the MITRE ATT&CK framework.

| Detection Rule | MITRE ATT&CK Mapping | Result |
|---|---|---|
| Detection Rule 1 | Add technique ID | ✅ Detected |
| Detection Rule 2 | Add technique ID | ✅ Detected |
| Detection Rule 3 | Add technique ID | ✅ Detected |
| Detection Rule 4 | Add technique ID | ✅ Detected |

*Note: Replace the generic rule names and technique IDs with your actual detection scenarios and mappings.*

---

## 🧪 Attack Simulation & Validation

To validate the effectiveness of the custom detection rules, simulated attack activities were performed in the lab environment.

The generated security events were monitored and analyzed through Wazuh.

### Detection Results

| Metric | Result |
|---|---:|
| Custom Detection Rules | 4 |
| Simulated Attack Scenarios | 4 |
| Successfully Detected | 4 |
| Undetected | 0 |
| Detection Success | 100% |

**Detection Validation: 4/4 successful detections.**

---

## 🚨 SOC Skills Practiced

This project provided practical exposure to the following SOC operations:

- **Security Monitoring:** Monitoring security events through Wazuh.
- **Alert Triage:** Reviewing and prioritizing generated security alerts.
- **Log Analysis:** Examining logs to identify suspicious activities.
- **IOC Analysis:** Investigating indicators of compromise.
- **Threat Detection:** Creating and validating custom detection rules.
- **MITRE ATT&CK:** Mapping detected activities to adversary techniques.
- **Incident Escalation:** Understanding the process of escalating security incidents.

---

## 📸 Lab Screenshots

Screenshots demonstrating the lab configuration, detection rules, simulated attacks, and successful alerts will be added here.

| Screenshot | Description |
|---|---|
| Wazuh Dashboard | SIEM dashboard and monitoring interface |
| Custom Detection Rules | Configured detection rules |
| Security Alerts | Generated detection alerts |
| Attack Simulation | Simulated attack activity |
| MITRE ATT&CK Mapping | Technique mapping |

<!-- Add your screenshots in a folder named screenshots and replace the placeholders below.

![Wazuh Dashboard](screenshots/wazuh-dashboard.png)
![Detection Alerts](screenshots/detection-alerts.png)
-->

---

## 📚 Key Learnings

Through this hands-on project, I gained practical experience in:

1. Understanding SIEM architecture and security monitoring.
2. Configuring a Wazuh SIEM environment.
3. Developing custom detection rules.
4. Mapping security events to MITRE ATT&CK.
5. Simulating attacks and validating detection logic.
6. Investigating security alerts and analyzing IOCs.
7. Understanding SOC alert triage and incident escalation workflows.

---

## 🚀 Future Improvements

- Develop additional custom detection rules.
- Integrate threat intelligence feeds.
- Automate incident response workflows.
- Explore advanced threat hunting techniques.
- Improve detection coverage using additional attack scenarios.

---

## 👨‍💻 Author

**Faizan Majeed**

Aspiring SOC Analyst | Cybersecurity Learner | Blue Team Enthusiast

Interested in Security Operations, SIEM, Threat Detection, Incident Response, and Digital Forensics.

---

<p align="center">
  <b>🔐 Learning by building. Detecting by investigating. Securing by understanding.</b>
</p>

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>
