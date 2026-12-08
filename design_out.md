### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU-intensive activity on the miner-host system. Your task is to investigate the compromised host, identify the cryptominer service, determine its communication with the pool server, and uncover its persistence mechanism. This scenario will guide you through the steps to analyze the miner service, its network activity, and how it maintains persistence on the system.

**Learning Objectives:**
- Enumerate running and inactive services to identify suspicious activity.
- Correlate network listeners and service configurations to determine communication ports.
- Investigate systemd service activation or cron jobs to identify persistence mechanisms.
- Analyze bash history and hidden files to understand the initial compromise.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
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
1. **Enumerate Running Services:**
   - Use the command `systemctl list-units --type=service --state=running` to list all running services.
   - Look for any unfamiliar or suspicious service names.

2. **Check Inactive Services:**
   - Use the command `systemctl list-units --type=service --state=inactive` to list all inactive services.
   - Identify any services that might be related to the suspicious activity.

3. **Sort Processes by CPU Usage:**
   - Use the command `ps aux --sort=-%cpu | head -20` to sort processes by CPU usage and display the top 20.
   - Identify the process consuming the most CPU resources.

4. **Identify the Service Associated with the High-CPU Process:**
   - Use the command `systemctl status <service>` to check the status of the suspicious service.
   - Look for any unusual descriptions or startup behavior.

5. **Discover the Hidden Flag:**
   - The service name responsible for the suspicious activity is `sys-monitor.service`.

**Hidden Flag:**
sys-monitor.service

**Hints:**
1. **Hint 1:** Start by listing all running services using `systemctl list-units --type=service --state=running`.
2. **Hint 2:** Check inactive services with `systemctl list-units --type=service --state=inactive` to find any suspicious entries.
3. **Hint 3:** Sort processes by CPU usage using `ps aux --sort=-%cpu | head -20` to identify the high-CPU process and its associated service.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the Miner Service Definition:**
   - Use the command `systemctl cat sys-monitor.service` to view the service definition.
   - Pay particular attention to the `ExecStart` line, which specifies the path to the script launched by the miner service.

2. **Check the Script for Port Information:**
   - Use the command `cat /usr/local/sbin/sys-monitor` to view the script.
   - Look for the `POOL` and `PORT` variables to determine the communication port.

3. **Verify Network Listeners:**
   - Use the command `ss -tulnp` to list all network listeners.
   - Identify the port associated with the miner service.

4. **Discover the Hidden Flag:**
   - The network port associated with the miner service communication is `80`.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** View the service definition using `systemctl cat sys-monitor.service` to find the `ExecStart` line.
2. **Hint 2:** Check the script at `/usr/local/sbin/sys-monitor` for the `POOL` and `PORT` variables.
3. **Hint 3:** Verify network listeners with `ss -tulnp` to confirm the communication port.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the Service Status:**
   - Use the command `systemctl status sys-monitor.service` to check the status of the miner service.
   - Look for any clues about persistence mechanisms.

2. **Inspect Cron Jobs:**
   - Use the command `grep -Rni . /etc/cron.d/ 2>/dev/null` to search for cron jobs.
   - Identify any cron jobs related to the miner service.

3. **View the Cron Job File:**
   - Use the command `cat /etc/cron.d/sysupdate` to view the contents of the cron job file.
   - Understand how the cron job ensures the miner service persists.

4. **Discover the Hidden Flag:**
   - The cron job path responsible for the miner service persistence is `/etc/cron.d/sysupdate`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:** Check the service status using `systemctl status sys-monitor.service` for persistence clues.
2. **Hint 2:** Search for cron jobs with `grep -Rni . /etc/cron.d/ 2>/dev/null` to find related entries.
3. **Hint 3:** View the cron job file using `cat /etc/cron.d/sysupdate` to understand its role in persistence.