### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host infected with the BRICKSTORM backdoor. This malware uses sophisticated techniques to evade detection, including SOCKS proxying, multi-layered web service communication, and varied command execution. Your mission is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.
- Correlate network connections with malicious activities.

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
   systemctl cat updatemgr.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

4. **Identify the service name:**
   The service name is `updatemgr.service`.

**Hidden Flag:**
updatemgr.service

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
   systemctl cat updatemgr.service
   ```
   Look for the ExecStart command, which specifies the port number.

2. **Verify the port with `ss` command:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and associated processes.

3. **Identify the port number:**
   The port number is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. Use `systemctl cat updatemgr.service` to inspect the service configuration.
2. Look for the ExecStart command to find the port number.
3. Verify the port with `ss -tulnp`.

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
   systemctl list-unit-files --type=timer
   ```
   Look for any unfamiliar or suspicious timer names.

3. **Inspect the suspicious timer:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This will show the timer configuration file, which includes the OnCalendar directive.

4. **Identify the timer name:**
   The timer name is `local-inventory.timer`.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter the list to show only active timers with `systemctl list-unit-files --type=timer`.
3. Inspect the suspicious timer configuration with `systemctl cat <timer>`.