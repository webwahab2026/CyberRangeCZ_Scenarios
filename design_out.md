### INFO_LEVEL
**Scenario Title:** Umbreon Linux Rootkit Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Umbreon Linux Rootkit. This rootkit is designed to hide its presence, manipulate system processes, and establish command and control (C2) communication. Your goal is to identify and analyze the rootkit's activities, including its persistence mechanisms, communication channels, and any lateral movement attempts.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze persistence mechanisms used by the rootkit.
- Investigate lateral movement attempts and unauthorized file transfers.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** The user has sudo privileges.

### TRAINING_LEVEL
**Task 1: Suspicious C2 Beaconing Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends beacon to the attacker.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status espeon-shell.service
   ```
   This command provides detailed information about the service, including its description, execution command, and status.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat espeon-shell.service
   ```
   This command displays the service unit file, which contains the service definition and execution details.

4. **Identify the suspicious service:**
   The service responsible for the suspicious activity is `espeon-shell.service`.

**Hidden Flag:**
espeon-shell.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. Check the status of the suspicious service using `systemctl status <service-name>` to gather more information.
3. Inspect the service configuration with `systemctl cat <service-name>` to understand its execution details.

---

**Task 2: Communication with the Attacker Host Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat espeon-shell.service
   ```
   This command displays the service unit file, which contains the service definition and execution details.

2. **Examine the beacon script:**
   ```bash
   cat /home/cyrano/.kit_beacon.sh
   ```
   This script contains the port number used for communication with the attacker host.

3. **Identify the communication port:**
   The port number used for communication is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. Use `systemctl cat <service-name>` to inspect the service configuration and identify the beacon script.
2. Examine the beacon script with `cat <script-path>` to find the port number used for communication.
3. Look for the `PORT` variable in the beacon script to determine the communication port.

---

**Task 3: Persistence Discovery for Beacon Service**

**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the service status:**
   ```bash
   systemctl status espeon-shell.service
   ```
   This command provides information about the service, including its enabled status and restart behavior.

2. **Inspect the cron jobs:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command searches for cron jobs that might be responsible for restarting the service.

3. **Examine the cron job file:**
   ```bash
   cat /etc/cron.d/dbus-cleanup
   ```
   This file contains the cron job responsible for ensuring the beacon service is running.

4. **Identify the persistence mechanism:**
   The cron job file `/etc/cron.d/dbus-cleanup` is responsible for the persistence of the beacon service.

**Hidden Flag:**
/etc/cron.d/dbus-cleanup

**Hints:**
1. Use `systemctl status <service-name>` to check the service status and look for restart behavior.
2. Search for cron jobs with `grep -Rni . /etc/cron.d/ 2>/dev/null` to identify any suspicious cron jobs.
3. Examine the cron job file with `cat <cron-job-path>` to understand its purpose and behavior.