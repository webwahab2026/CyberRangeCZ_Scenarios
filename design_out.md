### INFO_LEVEL
**Scenario Title:** UPSTYLE Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the UPSTYLE backdoor. The malware allows attackers to execute commands remotely and exfiltrate data. Your goal is to identify the malicious activities, understand the attack vector, and gather evidence for further analysis.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Analyze network communication for signs of command and control (C2) activity.
- Investigate file modifications and persistence mechanisms.
- Gather evidence of lateral movement and data exfiltration.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@target
   ```
2. List all services to identify the suspicious one:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Look for services with unusual names or descriptions. Focus on services that are running or enabled.
4. Check the status of the suspicious service to gather more information:
   ```bash
   systemctl status update.py.service
   ```
5. The hidden flag is the name of the suspicious service.

**Hidden Flag:**
update.py.service

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Look for services with unusual names or descriptions.

**Hint 3:**
Use `systemctl status <service>` to gather more information about the service.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@target
   ```
2. Check the status of the suspicious service to identify the port:
   ```bash
   systemctl status update.py.service
   ```
3. Look for the port number in the ExecStart command.
4. Verify the port is listening:
   ```bash
   ss -tulnp | grep <port>
   ```
5. The hidden flag is the port number.

**Hidden Flag:**
443

**Hint 1:**
Use `systemctl status update.py.service` to check the service status.

**Hint 2:**
Look for the port number in the ExecStart command.

**Hint 3:**
Use `ss -tulnp | grep <port>` to verify the port is listening.

### TRAINING_LEVEL 3
**Task Description:**
Investigate the compromised host to identify the component responsible for transferring files to another host. Unusual file synchronization activity has been detected between systems in the environment.

**Step-by-Step Solution:**
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@target
   ```
2. List all services to identify the suspicious one:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Look for services related to file transfer or synchronization.
4. Check the status of the suspicious service to gather more information:
   ```bash
   systemctl status payload-transfer.service
   ```
5. The hidden flag is the name of the service responsible for file transfer.

**Hidden Flag:**
payload-transfer.service

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Look for services related to file transfer or synchronization.

**Hint 3:**
Use `systemctl status <service>` to gather more information about the service.