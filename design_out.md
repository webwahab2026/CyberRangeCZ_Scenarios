### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the BRICKSTORM backdoor. This malware is known for its sophisticated evasion techniques and multi-layered communication capabilities. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further remediation.

**Learning Objectives:**
1. Identify suspicious services and their associated network ports.
2. Investigate systemd timers and services to uncover persistence mechanisms.
3. Analyze file transfer activities to understand lateral movement techniques.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** User-level access with sudo privileges

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bkd.service
   ```
   This command will provide detailed information about the service, including its description, execution command, and status.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service unit file, which contains the configuration details, including the ExecStart command that launches the service.

4. **Identify the service responsible for the suspicious activity:**
   From the service configuration, note the service name `bkd.service`.

**Hidden Flag:**
bkd.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. **Hint 2:** Use `systemctl status <service>` to check the status of a suspicious service and gather more information.
3. **Hint 3:** Use `systemctl cat <service>` to inspect the service configuration and identify the service responsible for the suspicious activity.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tulnp
   ```
   This command will display all listening ports and the associated processes.

2. **Identify the port used by the suspicious service:**
   From the output of the previous command, look for the port associated with the `bkd.service` process.

3. **Inspect the service configuration to confirm the port:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service unit file, which contains the configuration details, including the port number specified in the ExecStart command.

4. **Determine the network port associated with the suspicious activity:**
   From the service configuration, note the port number `8090`.

**Hidden Flag:**
8090

**Hints:**
1. **Hint 1:** Use `ss -tulnp` to list all listening ports and identify the port used by the suspicious service.
2. **Hint 2:** Use `systemctl cat <service>` to inspect the service configuration and confirm the port number.
3. **Hint 3:** Look for the port number specified in the ExecStart command of the service configuration.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the suspicious data collection service, identified previously, automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all systemd timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all systemd timers, including their associated services and schedules.

2. **Identify the timer responsible for the suspicious service:**
   From the output of the previous command, look for the timer associated with the `bkd.service`.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command will display the timer unit file, which contains the configuration details, including the schedule and the associated service.

4. **Determine the timer responsible for scheduling the suspicious activity:**
   From the timer configuration, note the timer name `lab-checkin.timer`.

**Hidden Flag:**
lab-checkin.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all systemd timers and identify the timer associated with the suspicious service.
2. **Hint 2:** Use `systemctl cat <timer>` to inspect the timer configuration and gather more information.
3. **Hint 3:** Look for the timer name and its associated service in the timer configuration.