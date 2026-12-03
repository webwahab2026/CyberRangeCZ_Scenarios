### Scenario: Sofacy Fysbis Backdoor Investigation

#### INFO_LEVEL
The Sofacy group, also known as APT29, has been identified as using a Linux trojan/backdoor named Fysbis. This malware is modular and includes both 32-bit and 64-bit versions of Executable and Linking Format (ELF) binaries. Fysbis can install itself on a victim system with or without root privileges and uses a rolling double-XOR algorithm to construct malware installation paths, filenames, and descriptions for a Linux root account.

Your task is to investigate a compromised host to identify and mitigate the presence of the Fysbis backdoor. The investigation will involve discovering suspicious services, analyzing their behavior, and understanding the lateral movement capabilities of the malware.

#### ACCESS_LEVEL
- **Entry Host:** target
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

#### TRAINING_LEVEL 1
**Task Description**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution**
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
   systemctl cat systemkernelservicedefender.service
   ```
   This command will display the configuration details of the suspicious service.

4. **Analyze the service configuration:**
   Look for unusual descriptions, paths, or commands in the service configuration. The service name `systemkernelservicedefender.service` is suspicious and indicates potential malware activity.

**Hidden Flag**
systemkernelservicedefender.service

**Hints**
1. **List all services:**
   Use `systemctl list-units --type=service --all` to see all services, including inactive ones.

2. **Filter for running services:**
   Use `systemctl list-units --type=service --state=running` to identify active services.

3. **Check service details:**
   Use `systemctl cat <service>` to inspect the configuration of a suspicious service.

#### TRAINING_LEVEL 2
**Task Description**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution**
1. **Check the service configuration:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This will show you the configuration details of the service.

2. **Identify the port in the ExecStart command:**
   Look for the port number specified in the `ExecStart` command. The port number is `80`.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command will list all network listeners and confirm the port in use.

**Hidden Flag**
80

**Hints**
1. **Check the service configuration:**
   Use `systemctl cat <service>` to inspect the configuration and find the port number.

2. **Verify the port with network listeners:**
   Use `ss -tulnp` to confirm the port in use.

3. **Look for the port in the ExecStart command:**
   The port number is specified in the `ExecStart` command of the service configuration.

#### TRAINING_LEVEL 3
**Task Description**
Unusual file synchronization activity has been detected between systems in the environment. Investigate the compromised host to identify the component responsible for transferring files to another host.

**Step-by-Step Solution**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This will help you identify all services, including those related to file synchronization.

2. **Check the service details:**
   ```bash
   systemctl cat payload-transfer.service
   ```
   This command will display the configuration details of the suspicious service.

3. **Analyze the service configuration:**
   Look for commands and paths related to file synchronization. The service `payload-transfer.service` is responsible for transferring files to `next-target`.

4. **Verify the service with network connections:**
   ```bash
   ss -tnp
   ```
   This command will list all network connections and confirm the service's activity.

**Hidden Flag**
payload-transfer.service

**Hints**
1. **List all services:**
   Use `systemctl list-units --type=service --all` to see all services.

2. **Check the service details:**
   Use `systemctl cat <service>` to inspect the configuration of a suspicious service.

3. **Verify the service with network connections:**
   Use `ss -tnp` to confirm the service's activity.