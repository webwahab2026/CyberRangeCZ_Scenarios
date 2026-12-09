# BRICKSTORM Backdoor Investigation — Student Briefing

You are an incident responder investigating a compromised Linux host infected with the BRICKSTORM Backdoor. This sophisticated malware uses SOCKS proxying, multi-layered web service communication, and varied command execution to obscure its activities. Your mission is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

| Exercise information | Details |
|---|---|
| Malware | BRICKSTORM Backdoor |
| Difficulty | Intermediate |
| Approach | Defence-oriented |
| NICE work role | Incident Response |

---

## 1. Malware Overview

### 1.1 Threat Profile

The BRICKSTORM Backdoor is a sophisticated malware variant that uses several advanced techniques to evade detection. It employs SOCKS proxying, multi-layered web service communication, and varied command execution to obscure its activities. The backdoor combines techniques including DNS-over-HTTPS (DoH), nested TLS encryption, and the abuse of a legitimate cloud service for command and control (C2) communication.

The malware is known to perform lateral movement, exfiltration, and maintain persistence on infected systems. It specifically targets Linux platforms and has been identified in the wild with the binary name `vami` and payload name `vmsrc`.

---

## 2. Exercise Objective

### 2.1 Mission

Your task is to investigate a compromised Linux host infected with the BRICKSTORM Backdoor. You will identify suspicious services, analyze systemd timers and services for persistence mechanisms, investigate lateral movement activities, and correlate network connections with suspicious activities.

### 2.2 Learning Objectives

- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.
- Correlate network connections with suspicious activities.

### 2.3 Success Criteria

A successful student will have demonstrated the ability to identify and analyze malicious activities, understand the backdoor's behavior, and gather evidence for further investigation. You will have practiced incident response procedures and used Linux commands and system administration tools to investigate the compromised host.

---

## 3. Sandbox Topology & Malware Emulation

### 3.1 Network Architecture

| Network | Subnet / CIDR | Purpose |
|---|---|---|
| server-switch | 192.168.40.0/24 | Hosts the C2 server |
| target-switch | 192.168.50.0/24 | Hosts the compromised target and next-target systems |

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
| c2-server | Command and Control Server | 192.168.40.5 | server-switch |
| target | Compromised Host | 192.168.50.5 | target-switch |
| next-target | Potential Lateral Movement Target | 192.168.50.6 | target-switch |

### 3.4 Available Tools and Resources

- Linux command-line tools (e.g., `systemctl`, `ss`, `grep`)
- Systemd service and timer management
- SSH access for lateral movement investigation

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
- Investigate the running services on the compromised host.
- Identify the service responsible for the suspicious activity.

**Expected submission:** The name of the suspicious service.

**Completion criteria:** You have correctly identified the service responsible for the suspicious activity.

#### Task 2 — Identify Network Port

**Objective:** Determine the network port associated with the suspicious service.

**Activities:**
- Investigate the listening ports on the compromised host.
- Identify the port number associated with the suspicious service.

**Expected submission:** The network port number associated with the suspicious service.

**Completion criteria:** You have correctly identified the network port associated with the suspicious service.

#### Task 3 — Identify Suspicious Timer

**Objective:** Determine which system component is responsible for scheduling the suspicious activity.

**Activities:**
- Investigate the systemd timers on the compromised host.
- Identify the timer responsible for scheduling the suspicious activity.

**Expected submission:** The name of the suspicious timer.

**Completion criteria:** You have correctly identified the timer responsible for scheduling the suspicious activity.

---

## 5. Knowledge Gained

### 5.1 Practical Skills

- Investigating running services and their associated ports.
- Analyzing systemd timers and services for persistence mechanisms.
- Correlating network connections with suspicious activities.

### 5.2 Tools and Technical Concepts

- Linux command-line tools (e.g., `systemctl`, `ss`, `grep`)
- Systemd service and timer management
- SSH access for lateral movement investigation
- Incident response procedures
- Network port analysis
- Service and timer configuration inspection
