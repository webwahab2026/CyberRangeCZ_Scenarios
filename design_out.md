### INFO_LEVEL
**Scenario Title:** Tsunami/Kaiten Backdoor Investigation

**Scenario Description:**
Security monitoring has detected unusual network activity on the target system, potentially indicating a compromise by the Tsunami/Kaiten backdoor malware. Your task is to investigate the compromised host, identify the malicious activities, and gather evidence to understand the extent of the compromise.

**Learning Objectives:**
- Enumerate running services to identify suspicious activities.
- Investigate network communication to discover unauthorized connections.
- Analyze systemd services and timers to uncover persistence mechanisms.
- Identify and analyze suspicious files and scripts.
- Investigate lateral movement activities.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
- Familiarity with systemd services and timers.
- Understanding of network communication and security monitoring.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Suspicious C2 Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones.

2. **Filter running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command filters the list to show only running services.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

4. **Identify the suspicious service:**
   Based on the list, identify the service that stands out as suspicious. This service is likely the one responsible for the unauthorized communication.

**Hidden Flag:**
The hidden flag is the name of the suspicious service. For example, if the suspicious service is named `lab-checkin.service`, the hidden flag would be `lab-checkin.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services, including inactive ones.

**Hint 2:**
Filter the list to show only running services using `systemctl list-units --type=service --state=running`.

**Hint 3:**
Look for any unfamiliar or suspicious service names, especially those with unusual descriptions.

---

**Task 2: C2 Communication Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat lab-checkin.service
   ```
   This command displays the configuration of the suspicious service.

2. **Check the service status:**
   ```bash
   systemctl status lab-checkin.service
   ```
   This command provides information about the service, including its execution command.

3. **Identify the port:**
   Look for the port number in the `ExecStart` line of the service configuration. The port number is the argument passed to the `ncat` command.

**Hidden Flag:**
The hidden flag is the port number used by the suspicious service. For example, if the port number is `4444`, the hidden flag would be `4444`.

**Hint 1:**
Use `systemctl cat lab-checkin.service` to inspect the configuration of the suspicious service.

**Hint 2:**
Check the service status using `systemctl status lab-checkin.service` to find the execution command.

**Hint 3:**
Look for the port number in the `ExecStart` line of the service configuration.

---

**Task 3: Suspicious File Discovery**

**Task Description:**
Investigation indicates that an unauthorized component is executing files on the compromised host. Identify the full path of the script responsible for collecting system information.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat lab-checkin.service
   ```
   This command displays the configuration of the suspicious service.

2. **Identify the script path:**
   Look for the script path in the `ExecStart` line of the service configuration. The script path is the argument passed to the `ncat` command.

3. **Verify the script:**
   ```bash
   ls -lah /usr/local/bin/lab-checkin.sh
   ```
   This command verifies the existence and permissions of the script.

**Hidden Flag:**
The hidden flag is the full path of the script responsible for collecting system information. For example, if the script path is `/usr/local/bin/lab-checkin.sh`, the hidden flag would be `/usr/local/bin/lab-checkin.sh`.

**Hint 1:**
Use `systemctl cat lab-checkin.service` to inspect the configuration of the suspicious service.

**Hint 2:**
Identify the script path in the `ExecStart` line of the service configuration.

**Hint 3:**
Verify the script using `ls -lah /usr/local/bin/lab-checkin.sh`.