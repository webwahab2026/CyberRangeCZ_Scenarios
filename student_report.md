# BRICKSTORM Backdoor Investigation — Student Briefing

## 1. Malware Overview
- Family / type, aliases, and behaviour class:
  - Malware family: BRICKSTORM
  - Type: Backdoor
  - Aliases: Not specified in this scenario
  - Behaviour class: Persistent, lateral movement, C2 communication

- What it does on a real system (infection vector, persistence, C2, payload, impact):
  - Infection vector: Not specified in this scenario
  - Persistence: Modifies the PATH environment variable
  - C2: Uses SOCKS proxying, multi-layered web service communication, and varied command execution to obscure its activities. Combines several sophisticated techniques, including DoH, nested TLS encryption, and the abuse of a legitimate cloud service to evade detection.
  - Payload: Contains the authentication key, HTTPS and WebSocket addresses as part of its sophisticated, multi-layered C2 evasion technique.
  - Impact: Not specified in this scenario

## 2. Exercise Objective
- The learning goal of this cyber-range exercise in 2-4 sentences:
  - To investigate a compromised Linux host infected with the BRICKSTORM backdoor, identify and analyze malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.
  - This exercise focuses on identifying suspicious services, analyzing systemd timers and services for persistence mechanisms, investigating lateral movement activities, and correlating network connections with suspicious activities.

- The difficulty level, the cybersecurity approach (attack/defence/mixed) and the NICE work role this scenario trains:
  - Difficulty level: Intermediate
  - Cybersecurity approach: Defence-oriented
  - NICE work role: Incident Response

- What a successful trainee will have demonstrated by the end:
  - The ability to identify suspicious services and their associated ports, analyze systemd timers and services for persistence mechanisms, investigate lateral movement activities and file transfers, and correlate network connections with suspicious activities.

## 3. Sandbox Topology & Malware Emulation
- Describe each host (name, role, network, IP) and the network layout from topology_yaml. A small ASCII diagram of the networks/hosts is encouraged.

```
  c2-server (192.168.40.5)
    |
  router (192.168.40.1)
    |
  +---------------------+
  |                     |
target (192.168.50.5) next-target (192.168.50.6)
```

- Hosts:
  - c2-server:
    - Role: Command and Control server
    - Network: server-switch (192.168.40.0/24)
    - IP: 192.168.40.5
  - target:
    - Role: Compromised host
    - Network: target-switch (192.168.50.0/24)
    - IP: 192.168.50.5
  - next-target:
    - Role: Potential lateral movement target
    - Network: target-switch (192.168.50.0/24)
    - IP: 192.168.50.6
  - router:
    - Role: Network router
    - Network: server-switch (192.168.40.0/24), target-switch (192.168.50.0/24)
    - IP: 192.168.40.1, 192.168.50.1

## 4. Student Tasks
- First, the ACCESS step: the credentials and the "start" passkey the student uses to enter the training levels (as stated in the scenario).
  - Entry Host: target
  - Username: cyrano
  - Password: cyrano
  - Passkey: start

- Then, for each TRAINING_LEVEL, a numbered task describing what the student must find or achieve and the TYPE of artifact/flag expected — WITHOUT yet giving the answer here.
  1. **Identify Suspicious Service**
     - Task: Investigate the running services and identify the service responsible for the suspicious activity.
     - TYPE: Service name (string)

  2. **Determine Network Port**
     - Task: Investigate the service and determine the network port associated with this communication.
     - TYPE: Port number (integer)

  3. **Identify File Transfer Service**
     - Task: Investigate the compromised host to identify the component responsible for transferring files to another host.
     - TYPE: Service name (string)

## 5. Knowledge Gained
- A bullet list of the concrete skills, tools and concepts the student will have practised, mapped where possible to the NICE role and MITRE techniques above.
  - Incident Response:
    - Identifying suspicious services and their associated ports.
    - Analyzing systemd timers and services for persistence mechanisms.
    - Investigating lateral movement activities and file transfers.
    - Correlating network connections with suspicious activities.
  - Tools:
    - systemctl
    - ncat
    - rsync
    - openssh-client
  - Concepts:
    - Command and Control (C2) communication.
    - Lateral movement.
    - Persistence mechanisms.
    - Network port identification.
