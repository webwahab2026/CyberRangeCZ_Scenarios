# BRICKSTORM Backdoor Investigation — Student Briefing

## 1. Malware Overview
The BRICKSTORM backdoor is a 64-bit ELF executable written in Go, designed for Linux platforms. It employs environment variables for connection parameters, logging, WebSocket connectors, and request handlers. Key behaviors include:
- **C2 Communication**: Uses WebSocket (wss://[redacted].com/cloudapi) and VSOCK proxying
- **Persistence**: Modifies PATH environment variable
- **Lateral Movement**: Capable of moving within the network
- **Exfiltration**: Uses WebService handler for data exfiltration
- **Evasion**: Uses XOR cipher encryption and custom obfuscation tools
- **Indicators**: Payload hash (aaf5569c8e349c15028bc3fac09eb982efb06eabac955b705a6d447263658e38), service name (vmware-sphere), process name (updatemgr)

## 2. Exercise Objective
**Difficulty**: Intermediate
**Approach**: Defence-oriented
**NICE Role**: Incident Response
**Outcomes**:
- Identify suspicious services and ports
- Analyze persistence mechanisms
- Investigate lateral movement
- Correlate network connections with malicious activities

## 3. Sandbox Topology & Malware Emulation
**Hosts**:
- `target` (192.168.50.5): Compromised host running BRICKSTORM
- `next-target` (192.168.50.6): Potential lateral movement target
- `c2-server` (192.168.40.5): Command and control server

**Networks**:
- `target-switch` (192.168.50.0/24): Connects target hosts
- `server-switch` (192.168.40.0/24): Connects C2 server

**Malware Artifacts**:
- Service: `vmware-sphere.service` (port 8090)
- Timer: `local-inventory.timer`
- Dropped file: `/etc/applmgmt/appliance/vami`
- Removed file: `/usr/java/jre-vmware/bin/updatemgr`
- Process: `updatemgr`

## 4. Student Tasks
**ACCESS**:
- Host: `target`
- Username: `cyrano`
- Password: `cyrano`
- Method: SSH
- Passkey: `start`

**TRAINING**:
1. **Suspicious C2 Service Discovery**
   - Identify the malicious service name (string artifact)
   - Expected command: `systemctl list-units --type=service --all`

2. **C2 Communication Discovery (Port)**
   - Determine the network port used for C2 (numeric artifact)
   - Expected command: `systemctl cat vmware-sphere.service`

3. **Persistence Discovery for Data Collection Service**
   - Find the timer responsible for persistence (string artifact)
   - Expected command: `systemctl list-timers --all`

## 5. Knowledge Gained
- Linux service and timer analysis
- Network port identification
- Persistence mechanism investigation
- Lateral movement detection
- **NICE Framework**: INC-RESP.001, INC-RESP.002, INC-RESP.003
- **MITRE ATT&CK**: T1053.003, T1071.001, T1059.004, T1547.002
