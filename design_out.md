### INFO_LEVEL
**Scenario Title:** Earth Lusca Incident Response

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network involving the Earth Lusca malware family, specifically the KTLVdoor backdoor. Your mission is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Analyze lateral movement activities and data exfiltration.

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
   This command lists all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command helps narrow down the list to currently running services.

3. **Check service details:**
   ```bash
   systemctl status bkd.service
   ```
   This command provides detailed information about the `bkd.service`, including its description, status, and the command it executes.

4. **Identify the suspicious service:**
   The `bkd.service` is unusual because it is a listening service that does not correspond to any known legitimate service on the system.

**Hidden Flag:**
The service name is `bkd.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter the list to see only running services with `systemctl list-units --type=service --state=running`.
3. Investigate the details of the suspicious service using `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command displays the configuration file for the `bkd.service`.

2. **Identify the port in the ExecStart command:**
   The `ExecStart` line in the service configuration shows the command that starts the service. Look for the port number specified as an argument.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners and their associated processes, confirming the port used by the service.

**Hidden Flag:**
The C2 port number is `443`.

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
   This command lists all systemd timers, which are responsible for scheduling services to run periodically.

2. **Identify the timer associated with the suspicious service:**
   Look for a timer that triggers the `bkd.service`.

3. **Check the timer details:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command displays the configuration file for the `lab-checkin.timer`, showing how often it triggers the service.

**Hidden Flag:**
The timer name is `lab-checkin.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Identify the timer associated with the suspicious service.
3. Check the timer details with `systemctl cat <timer>`.