### INFO_LEVEL
**Scenario Title:** BiBi-Linux Wiper Incident Response

**Scenario Description:**
You are part of the incident response team at a company that has detected suspicious activity on its internal systems. The BiBi-Linux Wiper malware has been identified as the cause of data destruction on the workstation and file-server. Your task is to investigate the incident, understand the malware's behavior, and gather evidence to support your findings.

**Learning Objectives:**
- Investigate the presence of the BiBi-Linux Wiper malware.
- Identify the communication port used by the malware.
- Determine the persistence mechanism used by the malware.
- Understand the lateral movement and file synchronization activities.
- Trace the initial compromise of the system.

**Scenario Complexity:**
Intermediate

**Scenario Type:**
Exercise

**Scenario Duration:**
60 minutes

---

### ACCESS_LEVEL
**Entry Host:**
- Hostname: workstation
- IP Address: 192.168.50.5
- Username: cyrano
- Password: cyrano

**Access Method:**
SSH

**Access Instructions:**
1. Open a terminal on your local machine.
2. Use the following command to access the workstation:
   ```
   ssh cyrano@192.168.50.5
   ```
3. Enter the password when prompted.

**Privilege Boundaries:**
- You have sudo privileges on the workstation.
- You can access the file-server using SSH with the same credentials.

**Network Topology:**
- The workstation is connected to the corp-switch network (192.168.50.0/24).
- The file-server is also connected to the corp-switch network (192.168.50.6).
- The attacker machine is connected to the attacker-switch network (192.168.40.0/24).

---

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that enumerated, zeroed, and renamed the company files on the workstation.

**Step-by-Step Solution:**
1. List all services on the workstation:
   ```
   systemctl list-units --type=service --all
   ```
2. Identify the suspicious service by looking for unfamiliar service names or misspellings of legitimate services. Pay attention to services with unusual descriptions or startup behavior.
3. Check the status of the suspicious service:
   ```
   systemctl status disk-maintenance.service
   ```
4. The service responsible for the suspicious activity is `disk-maintenance.service`.

**Hidden Flag:**
disk-maintenance.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services on the workstation.
2. Look for services with unusual names or descriptions that might indicate malicious activity.
3. Check the status of the suspicious service using `systemctl status <service>`.

---

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Inspect the configuration of the suspicious service:
   ```
   systemctl cat disk-maintenance.service
   ```
2. Look for the `ExecStart` line in the service configuration, which specifies the path to the script launched by the service.
3. Examine the script to find the port number used for communication:
   ```
   cat /usr/local/sbin/disk-maintenance
   ```
4. The port number used for communication is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. Use `systemctl cat <service>` to inspect the configuration of the suspicious service.
2. Look for the `ExecStart` line in the service configuration to find the path to the script.
3. Examine the script to find the port number used for communication.

---

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the disk-maintenance service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. List all timers on the workstation:
   ```
   systemctl list-timers --all
   ```
2. Identify the timer associated with the disk-maintenance service by looking for timers with similar names or descriptions.
3. Check the status of the timer:
   ```
   systemctl status disk-maintenance.timer
   ```
4. The timer responsible for the persistence of the disk-maintenance service is `disk-maintenance.timer`.

**Hidden Flag:**
disk-maintenance.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers on the workstation.
2. Look for timers with names or descriptions that are associated with the disk-maintenance service.
3. Check the status of the timer using `systemctl status <timer>`.