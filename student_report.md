# BRICKSTORM Backdoor Investigation — Student Briefing

You are an incident responder investigating a compromised Linux host infected with the BRICKSTORM backdoor. This sophisticated malware uses environment variables, logging, WebSocket communication, and command execution to evade detection. Your mission is to identify and analyze malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

| Exercise information | Details |
|---|---|
| Malware | BRICKSTORM Backdoor |
| Difficulty | Intermediate |
| Approach | Defence-oriented |
| NICE work role | Incident Response |

---

## 1. Malware Overview

### 1.1 Threat Profile

BRICKSTORM is a backdoor variant designed to handle environment variables for connection parameters, set up logging, configure a WebSocket connector, create service instances, and define request handlers for different request types. The malware uses VSOCK proxying, multi-layered web service communication, and varied command execution to obscure its activities. It employs Exclusive OR (XOR) cipher encryption to hide key strings within its code and uses obfuscation techniques to evade detection and hinder analysis.

### 1.2 Real-World Behaviour

| Behaviour | Description |
|---|---|
| Initial access | Not specified in this scenario |
| Execution | Uses environment variables for connection parameters, sets up logging, configures a WebSocket connector, creates service instances, and defines request handlers |
| Persistence | Modifies the PATH environment variable |
| Command and control | Uses VSOCK proxying and multi-layered web service communication |
| Payload | Uses XOR cipher encryption and obfuscation techniques |
| Impact | Not specified in this scenario |

### 1.3 MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique name |
|---|---|---|
| Not specified in this scenario | Not specified in this scenario | Not specified in this scenario |

---

## 2. Exercise Objective

### 2.1 Mission

Your goal is to investigate a compromised Linux host infected with the BRICKSTORM backdoor. You will identify suspicious services, analyze systemd timers and services for persistence mechanisms, investigate lateral movement activities and file transfers, and correlate network connections with suspicious activities.

### 2.2 Learning Objectives

- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.
- Correlate network connections with suspicious activities.

### 2.3 Success Criteria

A successful student will have demonstrated the ability to identify and analyze malicious activities, understand the backdoor's behavior, and gather evidence for further investigation. The student will have completed all tasks by providing accurate answers and demonstrating a thorough understanding of the investigation process.

---

## 3. Sandbox Topology & Malware Emulation

### 3.1 Network Architecture

| Network | Subnet / CIDR | Purpose |
|---|---|---|
| server-switch | 192.168.40.0/24 | Not specified in this scenario |
| target-switch | 192.168.50.0/24 | Not specified in this scenario |

```
target-switch (192.168.50.0/24)
    |
    |-- target (192.168.50.5)
    |-- next-target (192.168.50.6)
    |
router (192.168.50.1)
    |
server-switch (192.168.40.0/24)
    |
    |-- c2-server (192.168.40.5)
```

### 3.2 Host Inventory

| Hostname | Role | IP address | Network |
|---|---|---|---|
| c2-server | Command and control server | 192.168.40.5 | server-switch |
| target | Compromised host | 192.168.50.5 | target-switch |
| next-target | Potential lateral movement target | 192.168.50.6 | target-switch |

### 3.3 Malware Emulation

| Real-world behaviour | Sandbox representation |
|---|---|
| Environment variable usage | Not specified in this scenario |
| Logging | Not specified in this scenario |
| WebSocket connector | Not specified in this scenario |
| Service instances | Not specified in this scenario |
| Request handlers | Not specified in this scenario |
| VSOCK proxying | Not specified in this scenario |
| Multi-layered web service communication | Not specified in this scenario |
| Varied command execution | Not specified in this scenario |
| XOR cipher encryption | Not specified in this scenario |
| Obfuscation techniques | Not specified in this scenario |

### 3.4 Available Tools and Resources

- SSH access to the `target` host with the username `cyrano` and password `cyrano`.
- Systemd commands for service and timer management.
- Networking tools for investigating connections and ports.

---

## 4. Student Tasks

### 4.1 Accessing the Environment

| Access parameter | Value |
|---|---|
| Entry point | `target` |
| Username | `cyrano` |
| Password | `cyrano` |
| Start passkey | `start` |

### 4.2 Training Tasks

#### Task 1 — Identify Suspicious Service

**Objective:** Identify the service responsible for the suspicious activity on the compromised host.

**Activities:**
- Investigate the running services on the `target` host.
- Identify any unfamiliar or suspicious service names.
- Analyze the service configuration to understand its behavior.

**Expected submission:** The name of the suspicious service.

**Completion criteria:** The student has correctly identified the suspicious service responsible for the unauthorized activity.

#### Task 2 — Determine Network Port

**Objective:** Determine the network port associated with the suspicious service.

**Activities:**
- Inspect the configuration of the suspicious service.
- Identify the port number used for communication.
- Correlate the port with network connections.

**Expected submission:** The network port number associated with the suspicious service.

**Completion criteria:** The student has correctly identified the network port used by the suspicious service for communication.

#### Task 3 — Identify System Information Collection Service

**Objective:** Identify the service responsible for collecting system information without an authorized administrative purpose.

**Activities:**
- Investigate the systemd timers and services on the `target` host.
- Identify any unfamiliar or suspicious timer names.
- Analyze the timer configuration to understand its associated service.

**Expected submission:** The name of the service responsible for collecting system information.

**Completion criteria:** The student has correctly identified the service responsible for collecting system information without an authorized administrative purpose.

---

## 5. Knowledge Gained

### 5.1 Practical Skills

- Investigating running services and their configurations.
- Analyzing systemd timers and services for persistence mechanisms.
- Identifying network ports associated with suspicious services.
- Correlating network connections with suspicious activities.

### 5.2 Tools and Technical Concepts

- Systemd commands for service and timer management.
- Networking tools for investigating connections and ports.
- SSH access for remote host investigation.
- Linux command-line tools for system analysis.

### 5.3 Competency Mapping

| Learning outcome | Related task(s) | NICE / MITRE mapping |
|---|---|---|
| Identify suspicious services and their associated ports | Task 1, Task 2 | Not specified in this scenario |
| Analyze systemd timers and services for persistence mechanisms | Task 3 | Not specified in this scenario |
| Investigate lateral movement activities and file transfers | Not specified in this scenario | Not specified in this scenario |
| Correlate network connections with suspicious activities | Task 2 | Not specified in this scenario |

This exercise will develop your practical competencies in incident response, focusing on identifying and analyzing malicious activities, understanding backdoor behavior, and gathering evidence for further investigation.
