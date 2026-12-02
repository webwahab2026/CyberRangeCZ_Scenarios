### INFO_LEVEL
**Scenario Title:** Umbreon Rootkit Investigation

**Scenario Description:**
Security monitoring has detected unusual activity on the victim host, potentially indicating the presence of the Umbreon rootkit. Your task is to investigate the compromised system, identify the rootkit's behavior, and determine how it maintains persistence and communicates with the attacker. The Umbreon rootkit is known to target Linux systems, manipulate system processes, and hide its presence.

**Learning Objectives:**
- Enumerate and analyze running services to identify suspicious activities.
- Investigate systemd services and timers to uncover persistence mechanisms.
- Analyze network connections and service configurations to determine communication endpoints.
- Identify hidden privileged user accounts created by the attacker.
- Trace the initial compromise by examining user activity logs and system artifacts.

**Difficulty Level:** Intermediate

**Cybersecurity Approach:** Defence-oriented

**Scenario Type:** Exercise

### ACCESS_LEVEL
**Entry Host:** victim (IP: 192.168.50.5)
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** The user has sudo privileges.

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends beacons to the attacker.

**Step-by-Step Solution:**
1. **List all running and inactive services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including those that are inactive or failed.

2. **Identify suspicious services:**
   Look for services with unusual names or descriptions. Pay particular attention to services that might be misspellings of legitimate services or have unfamiliar descriptions.

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status strace.so.service
   ```
   This command will provide detailed information about the service, including its execution command and logs.

4. **Inspect the service configuration:**
   ```bash
   systemctl cat strace.so.service
   ```
   This command will display the service unit file, which contains the path to the script launched by the service.

5. **Examine the script to confirm its role in beaconing:**
   ```bash
   cat /home/cyrano/.kit_beacon.sh
   ```
   This script contains the logic for sending beacons to the attacker.

6. **Identify the service name responsible for the suspicious activity:**
   The service name is `strace.so.service`.

**Hidden Flag:**
strace.so.service

**Hints:**
1. **List all services:**
   Use `systemctl list-units --type=service --all` to enumerate all services on the system.

2. **Check service status:**
   Use `systemctl status <service>` to inspect the details of a suspicious service. Look for services with unusual names or descriptions.

3. **Inspect service configuration:**
   Use `systemctl cat <service>` to view the service unit file. Pay attention to the `ExecStart` line, which specifies the script launched by the service.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the suspicious service:**
   From the previous task, we identified the service `strace.so.service` as suspicious.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat strace.so.service
   ```
   This command will display the service unit file, which contains the path to the script launched by the service.

3. **Examine the script to find the port number:**
   ```bash
   cat /home/cyrano/.kit_beacon.sh
   ```
   The script contains the logic for sending beacons to the attacker. Look for the `PORT` variable, which specifies the network port used for communication.

4. **Determine the network port:**
   The port number used for communication is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. **Inspect service configuration:**
   Use `systemctl cat <service>` to view the service unit file. Pay attention to the `ExecStart` line, which specifies the script launched by the service.

2. **Examine the script:**
   Use `cat <script>` to view the contents of the script. Look for the `PORT` variable, which specifies the network port used for communication.

3. **Check network connections:**
   Use `ss -tulnp` to list all network connections and identify the port used by the suspicious service.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the status of the suspicious service:**
   ```bash
   systemctl status strace.so.service
   ```
   This command will provide detailed information about the service, including its execution command and logs.

2. **Identify the persistence mechanism:**
   Look for cron jobs or systemd timers that ensure the service is restarted if it is terminated.

3. **Search for cron jobs:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command will search for cron jobs that might be responsible for restarting the service.

4. **Examine the cron job file:**
   ```bash
   cat /etc/cron.d/dbus-cleanup
   ```
   This file contains the cron job that ensures the beaconing service is restarted if it is terminated.

5. **Identify the cron job path:**
   The cron job path is `/etc/cron.d/dbus-cleanup`.

**Hidden Flag:**
/etc/cron.d/dbus-cleanup

**Hints:**
1. **Check service status:**
   Use `systemctl status <service>` to inspect the details of the suspicious service. Look for information about how the service is restarted.

2. **Search for cron jobs:**
   Use `grep -Rni . /etc/cron.d/ 2>/dev/null` to search for cron jobs that might be responsible for restarting the service.

3. **Examine the cron job file:**
   Use `cat <cron-job-path>` to view the contents of the cron job file. Look for commands that ensure the service is restarted if it is terminated.