### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the BRICKSTORM Backdoor. This sophisticated malware uses SOCKS proxying, multi-layered web service communication, and varied command execution to obscure its activities. Your mission is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.
- Correlate network connections with suspicious activities.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
- Familiarity with systemd and network services.
- Understanding of basic incident response procedures.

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
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status vami.service
   ```
   This command will provide detailed information about the service, including its description, execution command, and status.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat vami.service
   ```
   This command will display the service unit file, which contains the configuration details, including the ExecStart command that launches the service.

4. **Identify the suspicious service:**
   From the service configuration, note the service name responsible for the suspicious activity. In this case, the service name is `vami.service`.

**Hidden Flag:**
vami.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. **Hint 2:** Use `systemctl status <service>` to check the status of a suspicious service and gather more information.
3. **Hint 3:** Use `systemctl cat <service>` to inspect the service configuration and identify the service name responsible for the suspicious activity.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the associated processes. Look for any unfamiliar or suspicious ports.

2. **Identify the port used by the suspicious service:**
   From the output of the previous command, note the port number associated with the suspicious service. In this case, the port number is `443`.

**Hidden Flag:**
443

**Hints:**
1. **Hint 1:** Use `ss -tulnp` to list all listening ports and identify any unfamiliar or suspicious ports.
2. **Hint 2:** Look for the port number associated with the suspicious service in the output of the previous command.
3. **Hint 3:** The port number is likely to be a common port used for secure communication, such as 443.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the suspicious data collection service, identified previously, automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command will provide detailed information about the timer, including its description, execution command, and status.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command will display the timer unit file, which contains the configuration details, including the OnCalendar directive that specifies the schedule.

4. **Identify the suspicious timer:**
   From the timer configuration, note the timer name responsible for scheduling the suspicious activity. In this case, the timer name is `lab-checkin.timer`.

**Hidden Flag:**
lab-checkin.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any unfamiliar or suspicious timer names.
2. **Hint 2:** Use `systemctl status <timer>` to check the status of a suspicious timer and gather more information.
3. **Hint 3:** Use `systemctl cat <timer>` to inspect the timer configuration and identify the timer name responsible for scheduling the suspicious activity.