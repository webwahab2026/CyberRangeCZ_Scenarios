### INFO_LEVEL
**Scenario Title:** Linux/NyaDrop Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Linux/NyaDrop backdoor malware. Your goal is to identify and analyze the malicious activities, understand the infection vector, and gather evidence for further remediation.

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
   systemctl status nyadrop.service
   ```
   This command provides detailed information about the `nyadrop.service`, including its description, status, and the command it executes.

4. **Identify the suspicious service:**
   Based on the output from the previous commands, you can identify that `nyadrop.service` is the suspicious service responsible for the unusual network activity.

**Hidden Flag:**
The service name is `nyadrop.service`.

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
   systemctl cat nyadrop.service
   ```
   This command will display the configuration file for the `nyadrop.service`.

2. **Inspect the ExecStart line:**
   Look for the `ExecStart` line in the configuration file. It specifies the command launched by the service, which includes the port number as an argument.

3. **Identify the port number:**
   From the `ExecStart` line, you can see that the port number is `4444`.

**Hidden Flag:**
The C2 port number is `4444`.

**Hints:**
1. Use `systemctl cat <service>` to view the service configuration.
2. Look for the `ExecStart` line to find the port number.
3. The port number is specified as an argument in the `ExecStart` command.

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
   systemctl status payload-transfer.timer
   ```
   This command provides detailed information about the `payload-transfer.timer`, including its description, status, and the service it triggers.

4. **Identify the scheduling component:**
   Based on the output from the previous commands, you can identify that `payload-transfer.timer` is the system component responsible for scheduling the periodic execution of the suspicious data collection service.

**Hidden Flag:**
The timer name is `payload-transfer.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-unit-files --type=timer`.
3. Check the status of the suspicious timer with `systemctl status <timer>`.