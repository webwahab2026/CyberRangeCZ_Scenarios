### INFO_LEVEL
**Scenario Title:** ELF_IMEIJ Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the ELF_IMEIJ.A backdoor. This malware is known to exploit vulnerabilities in AVTech devices, execute command injection, download malicious files, gather system information, initiate DDoS attacks, and terminate itself. Your mission is to identify and analyze the malicious activities, understand the malware's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Analyze file transfer activities and lateral movement indicators.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
#### Task 1: Suspicious C2 Service Discovery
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
   systemctl cat Arm1.service
   ```
   This will show the service configuration file, which includes the ExecStart command.

4. **Identify the service name:**
   The service name is `Arm1.service`.

**Hidden Flag:**
Arm1.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service configuration with `systemctl cat <service>`.

#### Task 2: C2 Communication Discovery (Port)
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat Arm1.service
   ```
   Look for the ExecStart command, which specifies the port number.

2. **Verify the port with `ss` command:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and associated processes.

3. **Identify the C2 port number:**
   The port number is `8080`.

**Hidden Flag:**
8080

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the ExecStart command to find the port number.
3. Verify the port with `ss -tulnp`.

#### Task 3: Persistence Discovery for Data Collection Service
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   Look for any unfamiliar or suspicious timer names.

3. **Inspect the suspicious timer:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This will show the timer configuration file, which includes the OnUnitActiveSec interval.

4. **Identify the timer name:**
   The timer name is `local-inventory.timer`.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-unit-files --type=timer`.
3. Inspect the suspicious timer configuration with `systemctl cat <timer>`.