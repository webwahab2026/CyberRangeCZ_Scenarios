### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU-intensive activity on the `miner-host` system. Your task is to investigate this activity, identify the malicious service responsible, determine its communication patterns, and uncover how it maintains persistence on the system. Additionally, you will need to investigate potential lateral movement to other hosts in the environment.

**Learning Objectives:**
- Enumerate running services and identify suspicious activities.
- Investigate network communication patterns.
- Analyze persistence mechanisms.
- Examine potential lateral movement activities.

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
   - Connect to the `miner-host` using SSH:
     ```bash
     ssh cyrano@miner-host
     ```
   - List all running services:
     ```bash
     systemctl list-units --type=service --all
     ```
   - Identify the service with high CPU usage:
     ```bash
     ps aux --sort=-%cpu | head -20
     ```
   - Check the association between the process PID and the service:
     ```bash
     systemctl status <PID>
     ```
   - The service responsible for the suspicious activity is `sys-monitor.service`.

2. **Verify the Service:**
   - Check the status of the `sys-monitor.service`:
     ```bash
     systemctl status sys-monitor.service
     ```
   - The service is running and consuming significant CPU resources.

**Hidden Flag:**
sys-monitor.service

**Hints:**
1. **Hint 1:** Use `ps aux --sort=-%cpu` to identify the process consuming the most CPU resources.
2. **Hint 2:** Use `systemctl status <PID>` to check the association between the process PID and the service.
3. **Hint 3:** The service name is `sys-monitor.service`.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the Service Configuration:**
   - Check the configuration of the `sys-monitor.service`:
     ```bash
     systemctl cat sys-monitor.service
     ```
   - Identify the script launched by the service in the `ExecStart` field.

2. **Examine the Script:**
   - Navigate to the script path identified in the `ExecStart` field:
     ```bash
     cd /usr/local/sbin/
     ```
   - Read the contents of the script:
     ```bash
     cat sys-monitor
     ```
   - The script contains the port number `8080` for communication with the pool server.

**Hidden Flag:**
8080

**Hints:**
1. **Hint 1:** Use `systemctl cat sys-monitor.service` to inspect the service configuration.
2. **Hint 2:** Look for the `ExecStart` field in the service configuration to identify the script path.
3. **Hint 3:** The port number is `8080`.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check Systemd Service Activation:**
   - Verify the status of the `sys-monitor.service`:
     ```bash
     systemctl status sys-monitor.service
     ```
   - Look for any restart policies or timers associated with the service.

2. **Inspect Cron Jobs:**
   - List all cron jobs:
     ```bash
     grep -Rni . /etc/cron.d/ 2>/dev/null
     ```
   - Identify the cron job responsible for restarting the service:
     ```bash
     cat /etc/cron.d/sysupdate
     ```
   - The cron job `/etc/cron.d/sysupdate` is responsible for restarting the `sys-monitor.service`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:** Use `systemctl status sys-monitor.service` to check for restart policies or timers.
2. **Hint 2:** Use `grep -Rni . /etc/cron.d/ 2>/dev/null` to list all cron jobs.
3. **Hint 3:** The cron job path is `/etc/cron.d/sysupdate`.