### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the BRICKSTORM backdoor. This malware is known for its sophisticated evasion techniques, including environment variable usage, logging, WebSocket communication, and command execution. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.
- Correlate network connections with suspicious activities.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Inspect the suspicious service:**
   ```bash
   systemctl cat updatemgr.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

4. **Identify the service name:**
   The service name is `updatemgr.service`.

**Hidden Flag:**
updatemgr.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services.
2. **Hint 2:** Filter for running services using `systemctl list-units --type=service --state=running`.
3. **Hint 3:** Inspect the suspicious service configuration with `systemctl cat <service-name>.service`.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   Identify the suspicious service `updatemgr.service`.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat updatemgr.service
   ```
   Look for the `ExecStart` command, which specifies the port number.

3. **Identify the port number:**
   The port number is `8090`.

**Hidden Flag:**
8090

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services.
2. **Hint 2:** Inspect the suspicious service configuration with `systemctl cat updatemgr.service`.
3. **Hint 3:** Look for the `ExecStart` command in the service configuration file.

### TRAINING_LEVEL
**Task Description:**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   Look for any unfamiliar or suspicious timer names.

3. **Inspect the suspicious timer:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This will show the timer configuration file, which includes the associated service.

4. **Identify the service name:**
   The service name is `local-inventory.service`.

**Hidden Flag:**
local-inventory.service

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers.
2. **Hint 2:** Filter for active timers using `systemctl list-timers --state=active`.
3. **Hint 3:** Inspect the suspicious timer configuration with `systemctl cat <timer-name>.timer`.