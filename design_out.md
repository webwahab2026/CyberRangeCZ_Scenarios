### INFO_LEVEL
**Scenario Title:** ELF_IMEIJ Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that has been infected with the ELF_IMEIJ.A backdoor malware. This malware is known to exploit vulnerabilities in AVTech surveillance devices, execute command injections, and establish command and control (C2) communication. Your goal is to identify and analyze the malicious activities, understand the malware's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Analyze file transfer activities and lateral movement indicators.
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
   This command will display all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Check service details:**
   ```bash
   systemctl status Arm1.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The service named `Arm1.service` appears to be suspicious due to its unusual name and description.

**Hidden Flag:**
The hidden flag is the name of the suspicious service: `Arm1.service`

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
   systemctl cat Arm1.service
   ```
   This command displays the configuration file of the service, which includes the port number.

2. **Inspect the ExecStart command:**
   Look for the `ExecStart` line in the service configuration. It specifies the command launched by the service with a port number as an argument.

3. **Identify the port number:**
   The port number is specified in the `ExecStart` command as an argument to `ncat`.

**Hidden Flag:**
The hidden flag is the C2 port number: `8080`

**Hints:**
1. Use `systemctl cat <service>` to view the service configuration.
2. Look for the `ExecStart` line to find the port number.
3. The port number is specified as an argument to `ncat`.

### TRAINING_LEVEL 3
**Task Description:**
Investigate the compromised host to identify the component responsible for transferring files to another host. Unusual file synchronization activity has been detected between systems in the environment.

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

3. **Check service details:**
   ```bash
   systemctl status payload-transfer.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The service named `payload-transfer.service` appears to be suspicious due to its unusual name and description.

**Hidden Flag:**
The hidden flag is the name of the suspicious service: `payload-transfer.service`

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.