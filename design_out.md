### INFO_LEVEL
**Scenario Title:** Investigating the SLOWPULSE Backdoor

**Scenario Description:**
You are an incident responder tasked with investigating a potential compromise involving the SLOWPULSE backdoor malware. This malware is known to exploit Pulse Secure zero-day vulnerabilities, establish persistence, perform lateral movement, and exfiltrate data. Your mission is to investigate the compromised host, identify the malicious activities, and gather evidence to understand the extent of the compromise.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Discover unauthorized file transfers and data exfiltration activities.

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
The service name is `bkd.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Filter for running services using `systemctl list-units --type=service --state=running`.

**Hint 3:**
Check the status of the suspicious service with `systemctl status bkd.service`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command displays the configuration file for the `bkd.service`.

2. **Inspect the ExecStart line:**
   The `ExecStart` line in the service configuration specifies the command launched by the service. Look for the port number as an argument in this line.

3. **Identify the port number:**
   The port number associated with the communication is `4444`.

**Hidden Flag:**
The C2 port number is `4444`.

**Hint 1:**
Use `systemctl cat bkd.service` to view the service configuration.

**Hint 2:**
Look for the `ExecStart` line in the configuration file to find the port number.

**Hint 3:**
The port number is specified as an argument in the `ExecStart` command.

### TRAINING_LEVEL 3
**Task Description:**
Investigate the compromised host to identify the component responsible for transferring files to another host. Unusual file synchronization activity has been detected between systems in the environment.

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
   systemctl status payload-transfer.service
   ```
   This command provides detailed information about the `payload-transfer.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `payload-transfer.service` is responsible for the unauthorized file transfers. The service name is `payload-transfer.service`.

**Hidden Flag:**
The service name is `payload-transfer.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Filter for running services using `systemctl list-units --type=service --state=running`.

**Hint 3:**
Check the status of the suspicious service with `systemctl status payload-transfer.service`.