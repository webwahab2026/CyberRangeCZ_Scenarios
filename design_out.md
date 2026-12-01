### INFO_LEVEL
**Scenario Title:** Mirai Worm Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Mirai worm infection in a network. The worm has turned networked devices running Linux into remotely controlled bots. Your goal is to identify the compromised hosts, understand the worm's behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify compromised hosts and services.
- Analyze worm behavior and communication patterns.
- Gather evidence for further investigation.

### ACCESS_LEVEL
**Entry Host:** patient-zero
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. Connect to the patient-zero host using SSH:
   ```bash
   ssh cyrano@192.168.90.5
   ```
2. List all running services:
   ```bash
   systemctl list-units --type=service --state=running
   ```
3. Look for unfamiliar or suspicious service names. Notice the service named `sysnet-monitor.service`.
4. Investigate the `sysnet-monitor.service` further:
   ```bash
   systemctl status sysnet-monitor.service
   ```
5. The service description and recent activity indicate it is the suspicious service.

**Hidden Flag:** sysnet-monitor.service

**Hint 1:**
Use `systemctl` commands to list and investigate running services.

**Hint 2:**
Look for services with unusual names or descriptions.

**Hint 3:**
Check the status of the suspicious service to confirm its activity.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Connect to the patient-zero host using SSH:
   ```bash
   ssh cyrano@192.168.90.5
   ```
2. Inspect the `sysnet-monitor.service` configuration:
   ```bash
   systemctl cat sysnet-monitor.service
   ```
3. Notice the `ExecStart` line, which points to a script. The script contains the port number used for communication.
4. Examine the script to find the port number:
   ```bash
   cat /opt/.worm/beacon.sh
   ```
5. The port number is specified in the `C2_PORT` variable.

**Hidden Flag:** 7777

**Hint 1:**
Use `systemctl cat` to inspect the service configuration.

**Hint 2:**
Look for the `ExecStart` line in the service configuration.

**Hint 3:**
Examine the script pointed to by `ExecStart` to find the port number.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Connect to the patient-zero host using SSH:
   ```bash
   ssh cyrano@192.168.90.5
   ```
2. List all timers to find the one associated with the beaconing service:
   ```bash
   systemctl list-timers --all
   ```
3. Notice the timer named `sysnet-monitor.timer`.
4. Investigate the timer further:
   ```bash
   systemctl status sysnet-monitor.timer
   ```
5. The timer is responsible for periodically starting the beaconing service.

**Hidden Flag:** sysnet-monitor.timer

**Hint 1:**
Use `systemctl list-timers` to list all timers.

**Hint 2:**
Look for timers associated with the beaconing service.

**Hint 3:**
Check the status of the timer to confirm its role in service persistence.