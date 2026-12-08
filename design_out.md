### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU-intensive activity on the miner-host system. Your task is to investigate the compromised host, identify the cryptominer service, determine its communication with the pool server, and uncover its persistence mechanism. Additionally, investigate any lateral movement activities and the initial compromise vector.

**Learning Objectives:**
- Enumerate running services and identify suspicious activities.
- Investigate network communication and persistence mechanisms.
- Analyze lateral movement and initial compromise evidence.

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
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
   This command lists the processes sorted by CPU usage, helping you identify the high-CPU consumption process.

2. **Check Service Association:**
   ```bash
   systemctl status <PID>
   ```
   Replace `<PID>` with the process ID of the high-CPU consumption process identified in the previous step. This command checks the association between the process PID and the service.

3. **List All Services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all running services, allowing you to identify the service associated with the high-CPU consumption process.

4. **Identify the Suspicious Service:**
   From the output of the previous commands, identify the service responsible for the suspicious activity. The service name is `sys-monitor.service`.

**Hidden Flag:**
sys-monitor.service

**Hints:**
1. **Hint 1:**
   Use the `ps` command to list processes sorted by CPU usage. Look for processes consuming a high percentage of CPU.
   ```bash
   ps aux --sort=-%cpu | head -20
   ```

2. **Hint 2:**
   Use the `systemctl status` command to check the association between the process PID and the service.
   ```bash
   systemctl status <PID>
   ```

3. **Hint 3:**
   Use the `systemctl list-units` command to list all running services and identify the suspicious service.
   ```bash
   systemctl list-units --type=service --all
   ```

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the Miner Service Definition:**
   ```bash
   systemctl cat sys-monitor.service
   ```
   This command displays the service definition file, which contains the path to the script launched by the miner service.

2. **Check the Service Status:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This command provides information about the service, including its execution command.

3. **Inspect the Script:**
   ```bash
   cat /usr/local/bin/sys-monitor
   ```
   This command displays the contents of the script, which includes the port number used for communication.

4. **Identify the Communication Port:**
   From the script contents, identify the port number used for communication. The port number is `80`.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:**
   Use the `systemctl cat` command to inspect the service definition file.
   ```bash
   systemctl cat sys-monitor.service
   ```

2. **Hint 2:**
   Use the `systemctl status` command to check the service status and execution command.
   ```bash
   systemctl status sys-monitor.service
   ```

3. **Hint 3:**
   Use the `cat` command to inspect the script and identify the port number.
   ```bash
   cat /usr/local/bin/sys-monitor
   ```

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check Service Status:**
   ```bash
   systemctl status sys-monitor.service
   ```
   This command provides information about the service, including its restart policy.

2. **Inspect Cron Jobs:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command searches for cron jobs that might be responsible for the service's persistence.

3. **Check the Cron Job File:**
   ```bash
   cat /etc/cron.d/sysupdate
   ```
   This command displays the contents of the cron job file, which includes the command responsible for restarting the service.

4. **Identify the Persistence Mechanism:**
   From the cron job file contents, identify the path to the cron job file. The cron job file path is `/etc/cron.d/sysupdate`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:**
   Use the `systemctl status` command to check the service status and restart policy.
   ```bash
   systemctl status sys-monitor.service
   ```

2. **Hint 2:**
   Use the `grep` command to search for cron jobs that might be responsible for the service's persistence.
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```

3. **Hint 3:**
   Use the `cat` command to inspect the cron job file and identify the persistence mechanism.
   ```bash
   cat /etc/cron.d/sysupdate
   ```