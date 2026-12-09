# Ransomware Incident Response Scenario — Student Briefing

This exercise simulates a ransomware attack on a Linux system using the Rex malware family. Your mission is to investigate the incident, identify the malware's behavior, and gather evidence for further analysis.

| Exercise information | Details |
|---|---|
| Malware | Linux P2P Ransom botnet |
| Difficulty | Intermediate |
| Approach | Defence-oriented |
| NICE work role | Incident Response |

---

## 1. Malware Overview

### 1.1 Threat Profile

The Linux P2P Ransom botnet (Rex) is a ransomware variant that targets Linux systems. This malware combines ransomware capabilities with botnet functionality, using peer-to-peer (P2P) communication for command and control (C2). Key characteristics include:

- File encryption with ransom demands
- Lateral movement within networks
- Data exfiltration capabilities
- Persistence mechanisms
- P2P communication for C2 resilience

The malware is known to leave behind artifacts and logs that can be analyzed to understand its behavior and identify indicators of compromise.

---

## 2. Exercise Objective

### 2.1 Mission

You will investigate a ransomware attack on a Linux system, analyze the malware's behavior, and gather evidence for further analysis. The exercise focuses on identifying the command and control (C2) server communication, locating the ransomware script, and determining the exfiltration destination.

### 2.2 Learning Objectives

- Identify the C2 server port number from the ransom note
- Locate and analyze the ransomware script left behind by the attacker
- Determine the remote destination used for data exfiltration
- Correlate findings with known malware behavior patterns
- Document evidence for incident response and further analysis

### 2.3 Success Criteria

A successful student will demonstrate the ability to:
- Analyze ransomware artifacts and logs
- Identify key indicators of compromise
- Correlate findings with known malware behavior
- Document evidence systematically for incident response

---

## 3. Sandbox Topology & Malware Emulation

### 3.1 Network Architecture

| Network | Subnet / CIDR | Purpose |
|---|---|---|
| ransomware-switch | 192.168.90.0/24 | Internal network for ransomware scenario |

```
+---------------------+
|     router          |
|  192.168.90.1      |
+---------------------+
        |
        |
+---------------------+
| ransomware-switch   |
|  192.168.90.0/24    |
+---------------------+
        |
+---------------------+       +---------------------+       +---------------------+
|     c2-server       |       |     victim          |       |    exfil-server     |
|  192.168.90.5      |       |  192.168.90.10      |       |  192.168.90.20      |
+---------------------+       +---------------------+       +---------------------+
```

### 3.2 Host Inventory

| Hostname | Role | IP address | Network |
|---|---|---|---|
| c2-server | Command and control server | 192.168.90.5 | ransomware-switch |
| victim | Compromised host | 192.168.90.10 | ransomware-switch |
| exfil-server | Data exfiltration server | 192.168.90.20 | ransomware-switch |

### 3.3 Malware Emulation

The sandbox emulates the following malware behaviors:

- File encryption with AES-256
- Ransom note generation
- Data exfiltration via SSH and rsync
- C2 communication via a key server
- Artifact creation (ransomware script, logs)

### 3.4 Available Tools and Resources

- Linux command line utilities
- SSH access between hosts
- Ransomware script artifact
- Encryption and exfiltration logs
- Ransom note

---

## 4. Student Tasks

### 4.1 Accessing the Environment

| Access parameter | Value |
|---|---|
| Entry point | victim |
| Username | cyrano |
| Password | cyrano |
| Start passkey | start |

### 4.2 Training Tasks

#### Task 1 — C2 Server Communication Port Discovery

**Objective:** Identify the command and control (C2) server port number used by the ransomware.

**Activities:**
- Log in to the victim machine using the provided credentials
- Locate and read the ransom note in the user's home directory
- Extract the C2 server port number from the ransom note

**Expected submission:** The port number used by the C2 server.

**Completion criteria:** The student correctly identifies the C2 server port number from the ransom note.

#### Task 2 — Identification of the Ransomware Script

**Objective:** Locate and analyze the ransomware script left behind by the attacker.

**Activities:**
- Navigate to the `/tmp` directory on the victim machine
- Identify the ransomware script named `.crypt_agent`
- Analyze the script to understand its functionality

**Expected submission:** The path to the ransomware script.

**Completion criteria:** The student correctly identifies the path to the ransomware script and can describe its basic functionality.

#### Task 3 — Exfiltration Remote Destination

**Objective:** Determine the remote destination used for data exfiltration.

**Activities:**
- Analyze the ransomware script to find the exfiltration function
- Identify the remote destination specified in the script
- Document the exfiltration path for further investigation

**Expected submission:** The remote destination used for data exfiltration.

**Completion criteria:** The student correctly identifies the remote destination used for data exfiltration from the ransomware script.

---

## 5. Knowledge Gained

### 5.1 Practical Skills

- Analyzing ransomware artifacts and logs
- Identifying indicators of compromise
- Correlating findings with known malware behavior
- Documenting evidence for incident response

### 5.2 Tools and Technical Concepts

- Linux command line utilities
- SSH and rsync for data exfiltration
- Ransomware encryption mechanisms
- Command and control (C2) communication
- Malware artifact analysis
- Incident response documentation
