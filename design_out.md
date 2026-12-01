### INFO_LEVEL
**Scenario Title:** Sednit Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised system that may be infected with the Sednit backdoor, specifically the Seduploader malware. Your goal is to identify and analyze the malicious activities, understand the extent of the compromise, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Analyze file transfer activities and lateral movement indicators.

### ACCESS_LEVEL
**Entry Host:**
- **Hostname:** target
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

**Network Topology:**
- **target (192.168.50.5)** - Compromised host
- **next-target (192.168.50.6)** - Potential lateral movement target
- **c2-server (192.168.40.5)** - Command and control server

### TRAINING_LEVEL
#### Task 1: Suspicious C2 Communication Discovery (Port)
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the network port associated with this suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bkd.service
   ```
   This command will provide details about the service, including the port it is listening on.

3. **Verify the port:**
   ```bash
   ss -tulnp
   ```
   This command will show all listening ports and the associated processes. Look for the port mentioned in the service status.

4. **Identify the port:**
   The port number is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. Check the status of the suspicious service using `systemctl status <service>` to find the port it is listening on.
3. Verify the port with `ss -tulnp` to see all listening ports and their associated processes.

#### Task 2: Persistence Discovery for Data Collection Service
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This command will provide details about the timer, including its schedule and the service it triggers.

3. **Identify the timer:**
   The timer name is `local-inventory.timer`.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers and look for any unfamiliar or suspicious timer names.
2. Check the status of the suspicious timer using `systemctl status <timer>` to find its schedule and the service it triggers.
3. The timer name is the hidden flag.

#### Task 3: Suspicious File Discovery
**Task Description:**
Investigation indicates that an unauthorized component is executing files on the compromised host. Identify the full path of the script responsible for collecting system information.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status local-inventory.service
   ```
   This command will provide details about the service, including the script it executes.

3. **Identify the script path:**
   The script path is `/usr/local/bin/local-inventory.sh`.

**Hidden Flag:**
/usr/local/bin/local-inventory.sh

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. Check the status of the suspicious service using `systemctl status <service>` to find the script it executes.
3. The script path is the hidden flag.