### INFO_LEVEL
**Scenario Title:** Sandworm Intrusion Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a suspected Sandworm intrusion involving the P.A.S. Webshell. Your goal is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate file transfer activities and persistence mechanisms.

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

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

4. **Check the service details:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step. This command provides detailed information about the service, including its description, status, and the command it executes.

5. **Identify the suspicious service:**
   Based on the information gathered, identify the service responsible for the suspicious activity. The hidden flag is the name of this service.

**Hidden Flag:**
The hidden flag is the name of the suspicious service. For example, if the suspicious service is named `bkd.service`, the hidden flag would be `bkd.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services, including inactive ones.

**Hint 2:**
Filter the list to show only running services using `systemctl list-units --type=service --state=running`.

**Hint 3:**
Inspect the details of the suspicious service using `systemctl status <service_name>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the suspicious service:**
   From the previous task, you have identified the suspicious service. Let's assume it is named `bkd.service`.

2. **Check the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command displays the configuration file of the service, which includes the `ExecStart` command that launches the service.

3. **Analyze the `ExecStart` command:**
   Look for the port number specified in the `ExecStart` command. The port number is typically provided as an argument to the command.

4. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners, including the port number, protocol, and associated process. Look for the port number identified in the previous step.

5. **Determine the communication port:**
   Based on the information gathered, identify the network port associated with the suspicious communication. The hidden flag is the port number.

**Hidden Flag:**
The hidden flag is the network port number. For example, if the port number is `4444`, the hidden flag would be `4444`.

**Hint 1:**
Use `systemctl cat <service_name>` to view the service configuration file.

**Hint 2:**
Look for the port number specified in the `ExecStart` command within the service configuration.

**Hint 3:**
Verify the port number with network listeners using `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigate the compromised host to identify the component responsible for transferring files to another host. Unusual file synchronization activity has been detected between systems in the environment.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones.

2. **Identify the suspicious service:**
   Look for any unfamiliar or suspicious service names related to file transfer activities. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

3. **Inspect the suspicious service:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step. This command provides detailed information about the service, including its description, status, and the command it executes.

4. **Check the service details:**
   ```bash
   systemctl cat <service_name>
   ```
   This command displays the configuration file of the service, which includes the `ExecStart` command that launches the service.

5. **Analyze the `ExecStart` command:**
   Look for the command or script responsible for the file transfer activity. The hidden flag is the name of the service responsible for the file transfer.

**Hidden Flag:**
The hidden flag is the name of the service responsible for the file transfer. For example, if the service is named `payload-transfer.service`, the hidden flag would be `payload-transfer.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services, including inactive ones.

**Hint 2:**
Inspect the details of the suspicious service using `systemctl status <service_name>`.

**Hint 3:**
View the service configuration file using `systemctl cat <service_name>` to identify the command or script responsible for the file transfer.