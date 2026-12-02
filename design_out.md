### INFO_LEVEL
**Scenario Title:** Sandworm Intrusion Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a suspected Sandworm intrusion involving the P.A.S. Webshell. Your goal is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Analyze lateral movement activities and file transfers.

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
   The `bkd.service` is responsible for the suspicious activity. It is a listening service that communicates with an external system.

**Hidden Flag:**
bkd.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services, including inactive ones.
2. **Hint 2:** Filter for running services using `systemctl list-units --type=service --state=running`.
3. **Hint 3:** Check the status of the suspicious service with `systemctl status <service>`.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones.

2. **Check service details:**
   ```bash
   systemctl cat bkd.service
   ```
   This command provides detailed information about the `bkd.service`, including its description, execution command, and status.

3. **Identify the port:**
   The `ExecStart` line in the service file shows the command launched by the service with a port number as an argument. In this case, the port is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. **Hint 1:** Use `systemctl cat <service>` to view the service configuration file.
2. **Hint 2:** Look for the `ExecStart` line in the service file to identify the port number.
3. **Hint 3:** The port number is specified as an argument in the `ExecStart` command.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the suspicious data collection service, identified previously, automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will help you identify which timers are currently active.

3. **Check timer details:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command provides detailed information about the `lab-checkin.timer`, including its schedule and associated service.

4. **Identify the timer:**
   The `lab-checkin.timer` is responsible for scheduling the `lab-checkin.service`, which is the suspicious data collection service.

**Hidden Flag:**
lab-checkin.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers, including inactive ones.
2. **Hint 2:** Filter for active timers using `systemctl list-timers --state=active`.
3. **Hint 3:** Check the status of the suspicious timer with `systemctl status <timer>`.