### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the BRICKSTORM backdoor. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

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
   This will help you identify services that are currently active.

3. **Check service details:**
   ```bash
   systemctl status vmware-sphere.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   Based on the output from the previous commands, you should notice a service named `vmware-sphere.service`. This service is unusual and likely responsible for the suspicious activity.

**Hidden Flag:**
The service name is `vmware-sphere.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat vmware-sphere.service
   ```
   This command will display the service configuration file, which includes the port number used for communication.

2. **Inspect the ExecStart line:**
   Look for the `ExecStart` line in the service configuration. It should contain the port number used by the service.

3. **Verify the port with network tools:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and associated processes, confirming the port number identified in the service configuration.

**Hidden Flag:**
The C2 port number is `8090`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line to find the port number.
3. Verify the port with `ss -tulnp`.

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
   This will help you identify services that are currently active.

3. **Check service details:**
   ```bash
   systemctl status payload-transfer.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   Based on the output from the previous commands, you should notice a service named `payload-transfer.service`. This service is unusual and likely responsible for the suspicious file transfer activity.

**Hidden Flag:**
The service name is `payload-transfer.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.