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
#### Task 1: Suspicious C2 Service Discovery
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
   systemctl cat vmware-sphere.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

4. **Identify the service name:**
   The service name is `vmware-sphere.service`.

**Hidden Flag:**
vmware-sphere.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter the list to show only running services with `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service configuration with `systemctl cat <service>`.

#### Task 2: C2 Communication Discovery (Port)
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service configuration:**
   ```bash
   systemctl cat vmware-sphere.service
   ```
   Look for the `ExecStart` line, which specifies the command launched by the service.

2. **Identify the port number:**
   The `ExecStart` line contains the port number as an argument. In this case, it is `8090`.

**Hidden Flag:**
8090

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line in the configuration file.
3. The port number is specified as an argument in the `ExecStart` command.

#### Task 3: Persistence Discovery for Data Collection Service
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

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
   This will show the timer configuration file, which includes the `OnUnitActiveSec` line.

4. **Identify the timer name:**
   The timer name is `local-inventory.timer`.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter the list to show only active timers with `systemctl list-timers --state=active`.
3. Inspect the suspicious timer configuration with `systemctl cat <timer>`.