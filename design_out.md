### INFO_LEVEL
**Scenario Title:** TeamTNT Hildegard Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Kubernetes cluster targeted by the TeamTNT Hildegard backdoor. The malware is known to spread over containers, launch cryptojacking operations, and use IRC channels for command and control (C2). Your mission is to identify and analyze the malicious activities on the compromised hosts.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate periodic systemd services and timers.
- Discover unauthorized file transfers and data exfiltration.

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
2. List all services, including inactive ones:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Look for unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that are not part of the standard system services.
4. Identify the suspicious service. In this case, the service name is `monerodaemon.service`.

**Hidden Flag:** monerodaemon.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. The suspicious service is related to the malware's C2 communication.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@target
   ```
2. Inspect the suspicious service identified in the previous task:
   ```bash
   systemctl cat monerodaemon.service
   ```
3. Look for the `ExecStart` line in the service definition. This line specifies the command launched by the service, which includes the port number as an argument.
4. The port number is `4444`.

**Hidden Flag:** 4444

**Hints:**
1. Use `systemctl cat <service>` to inspect the service definition.
2. Look for the `ExecStart` line to find the port number.
3. The port number is specified as an argument in the `ExecStart` command.

### TRAINING_LEVEL 3
**Task Description:**
Unusual file synchronization activity has been detected between systems in the environment. Investigate the compromised host to identify the component responsible for transferring files to another host.

**Step-by-Step Solution:**
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@target
   ```
2. List all services, including inactive ones:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Look for services related to file transfer or synchronization. Pay attention to services with unusual names or those that are not part of the standard system services.
4. Identify the suspicious service. In this case, the service name is `payload-transfer.service`.

**Hidden Flag:** payload-transfer.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services related to file transfer or synchronization.
3. The suspicious service is related to the malware's lateral movement.