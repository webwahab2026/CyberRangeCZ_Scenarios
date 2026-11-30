### INFO_LEVEL
**Scenario Title:** CrossRAT Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised host that may be infected with the CrossRAT malware. Your goal is to identify and analyze the suspicious activities, determine the extent of the compromise, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for unauthorized persistence mechanisms.
- Analyze file transfer activities and their scheduling mechanisms.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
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
   This will help you identify which services are currently active.

3. **Check service details:**
   ```bash
   systemctl status hmar6.jar.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   Based on the output from the previous commands, you should notice a service named `hmar6.jar.service` that appears suspicious due to its unusual name and behavior.

**Hidden Flag:**
The service name is `hmar6.jar.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat hmar6.jar.service
   ```
   This command displays the configuration file for the service, which includes the port number.

2. **Inspect the service status:**
   ```bash
   systemctl status hmar6.jar.service
   ```
   This provides additional details about the service, including the port it is listening on.

3. **Verify the port with network tools:**
   ```bash
   ss -tulnp
   ```
   This command lists all listening ports and the associated processes, confirming the port used by the service.

**Hidden Flag:**
The C2 port number is `2223`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Check the service status with `systemctl status <service>`.
3. Verify the port using `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command displays all systemd timers, which are responsible for scheduling services.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   This helps identify which timers are currently active.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command shows the configuration of the timer, including its schedule and the service it triggers.

4. **Check the timer status:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This provides detailed information about the timer, confirming its role in scheduling the suspicious service.

**Hidden Flag:**
The timer name is `lab-checkin.timer`.

**Hints:**
1. List all timers using `systemctl list-timers --all`.
2. Filter for active timers with `systemctl list-unit-files --type=timer`.
3. Inspect the timer configuration using `systemctl cat <timer>`.
4. Check the timer status with `systemctl status <timer>`.