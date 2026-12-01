Based on the provided MISP event, security profile, topology, Ansible configuration, and training level examples, I will create a deployable scenario for the KYPO/CyberRangeCZ platform. The scenario will focus on investigating and responding to a cryptominer (XMRig) infection on a Linux system.

### INFO_LEVEL

**Scenario Title:** Cryptominer Infection Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a cryptominer infection on a Linux system. The malware, identified as XMRig, connects to a command and control (C2) server and performs cryptocurrency mining activities. Your goal is to investigate the infection, identify the malicious components, and contain the threat.

**Scenario Learning Objectives:**
- Enumerate running and inactive services to identify suspicious activities.
- Investigate network communication to determine the C2 server connection.
- Identify persistence mechanisms used by the malware.
- Investigate lateral movement activities.
- Determine the initial compromise vector.

### ACCESS_LEVEL

**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1

**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. Connect to the miner-host using SSH:
   ```
   ssh cyrano@miner-host
   ```
2. List all running and inactive services:
   ```
   systemctl list-units --type=service --all
   ```
3. Identify the suspicious service by looking for unfamiliar service names or high CPU usage:
   ```
   ps aux --sort=-%cpu | head -20
   ```
4. The suspicious service is named `qZB28SMvlS1byupesR2K9oJQ9MbM.service`.

**Hidden Flag:**
qZB28SMvlS1byupesR2K9oJQ9MbM.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Use `ps aux --sort=-%cpu | head -20` to identify the high CPU usage process.
3. Look for unfamiliar service names or misspellings of legitimate services.

### TRAINING_LEVEL 2

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Check the status of the suspicious service identified in the previous task:
   ```
   systemctl status qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
2. Inspect the service configuration to find the network port:
   ```
   systemctl cat qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
3. The network port used for communication is `3333`.

**Hidden Flag:**
3333

**Hints:**
1. Use `systemctl status <service>` to check the status of the service.
2. Use `systemctl cat <service>` to inspect the service configuration.
3. Look for the `ExecStart` parameter in the service configuration.

### TRAINING_LEVEL 3

**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Check the status of the suspicious service identified in the previous tasks:
   ```
   systemctl status qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
2. Look for any related timers or cron jobs that might be responsible for the persistence:
   ```
   systemctl list-timers --all
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
3. The cron job responsible for the persistence is located at `/etc/cron.d/sysupdate`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. Use `systemctl status <service>` to check the status of the service.
2. Use `systemctl list-timers --all` to list all timers.
3. Use `grep -Rni . /etc/cron.d/ 2>/dev/null` to search for cron jobs.

This scenario provides a logical progression of tasks that build upon each other, allowing the trainee to investigate the cryptominer infection step by step. Each task is designed to be solvable at the Intermediate difficulty level and is aligned with the provided MISP event, security profile, topology, and Ansible configuration.