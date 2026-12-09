### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the BRICKSTORM backdoor. This malware uses advanced techniques to evade detection, including SOCKS proxying, multi-layered web service communication, and varied command execution. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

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

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat updatemgr.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

2. **Identify the port number:**
   The ExecStart command in the service configuration will show the port number being used. For example:
   ```bash
   ExecStart=/bin/sh -c '/usr/bin/ncat -lk 443 -c "cat /var/log/local-inventory/inventory.log" >> /var/log/lab-checkin.log 2>&1'
   ```
   The port number is `443`.

**Hidden Flag:**
443

**Hints:**
1. Use `systemctl cat <service>` to inspect the suspicious service configuration.
2. Look for the ExecStart command in the service configuration file.
3. The port number is specified as an argument to the ncat command.

### TRAINING_LEVEL
**Task Description:**
Unusual file synchronization activity has been detected between systems in the environment. Investigate the compromised host to identify the component responsible for transferring files to another host.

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
   systemctl cat payload-transfer.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

4. **Identify the service name:**
   The service name is `payload-transfer.service`.

**Hidden Flag:**
payload-transfer.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter the list to show only running services with `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service configuration with `systemctl cat <service>`.