### INFO_LEVEL
**Scenario Title:** BiBi-Linux Wiper Incident Response

**Scenario Description:**
A destructive wiper malware named "BiBi-Linux Wiper" has been detected on the corporate network. This malware appends the Israeli Prime Minister's nickname 'Bibi' to the extension of every destroyed file. The malware does not have a ransom note or command-and-control (C2) servers, indicating its sole purpose is data destruction. Your task is to investigate the incident, identify the affected systems, and determine the extent of the damage.

**Learning Objectives:**
- Investigate the presence of the BiBi-Linux Wiper malware on the workstation.
- Identify the affected files and the extent of data destruction.
- Determine the communication channels used by the malware.
- Analyze the persistence mechanisms employed by the malware.

**Scenario Complexity:**
- Difficulty Level: Intermediate
- Cybersecurity Approach: Defence-oriented
- Scenario Type: Exercise

### ACCESS_LEVEL
**Access Information:**
- **Entry Host:** workstation
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH
- **Target Hosts:** file-server
- **Privilege Boundaries:** The trainee has sudo privileges on the workstation and can access the file-server via SSH.

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that enumerated, zeroed, and renamed the company files on the workstation.

**Step-by-Step Solution:**
1. **List all running and inactive services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including those that are running, inactive, and failed.

2. **Identify the suspicious service:**
   Look for services with unusual names or descriptions. Pay particular attention to services that might be related to disk maintenance or storage cleanup.

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status disk-maintenance.service
   ```
   This command will provide detailed information about the service, including its execution history and logs.

4. **Inspect the service configuration:**
   ```bash
   systemctl cat disk-maintenance.service
   ```
   This command will display the service unit file, which contains the path to the executable and other configuration details.

5. **Examine the executable:**
   ```bash
   cat /usr/local/sbin/disk-maintenance
   ```
   This command will show the contents of the executable script, revealing its functionality and the extent of the damage it has caused.

6. **Identify the hidden flag:**
   The hidden flag is the name of the suspicious service. From the service configuration and executable, you can determine that the service name is `disk-maintenance.service`.

**Hidden Flag:**
disk-maintenance.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any that seem unusual or related to disk maintenance.
2. **Hint 2:** Check the status of the suspicious service using `systemctl status <service>` to gather more information about its execution and logs.
3. **Hint 3:** Inspect the service configuration with `systemctl cat <service>` to find the path to the executable and other configuration details.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports and processes:**
   ```bash
   ss -tulnp
   ```
   This command will display all listening ports and the processes associated with them.

2. **Identify the suspicious port:**
   Look for ports that are listening and associated with the suspicious service identified in the previous task. Pay particular attention to ports that are not part of standard services.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat disk-maintenance.service
   ```
   This command will display the service unit file, which contains the path to the executable and other configuration details.

4. **Examine the executable script:**
   ```bash
   cat /usr/local/sbin/disk-maintenance
   ```
   This command will show the contents of the executable script, revealing the port number used for communication with the external system.

5. **Identify the hidden flag:**
   The hidden flag is the port number used for communication. From the executable script, you can determine that the port number is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. **Hint 1:** Use `ss -tulnp` to list all listening ports and processes, and look for any that seem unusual or related to the suspicious service.
2. **Hint 2:** Inspect the service configuration with `systemctl cat <service>` to find the path to the executable and other configuration details.
3. **Hint 3:** Examine the executable script with `cat <script>` to reveal the port number used for communication with the external system.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the disk-maintenance service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including those that are active and inactive.

2. **Identify the suspicious timer:**
   Look for timers that are related to the disk-maintenance service. Pay particular attention to timers that might be responsible for recurring execution of the service.

3. **Check the status of the suspicious timer:**
   ```bash
   systemctl status disk-maintenance.timer
   ```
   This command will provide detailed information about the timer, including its execution history and logs.

4. **Inspect the timer configuration:**
   ```bash
   systemctl cat disk-maintenance.timer
   ```
   This command will display the timer unit file, which contains the configuration details for the timer.

5. **Identify the hidden flag:**
   The hidden flag is the name of the suspicious timer. From the timer configuration, you can determine that the timer name is `disk-maintenance.timer`.

**Hidden Flag:**
disk-maintenance.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any that seem unusual or related to the disk-maintenance service.
2. **Hint 2:** Check the status of the suspicious timer using `systemctl status <timer>` to gather more information about its execution and logs.
3. **Hint 3:** Inspect the timer configuration with `systemctl cat <timer>` to find the configuration details for the timer.