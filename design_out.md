### INFO_LEVEL
**Scenario Title:** Sandworm Malware Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the Sandworm malware family, specifically the Exaramel backdoor. Your goal is to identify and analyze the malicious activities, understand the persistence mechanisms, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.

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
   This command will list all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will help you identify which services are currently active.

3. **Check service details:**
   ```bash
   systemctl status bkd.service
   ```
   This command provides detailed information about the `bkd.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `bkd.service` is responsible for the suspicious activity. The service name is `bkd.service`.

**Hidden Flag:**
The hidden flag is `bkd.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of the suspicious service with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the configuration file for the `bkd.service`.

2. **Identify the port in the ExecStart command:**
   The `ExecStart` line in the service configuration contains the port number. For example:
   ```bash
   ExecStart=/bin/sh -c '/usr/bin/ncat -lk 4444 -c "cat /var/log/local-inventory/inventory.log" >> /var/log/lab-checkin.log 2>&1'
   ```
   The port number is `4444`.

3. **Verify the port with network utilities:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and associated processes, confirming the port number.

**Hidden Flag:**
The hidden flag is `4444`.

**Hints:**
1. Use `systemctl cat <service>` to view the service configuration.
2. Look for the port number in the `ExecStart` command.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all systemd timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   This will help you identify which timers are currently active.

3. **Check timer details:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command provides detailed information about the `lab-checkin.timer`, including its schedule and associated service.

4. **Identify the timer responsible for the service:**
   The `lab-checkin.timer` is responsible for scheduling the `bkd.service`. The timer name is `lab-checkin.timer`.

**Hidden Flag:**
The hidden flag is `lab-checkin.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-unit-files --type=timer`.
3. Check the status of the suspicious timer with `systemctl status <timer>`.