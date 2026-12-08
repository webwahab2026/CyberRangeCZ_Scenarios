### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux server. Recent monitoring alerts indicate unusually high CPU usage and network activity. Your mission is to identify the source of this activity, understand its behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Enumerate running services and identify suspicious activities.
- Investigate network communication patterns.
- Analyze persistence mechanisms.
- Trace the initial compromise vector.

**Prerequisites:**
- Basic knowledge of Linux commands.
- Familiarity with systemd and cron jobs.
- Understanding of network services and ports.

### ACCESS_LEVEL
**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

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

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This will provide details about the service, including its description and the command used to start it.

4. **Identify the high-CPU process:**
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
   This command sorts processes by CPU usage and displays the top 20.

5. **Correlate the process with the service:**
   The service name `sys-monitor.service` is associated with the high-CPU process.

**Hidden Flag:**
sys-monitor.service

**Hints:**
1. **Hint 1:** Use `systemctl` to list all services and look for any that seem out of place.
   ```bash
   systemctl list-units --type=service --all
   ```
2. **Hint 2:** Filter the list to show only running services to narrow down your search.
   ```bash
   systemctl list-units --type=service --state=running
   ```
3. **Hint 3:** Check the status of the suspicious service to understand its behavior and the command it runs.
   ```bash
   systemctl status <service-name>
   ```

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the status of the suspicious service:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This will show the command used to start the service, which includes the port number.

2. **Inspect the service configuration file:**
   ```bash
   systemctl cat sys-monitor.service
   ```
   Look for the `ExecStart` line, which specifies the script launched by the service.

3. **Examine the script for the port number:**
   ```bash
   cat /usr/local/bin/sys-monitor
   ```
   The script contains the port number used for communication.

4. **Identify the port number:**
   The port number is `80`.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** Use `systemctl status` to check the details of the suspicious service.
   ```bash
   systemctl status sys-monitor.service
   ```
2. **Hint 2:** Inspect the service configuration file to find the `ExecStart` command.
   ```bash
   systemctl cat sys-monitor.service
   ```
3. **Hint 3:** Examine the script specified in the `ExecStart` command to find the port number.
   ```bash
   cat /usr/local/bin/sys-monitor
   ```

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the status of the suspicious service:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This will show if the service is set to restart automatically.

2. **Inspect the service configuration file:**
   ```bash
   systemctl cat sys-monitor.service
   ```
   Look for the `Restart` directive, which indicates the service will restart if it stops.

3. **Search for cron jobs that might be responsible for persistence:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command searches for cron jobs in the `/etc/cron.d/` directory.

4. **Examine the cron job file:**
   ```bash
   cat /etc/cron.d/sysupdate
   ```
   The cron job file contains the command that ensures the service is running.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:** Use `systemctl status` to check if the service is set to restart automatically.
   ```bash
   systemctl status sys-monitor.service
   ```
2. **Hint 2:** Inspect the service configuration file to look for the `Restart` directive.
   ```bash
   systemctl cat sys-monitor.service
   ```
3. **Hint 3:** Search for cron jobs that might be responsible for ensuring the service is running.
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```