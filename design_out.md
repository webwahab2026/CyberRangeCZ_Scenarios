### INFO_LEVEL
**Scenario Title:** Sofacy Fysbis Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Sofacy Fysbis backdoor. Your mission is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate lateral movement activities.
- Gather evidence for incident reporting.

### ACCESS_LEVEL
**Entry Host:**
- **Hostname:** target
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

**Network Topology:**
- **target (192.168.50.5)** - Compromised host
- **next-target (192.168.50.6)** - Potential lateral movement target
- **c2-server (192.168.40.5)** - Command and Control server

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Inspect the suspicious service:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This will show the service configuration file.

4. **Check the service status:**
   ```bash
   systemctl status systemkernelservicedefender.service
   ```
   This will provide details about the service, including its execution command and logs.

5. **Identify the service name:**
   The service name is `systemkernelservicedefender.service`.

**Hidden Flag:**
systemkernelservicedefender.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service with `systemctl cat <service>.service`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This will show the service configuration file.

2. **Identify the port in the ExecStart command:**
   Look for the port number in the `ExecStart` line. It should be something like `/usr/bin/ncat -lk 80 -c "cat /var/log/local-inventory/inventory.log"`.

3. **Verify the port with `ss` command:**
   ```bash
   ss -tulnp
   ```
   This will list all listening ports and the associated processes.

4. **Identify the port number:**
   The port number is `80`.

**Hidden Flag:**
80

**Hints:**
1. Use `systemctl cat <service>.service` to inspect the service configuration.
2. Look for the port number in the `ExecStart` command.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Unusual file synchronization activity has been detected between systems in the environment. Investigate the compromised host to identify the component responsible for transferring files to another host.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Inspect the suspicious service:**
   ```bash
   systemctl cat payload-transfer.service
   ```
   This will show the service configuration file.

4. **Check the service status:**
   ```bash
   systemctl status payload-transfer.service
   ```
   This will provide details about the service, including its execution command and logs.

5. **Identify the service name:**
   The service name is `payload-transfer.service`.

**Hidden Flag:**
payload-transfer.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service with `systemctl cat <service>.service`.