# Cryptominer Investigation — Student Briefing

Security monitoring has detected unusual CPU-intensive activity on the `miner-host` system. Your task is to investigate this activity, identify the malicious service responsible, determine its communication patterns, and uncover how it maintains persistence on the system. Additionally, you will need to investigate potential lateral movement to other hosts in the environment.

| Exercise information | Details |
|---|---|
| Malware | Coinminer |
| Difficulty | Intermediate |
| Approach | Defence-oriented |
| NICE work role | Incident Response |

---

## 1. Malware Overview

### 1.1 Threat Profile

The malware is a coinminer that infects Linux servers. It uses various scripts to download and execute payloads from different URLs. The malware establishes persistence through cron jobs and other mechanisms. It does not exhibit lateral movement or exfiltration capabilities.

---

## 2. Exercise Objective

### 2.1 Mission

Your mission is to investigate unusual CPU-intensive activity on the `miner-host` system. You will identify the malicious service responsible, determine its communication patterns, and uncover how it maintains persistence on the system. Additionally, you will investigate potential lateral movement to other hosts in the environment.

### 2.2 Learning Objectives

- Identify the suspicious service responsible for the unusual activity.
- Determine the network port associated with the service's communication.
- Identify the persistence mechanism used by the malware.
- Investigate potential lateral movement to other hosts.

### 2.3 Success Criteria

A successful student will have demonstrated the ability to investigate and analyze a compromised system, identify malicious services, determine their communication patterns, and uncover persistence mechanisms. The student will also have investigated potential lateral movement to other hosts in the environment.

---

## 3. Sandbox Topology & Malware Emulation

### 3.1 Network Architecture

| Network | Subnet / CIDR | Purpose |
|---|---|---|
| pool-switch | 192.168.40.0/24 | Internal network for the pool server |
| victim-switch | 192.168.50.0/24 | Network for compromised hosts |

```
miner-host (192.168.50.5) ----+---- router (192.168.50.1)
                                |
second-host (192.168.50.6) ----+
                                |
pool-server (192.168.40.5) ----+---- router (192.168.40.1)
```

### 3.2 Host Inventory

| Hostname | Role | IP address | Network |
|---|---|---|---|
| pool-server | Mining pool server | 192.168.40.5 | pool-switch |
| miner-host | Compromised host | 192.168.50.5 | victim-switch |
| second-host | Potential lateral movement target | 192.168.50.6 | victim-switch |

### 3.3 Malware Behaviour

The malware establishes persistence through cron jobs and other mechanisms. It communicates with a mining pool server on port 8080. The malware does not exhibit lateral movement or exfiltration capabilities.

### 3.4 Available Tools and Resources

- SSH access to `miner-host` and `second-host`
- System monitoring tools (`ps`, `top`, `systemctl`)
- Network scanning tools (`nmap`)
- File inspection tools (`cat`, `grep`, `ls`)

---

## 4. Student Tasks

### 4.1 Accessing the Environment

To access the sandbox environment, use the following credentials:

| Access parameter | Value |
|---|---|
| Entry point | `miner-host` |
| Username | `cyrano` |
| Password | `cyrano` |
| Start passkey | `start` |

### 4.2 Training Tasks

#### Task 1 — Identify the Suspicious Service

**Objective:** Investigate the running services on the compromised host and identify the service responsible for the suspicious activity.

**Activities:**
- Connect to the `miner-host` using SSH.
- List all running services.
- Identify the service with high CPU usage.
- Check the association between the process PID and the service.

**Expected submission:** The name of the suspicious service.

**Completion criteria:** The student has correctly identified the service responsible for the unusual CPU-intensive activity.

#### Task 2 — Determine the Network Port

**Objective:** Investigate the service and determine the network port associated with its communication.

**Activities:**
- Check the configuration of the identified service.
- Identify the script launched by the service.
- Read the contents of the script to determine the network port.

**Expected submission:** The network port number used by the service.

**Completion criteria:** The student has correctly identified the network port associated with the service's communication.

#### Task 3 — Identify Persistence Mechanism

**Objective:** Determine the mechanism responsible for maintaining the miner service across reboots and process termination.

**Activities:**
- Verify the status of the identified service.
- Look for any restart policies or timers associated with the service.
- List all cron jobs and identify the one responsible for restarting the service.

**Expected submission:** The path to the cron job responsible for restarting the service.

**Completion criteria:** The student has correctly identified the persistence mechanism used by the malware.

---

## 5. Knowledge Gained

### 5.1 Practical Skills

- Investigating and analyzing compromised systems.
- Identifying malicious services and their communication patterns.
- Uncovering persistence mechanisms.
- Investigating potential lateral movement.

### 5.2 Tools and Technical Concepts

- SSH for remote access.
- System monitoring tools (`ps`, `top`, `systemctl`).
- Network scanning tools (`nmap`).
- File inspection tools (`cat`, `grep`, `ls`).
- Cron jobs for persistence.
- Service configuration and management.
