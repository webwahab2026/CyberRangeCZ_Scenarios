### Scenario: Sofacy Backdoor Investigation

#### INFO_LEVEL
The Sofacy group, also known as APT29, is a sophisticated cyber espionage group believed to be operating out of Russia. They are known for targeting government agencies, diplomatic organizations, and research institutions. One of their tools is the Fysbis malware, a modular Linux backdoor that can install itself with or without root privileges. It includes both 32-bit and 64-bit versions of ELF binaries and is capable of command and control (C2) communication.

In this scenario, you will investigate a compromised Linux host that appears to be infected with the Fysbis backdoor. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further incident response actions.

#### ACCESS_LEVEL
You have SSH access to the compromised host `target` with the following credentials:
- Username: cyrano
- Password: cyrano

You can use standard Linux commands and tools to investigate the system. Ensure you document your findings and preserve evidence for further analysis.

#### TRAINING_LEVEL 1
**Task Description**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution**
1. **List all services**: Use the following command to list all services on the system:
   ```bash
   systemctl list-units --type=service --all
   ```
   This will display a list of all services, including their status (active, inactive, etc.).

2. **Filter running services**: To narrow down the list to running services, use:
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any services that appear suspicious or unfamiliar.

3. **Inspect service details**: For any suspicious service, use the following command to get more details:
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service. Look for unusual descriptions, paths, or configurations.

4. **Check network listeners**: Use the following command to list all network listeners:
   ```bash
   ss -tulnp
   ```
   This will show you which ports are being listened on and the associated processes.

5. **Identify the suspicious service**: Based on the information gathered, identify the service responsible for the suspicious activity. The hidden flag is the name of this service.

**Hidden Flag**
systemkernelservicedefender.service

**Hints**
1. **List all services**: Start by listing all services to get an overview of what is running on the system.
   ```bash
   systemctl list-units --type=service --all
   ```
2. **Filter running services**: Narrow down the list to running services to focus your investigation.
   ```bash
   systemctl list-units --type=service --state=running
   ```
3. **Inspect service details**: For any suspicious service, use the following command to get more details.
   ```bash
   systemctl cat <service_name>
   ```

#### TRAINING_LEVEL 2
**Task Description**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution**
1. **Identify the suspicious service**: From the previous task, you identified the suspicious service as `systemkernelservicedefender.service`.

2. **Inspect the service configuration**: Use the following command to inspect the service configuration:
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   Look for the `ExecStart` line, which specifies the command launched by the service. The port number is typically specified as an argument to this command.

3. **Check network listeners**: Use the following command to list all network listeners:
   ```bash
   ss -tulnp
   ```
   This will show you which ports are being listened on and the associated processes. Look for the port associated with the suspicious service.

4. **Determine the port number**: Based on the information gathered, determine the network port associated with the suspicious service. The hidden flag is the port number.

**Hidden Flag**
80

**Hints**
1. **Inspect the service configuration**: Use the following command to inspect the service configuration and look for the port number.
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
2. **Check network listeners**: Use the following command to list all network listeners and identify the port associated with the suspicious service.
   ```bash
   ss -tulnp
   ```
3. **Determine the port number**: Based on the information gathered, determine the network port associated with the suspicious service.

#### TRAINING_LEVEL 3
**Task Description**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution**
1. **List all services**: Use the following command to list all services on the system:
   ```bash
   systemctl list-units --type=service --all
   ```
   This will display a list of all services, including their status (active, inactive, etc.).

2. **Filter running services**: To narrow down the list to running services, use:
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any services that appear suspicious or unfamiliar.

3. **Inspect service details**: For any suspicious service, use the following command to get more details:
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service. Look for unusual descriptions, paths, or configurations.

4. **Check logs**: Use the following command to check the logs of the suspicious service:
   ```bash
   journalctl -u <service_name>
   ```
   Look for any entries that indicate system information collection.

5. **Identify the suspicious service**: Based on the information gathered, identify the service responsible for the suspicious activity. The hidden flag is the name of this service.

**Hidden Flag**
local-inventory.service

**Hints**
1. **List all services**: Start by listing all services to get an overview of what is running on the system.
   ```bash
   systemctl list-units --type=service --all
   ```
2. **Filter running services**: Narrow down the list to running services to focus your investigation.
   ```bash
   systemctl list-units --type=service --state=running
   ```
3. **Inspect service details**: For any suspicious service, use the following command to get more details.
   ```bash
   systemctl cat <service_name>
   ```