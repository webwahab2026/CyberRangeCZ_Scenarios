### INFO_LEVEL
**Scenario Title:** KrustyLoader Investigation

**Scenario Description:**
Security monitoring has detected unusual network activity on the victim host. Your task is to investigate the compromised system, identify the malicious activities, and gather evidence of the compromise.

**Learning Objectives:**
- Enumerate running and inactive services to identify suspicious activities.
- Investigate network communication to determine the C2 server details.
- Analyze persistence mechanisms to understand how the malware maintains its presence on the system.
- Investigate the initial compromise to understand how the malware was deployed.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends a message to a server.

**Step-by-Step Solution:**
1. Connect to the victim host using SSH:
   ```bash
   ssh cyrano@192.168.120.10
   ```
2. List all services to identify the suspicious one:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Look for unfamiliar or suspicious service names. The service responsible for the suspicious activity is likely to have an unusual name or description.
4. The suspicious service is named `session-mgr.service`.

**Hidden Flag:**
The hidden flag is the name of the suspicious service: `session-mgr.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. The suspicious service is likely to be related to session management.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Connect to the victim host using SSH:
   ```bash
   ssh cyrano@192.168.120.10
   ```
2. Inspect the suspicious service to find the port number:
   ```bash
   systemctl cat session-mgr.service
   ```
3. Look for the `ExecStart` line in the service file. The port number is specified in this line.
4. The port number used for communication is `6060`.

**Hidden Flag:**
The hidden flag is the port number: `6060`.

**Hints:**
1. Use `systemctl cat session-mgr.service` to inspect the service file.
2. Look for the `ExecStart` line to find the port number.
3. The port number is specified in the script launched by the service.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the RAT beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Connect to the victim host using SSH:
   ```bash
   ssh cyrano@192.168.120.10
   ```
2. List all timers to identify the one responsible for the persistence:
   ```bash
   systemctl list-unit-files --type=timer
   ```
3. Inspect the timer to confirm its association with the suspicious service:
   ```bash
   systemctl cat session-mgr.timer
   ```
4. The timer responsible for the persistence is named `session-mgr.timer`.

**Hidden Flag:**
The hidden flag is the name of the timer: `session-mgr.timer`.

**Hints:**
1. Use `systemctl list-unit-files --type=timer` to list all timers.
2. Look for timers associated with the suspicious service.
3. The timer is likely to have a name similar to the service.