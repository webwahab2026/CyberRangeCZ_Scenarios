### INFO_LEVEL
**Scenario Title:** Linux Coinminer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU usage and network activity on a Linux host. Your task is to investigate the compromised system, identify the cryptominer malware, and determine how it operates. This scenario focuses on discovering the malware's behavior, communication methods, and persistence mechanisms.

**Learning Objectives:**
- Enumerate running services and processes to identify suspicious activity.
- Investigate network connections to determine communication with external servers.
- Analyze system configurations to uncover persistence mechanisms.
- Trace the malware's installation and lateral movement activities.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
- Familiarity with common cryptominer behaviors and investigation techniques.

---

### ACCESS_LEVEL
**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

**Additional Information:**
- The compromised host is `miner-host` with IP address `192.168.50.5`.
- You have sudo privileges on this host.
- The pool server is `pool-server` with IP address `192.168.40.5`.
- Another host, `second-host` with IP address `192.168.50.6`, is also part of the investigation.

---

### TRAINING_LEVEL
**Task 1: Suspicious Miner Service Discovery**

**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. List all running and inactive services using:
   ```bash
   systemctl list-units --type=service --all
   ```
2. Check the status of all services to identify any unusual or unfamiliar services:
   ```bash
   systemctl list-unit-files --type=service
   ```
3. Sort processes by CPU usage to identify the high-CPU consumption process:
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
4. Identify the service associated with the high-CPU consumption process. Look for services with unusual descriptions or startup behavior.
5. The hidden flag is the name of the suspicious service.

**Hidden Flag:**
sys-monitor.service

**Hint 1:**
Use `systemctl` commands to list all services and their statuses.

**Hint 2:**
Sort processes by CPU usage to identify the high-CPU consumption process.

**Hint 3:**
Look for services with unusual descriptions or startup behavior.

---

### TRAINING_LEVEL
**Task 2: Communication with the Pool Server Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Check the status of the suspicious service identified in Task 1:
   ```bash
   systemctl status sys-monitor.service
   ```
2. Inspect the service configuration to find the network port:
   ```bash
   systemctl cat sys-monitor.service
   ```
3. Look for the `ExecStart` line in the service configuration, which specifies the path to the script launched by the miner service.
4. Examine the script to find the port number used for communication:
   ```bash
   cat /usr/local/sbin/sys-monitor
   ```
5. The hidden flag is the port number used for communication.

**Hidden Flag:**
80

**Hint 1:**
Use `systemctl status` to check the status of the suspicious service.

**Hint 2:**
Inspect the service configuration using `systemctl cat`.

**Hint 3:**
Examine the script specified in the `ExecStart` line to find the port number.

---

### TRAINING_LEVEL
**Task 3: Persistence Discovery for Miner Service**

**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Check the status of the suspicious service to identify any related timers or cron jobs:
   ```bash
   systemctl status sys-monitor.service
   ```
2. Search for cron jobs that might be responsible for the persistence:
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
3. Examine the cron job file to confirm its role in maintaining the miner service:
   ```bash
   cat /etc/cron.d/sysupdate
   ```
4. The hidden flag is the path to the cron job file.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hint 1:**
Use `systemctl status` to check for related timers or cron jobs.

**Hint 2:**
Search for cron jobs using `grep -Rni`.

**Hint 3:**
Examine the cron job file to confirm its role in maintaining the miner service.

---