### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU usage and network activity on a Linux server. Your task is to investigate the compromised host, identify the cryptominer malware, and determine its behavior, persistence mechanisms, and any lateral movement attempts.

**Learning Objectives:**
- Enumerate running services and identify suspicious processes.
- Investigate network communication and persistence mechanisms.
- Analyze lateral movement attempts and initial compromise vectors.

### ACCESS_LEVEL
**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command will display all running services. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This command will provide detailed information about the `sys-monitor.service`, including its description, execution command, and process status.

3. **Verify the process associated with the service:**
   ```bash
   ps aux | grep sys-monitor
   ```
   This command will show the running processes related to the `sys-monitor.service`. Note the high CPU usage, which indicates suspicious activity.

4. **Identify the service name:**
   The service name responsible for the suspicious activity is `sys-monitor.service`.

**Hidden Flag:**
sys-monitor.service

**Hints:**
1. **Hint 1:** Use `systemctl` to list all running services and look for any unfamiliar names.
   ```bash
   systemctl list-units --type=service --state=running
   ```
2. **Hint 2:** Check the status of the suspicious service to gather more information.
   ```bash
   systemctl status <service-name>
   ```
3. **Hint 3:** Verify the process associated with the service using `ps aux` and filtering for the service name.
   ```bash
   ps aux | grep <service-name>
   ```

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat sys-monitor.service
   ```
   This command will display the configuration file for the `sys-monitor.service`. Look for the `ExecStart` line, which specifies the path to the script launched by the service.

2. **Examine the script for the port number:**
   ```bash
   cat /usr/local/bin/sys-monitor
   ```
   This command will display the contents of the `sys-monitor` script. Look for the `PORT` variable, which indicates the network port used for communication.

3. **Identify the network port:**
   The network port associated with the communication is `80`.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** Use `systemctl cat` to inspect the service configuration and look for the `ExecStart` line.
   ```bash
   systemctl cat sys-monitor.service
   ```
2. **Hint 2:** Examine the script specified in the `ExecStart` line to find the port number.
   ```bash
   cat /usr/local/bin/sys-monitor
   ```
3. **Hint 3:** Look for the `PORT` variable in the script to determine the network port.
   ```bash
   grep PORT /usr/local/bin/sys-monitor
   ```

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the status of the suspicious service:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This command will provide detailed information about the `sys-monitor.service`, including its description, execution command, and process status.

2. **Search for cron jobs that might be responsible for persistence:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command will search for cron jobs in the `/etc/cron.d/` directory. Look for any suspicious cron jobs that might be responsible for the persistence of the miner service.

3. **Examine the suspicious cron job:**
   ```bash
   cat /etc/cron.d/sysupdate
   ```
   This command will display the contents of the `sysupdate` cron job. Note the command that checks for and restarts the `sys-monitor.service` if it is not running.

4. **Identify the cron job path:**
   The cron job path responsible for the persistence of the miner service is `/etc/cron.d/sysupdate`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:** Use `systemctl status` to check the status of the suspicious service and look for any persistence mechanisms.
   ```bash
   systemctl status sys-monitor.service
   ```
2. **Hint 2:** Search for cron jobs in the `/etc/cron.d/` directory that might be responsible for the persistence of the miner service.
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
3. **Hint 3:** Examine the suspicious cron job to identify the command responsible for the persistence of the miner service.
   ```bash
   cat /etc/cron.d/sysupdate
   ```