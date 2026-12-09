# BRICKSTORM Backdoor Investigation — Student Briefing

## 1. Malware Overview
- **Family / type**: BRICKSTORM Backdoor
- **Aliases**: Not specified in this scenario
- **Behaviour class**: Backdoor
- **What it does**:
  - Handles environment variables for connection parameters
  - Sets up logging
  - Configures a WebSocket connector
  - Creates service instances
  - Defines request handlers for different request types
  - Uses SOCKS proxying, VSOCK proxying, multi-layered web service communication, and varied command execution to obscure its activities
  - Uses XOR cipher encryption to hide key strings within its code
  - Uses obfuscation techniques to evade detection and hinder analysis
  - Maintains persistence using the `main_selfWatcher` function
- **Associated MITRE ATT&CK techniques**:
  - Persistence: T1547.001 (Registry Run Keys / Startup Folder)
  - Command and Control: T1071 (Application Layer Protocol)
  - Defense Evasion: T1055 (Process Injection)
  - Lateral Movement: T1021 (Remote Services)
- **Associated CVEs**: Not specified in this scenario

## 2. Exercise Objective
- **Learning goal**: Investigate a compromised Linux host infected with the BRICKSTORM backdoor, identify and analyze malicious activities, understand the backdoor's behavior, and gather evidence for further remediation.
- **Difficulty level**: Intermediate
- **Cybersecurity approach**: Defence-oriented
- **NICE work role**: Incident Response
- **Successful trainee**: By the end, the trainee will have demonstrated the ability to identify suspicious services, investigate systemd timers and services to uncover persistence mechanisms, and analyze file transfer activities to understand lateral movement techniques.

## 3. Sandbox Topology & Malware Emulation
- **Hosts**:
  - **c2-server**: 192.168.40.5
  - **target**: 192.168.50.5
  - **next-target**: 192.168.50.6
- **Networks**:
  - **server-switch**: 192.168.40.0/24 (not accessible by user)
  - **target-switch**: 192.168.50.0/24
- **Router**:
  - **router**: 192.168.40.1 (server-switch), 192.168.50.1 (target-switch)

```
server-switch (192.168.40.0/24)
    |
    | (not accessible by user)
    |
router (192.168.40.1)
    |
    | (accessible by user)
    |
target-switch (192.168.50.0/24)
    |
    +-- target (192.168.50.5)
    |
    +-- next-target (192.168.50.6)
```

- **Malware emulation**:
  - **Service**: `bkd.service` (emulates the backdoor service)
    - **Configuration**: `/etc/systemd/system/bkd.service`
    - **Port**: `8090` (emulates the C2 communication port)
  - **Timer**: `lab-checkin.timer` (emulates the persistence mechanism)
    - **Configuration**: `/etc/systemd/system/lab-checkin.timer`
  - **Files**:
    - `013211c56caaa697914b5b5871e4998d0298902e336e373ebb27b7db30917eaf` (emulates the payload file)
    - `74b4c6f7c7cae07c6f8edf3f2fb1e9206d4f1f9734e8e4784b15d192eec8cd8a4f59078fc0c56dc4ad0856cdd792337b5c92ffd3d2240c8a287a776df4363bba` (emulates the payload hash file)
  - **Network activity**: Intermittent connections from `c2-server` to `target` on port `8090` (emulates C2 communication)

## 4. Student Tasks
- **ACCESS step**:
  - **Credentials**: Hostname: `target`, Username: `cyrano`, Password: `cyrano`
  - **Start passkey**: `start`
- **TRAINING_LEVEL 1: Identify Suspicious Service**
  - **Task**: Investigate the running services and identify the service responsible for the suspicious activity.
  - **Expected artifact type**: Service name
- **TRAINING_LEVEL 2: Determine Network Port**
  - **Task**: Investigate the service and determine the network port associated with this communication.
  - **Expected artifact type**: Port number
- **TRAINING_LEVEL 3: Identify Systemd Timer**
  - **Task**: Determine which system component is responsible for scheduling the suspicious activity.
  - **Expected artifact type**: Timer name

## 5. Solution Walkthrough
- **TRAINING_LEVEL 1: Identify Suspicious Service**
  - **Solution**:
    1. List all services:
       ```bash
       systemctl list-units --type=service --all
       ```
    2. Check the status of the suspicious service:
       ```bash
       systemctl status bkd.service
       ```
    3. Inspect the service configuration:
       ```bash
       systemctl cat bkd.service
       ```
    4. Identify the service responsible for the suspicious activity:
       - **Flag**: `bkd.service`
- **TRAINING_LEVEL 2: Determine Network Port**
  - **Solution**:
    1. List all listening ports:
       ```bash
       ss -tulnp
       ```
    2. Identify the port used by the suspicious service:
       - Look for the port associated with the `bkd.service` process.
    3. Inspect the service configuration to confirm the port:
       ```bash
       systemctl cat bkd.service
       ```
    4. Determine the network port associated with the suspicious activity:
       - **Flag**: `8090`
- **TRAINING_LEVEL 3: Identify Systemd Timer**
  - **Solution**:
    1. List all systemd timers:
       ```bash
       systemctl list-timers --all
       ```
    2. Identify the timer responsible for the suspicious service:
       - Look for the timer associated with the `bkd.service`.
    3. Inspect the timer configuration:
       ```bash
       systemctl cat lab-checkin.timer
       ```
    4. Determine the timer responsible for scheduling the suspicious activity:
       - **Flag**: `lab-checkin.timer`

## 6. Knowledge Gained
- **Skills**:
  - Identifying suspicious services and their associated network ports
  - Investigating systemd timers and services to uncover persistence mechanisms
  - Analyzing file transfer activities to understand lateral movement techniques
- **Tools**:
  - `systemctl` for managing and inspecting services and timers
  - `ss` for listing listening ports and associated processes
- **Concepts**:
  - Persistence mechanisms using systemd timers
  - Command and Control (C2) communication
  - Lateral movement techniques
- **NICE role**: Incident Response
- **MITRE techniques**:
  - Persistence: T1547.001 (Registry Run Keys / Startup Folder)
  - Command and Control: T1071 (Application Layer Protocol)
  - Defense Evasion: T1055 (Process Injection)
  - Lateral Movement: T1021 (Remote Services)
