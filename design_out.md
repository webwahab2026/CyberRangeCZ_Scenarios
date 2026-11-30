### INFO_LEVEL
**Scenario Title:** Umbreon Rootkit Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Umbreon rootkit. The rootkit is designed to hide its presence, manipulate system processes, and provide backdoor access to the attacker. Your goal is to identify the rootkit's activities, understand its behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify suspicious services and processes.
- Analyze network communication for signs of command and control (C2) activity.
- Investigate persistence mechanisms.
- Discover hidden artifacts and credentials.
- Understand the rootkit's lateral movement capabilities.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano

### TRAINING_LEVEL
**Task 1: Suspicious C2 Beaconing Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends beacon to the attacker.

**Step-by-Step Solution:**
1. List all running and inactive services using the following command:
   ```bash
   systemctl list-units --type=service --all
   ```
2. Look for services with unusual names or descriptions. Pay particular attention to services that might be related to network communication or system monitoring.
3. Identify the service named "espeon-shell.service" as it appears to be related to the suspicious activity.
4. Verify the service details using:
   ```bash
   systemctl cat espeon-shell.service
   ```
5. The hidden flag is the name of the suspicious service.

**Hidden Flag:**
espeon-shell.service

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Look for services with unusual names or descriptions.

**Hint 3:**
The suspicious service is related to network communication.

### TRAINING_LEVEL
**Task 2: Communication with the Attacker Host Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Check the details of the suspicious service using:
   ```bash
   systemctl cat espeon-shell.service
   ```
2. Look for the `ExecStart` line in the service file, which specifies the path to the script launched by the beacon service.
3. The script contains the port number to establish communication with the attacker.
4. The port number is found in the `ExecStart` line of the service file.
5. The hidden flag is the port number used for communication.

**Hidden Flag:**
4444

**Hint 1:**
Use `systemctl cat espeon-shell.service` to view the service details.

**Hint 2:**
Look for the `ExecStart` line in the service file.

**Hint 3:**
The port number is specified in the script launched by the beacon service.

### TRAINING_LEVEL
**Task 3: Persistence Discovery for Beacon Service**

**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Check the status of the suspicious service using:
   ```bash
   systemctl status espeon-shell.service
   ```
2. Look for any related timers or cron jobs that might be responsible for restarting the service.
3. Use the following command to list all timers:
   ```bash
   systemctl list-timers --all
   ```
4. Identify the timer named "udev-helper.timer" as it appears to be related to the suspicious service.
5. Verify the timer details using:
   ```bash
   systemctl cat udev-helper.timer
   ```
6. The hidden flag is the path to the cron job responsible for the persistence mechanism.

**Hidden Flag:**
/etc/cron.d/dbus-cleanup

**Hint 1:**
Use `systemctl status espeon-shell.service` to check the service status.

**Hint 2:**
Look for related timers or cron jobs using `systemctl list-timers --all`.

**Hint 3:**
The timer named "udev-helper.timer" is related to the suspicious service.