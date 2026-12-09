# Linux/Remaiten Botnet Investigation — Student Briefing

The network has detected unusual outbound traffic from multiple devices, suggesting a potential botnet infection. Your task is to investigate compromised hosts, identify botnet components, and understand their behavior.

| Exercise information | Details |
|---|---|
| Malware | Linux/Remaiten |
| Difficulty | Intermediate |
| Approach | Defence-oriented |
| NICE work role | Incident Response |

---

## 1. Malware Overview

### 1.1 Threat Profile

Linux/Remaiten is a botnet malware targeting routers and potentially other IoT devices. It combines capabilities of Tsunami (Kaiten) and Gafgyt with improvements and new features. The malware uses telnet scanning to spread, guessing login credentials from an embedded list. After successful login, it transfers architecture-appropriate downloader executables to the victim device, which then requests the bot binary from the C&C server.

---

## 2. Exercise Objective

### 2.1 Mission

Investigate a potential botnet infection on the network, identify compromised hosts, and understand their behavior. Focus on detecting unusual services, determining network communication ports, and identifying scheduling components responsible for malicious activities.

### 2.2 Learning Objectives

- Identify suspicious services running on compromised hosts.
- Determine network ports used for unauthorized communication.
- Investigate system components responsible for scheduling malicious activities.
- Analyze systemd service and timer configurations.
- Correlate service behavior with potential command-and-control (C2) communication.

### 2.3 Success Criteria

A successful student will have demonstrated the ability to:
- Identify and analyze suspicious services on compromised hosts.
- Determine network ports associated with malicious communication.
- Investigate and understand system components responsible for scheduling malicious activities.
- Correlate service behavior with potential C2 communication patterns.

---

## 3. Sandbox Topology & Malware Emulation

### 3.1 Network Architecture

| Network | Subnet / CIDR | Purpose |
|---|---|---|
| botnet-switch | 192.168.70.0/24 | Connects the C2 server and bot hosts |
| victim-switch | 192.168.80.0/24 | Connects the victim host |

```
router
  |
  |- botnet-switch
  |     |
  |     |- c2-server (192.168.70.5)
  |     |- bot1 (192.168.70.10)
  |     |- bot2 (192.168.70.11)
  |
  |- victim-switch
        |
        |- victim (192.168.80.100)
```

### 3.2 Host Inventory

| Hostname | Role | IP address | Network |
|---|---|---|---|
| c2-server | Command-and-control server | 192.168.70.5 | botnet-switch |
| bot1 | Compromised bot host | 192.168.70.10 | botnet-switch |
| bot2 | Compromised bot host | 192.168.70.11 | botnet-switch |
| victim | Target host | 192.168.80.100 | victim-switch |

### 3.4 Available Tools and Resources

- SSH access to hosts with username `cyrano` and password `cyrano`
- Standard Linux commands and tools
- Systemd service and timer management commands
- Network inspection tools like `ss` and `netcat`

---

## 4. Student Tasks

### 4.1 Accessing the Environment

| Access parameter | Value |
|---|---|
| Entry point | SSH to `bot1`, `bot2`, or `c2-server` |
| Username | `cyrano` |
| Password | `cyrano` |
| Start passkey | `start` |

### 4.2 Training Tasks

#### Task 1 — Identify the Suspicious Service

**Objective:** Investigate the running services on `bot1` and identify the service responsible for sending periodic beacons to the command-and-control (C2) server.

**Activities:**
- SSH into `bot1` using the provided credentials.
- List all services and look for any unfamiliar or suspicious service names.
- Check inactive services to identify any services that might be related to the unusual traffic.
- Inspect network connections to look for any connections to external IPs, especially `192.168.70.5`.

**Expected submission:** The name of the suspicious service.

**Completion criteria:** The student has correctly identified the service responsible for sending periodic beacons to the C2 server.

#### Task 2 — Determine the Network Port

**Objective:** Investigate the service on `bot1` and determine the network port associated with unauthorized communication.

**Activities:**
- SSH into `bot1` using the provided credentials.
- Inspect the service configuration to identify the script path.
- Examine the beacon script to find the `nc` command and identify the port number.

**Expected submission:** The network port number used for communication with the C2 server.

**Completion criteria:** The student has correctly identified the network port associated with the unauthorized communication.

#### Task 3 — Identify the Scheduling Component

**Objective:** Determine which system component is responsible for scheduling the C2 beacon service activity on `bot1`.

**Activities:**
- SSH into `bot1` using the provided credentials.
- List all timers and look for any timers related to the `bot-beacon.service`.
- Inspect the timer configuration to verify the schedule and associated service.

**Expected submission:** The name of the timer responsible for scheduling the C2 beacon service.

**Completion criteria:** The student has correctly identified the system component responsible for scheduling the C2 beacon service activity.

---

## 5. Knowledge Gained

### 5.1 Practical Skills

- Investigating running services on Linux systems.
- Analyzing systemd service and timer configurations.
- Inspecting network connections and identifying suspicious communication.
- Correlating service behavior with potential command-and-control (C2) communication.

### 5.2 Tools and Technical Concepts

- SSH for remote access.
- Systemd for service and timer management.
- Network inspection tools like `ss` and `netcat`.
- Linux command-line tools for service and process analysis.
- Understanding of botnet behavior and command-and-control (C2) communication.
