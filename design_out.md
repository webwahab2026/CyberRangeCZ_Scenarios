### INFO_LEVEL
**Scenario Title:** Kinsing Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU usage and network activity on several Linux systems in your organization's network. Initial analysis suggests the presence of cryptocurrency mining malware. Your task is to investigate the compromised hosts, identify the malware's behavior, and determine how it was deployed and spread across the network.

**Learning Objectives:**
- Enumerate running services and processes to identify suspicious activities.
- Investigate network connections and communication endpoints.
- Analyze persistence mechanisms and lateral movement techniques.
- Correlate findings to understand the malware's infection chain.

**Prerequisites:**
- Basic knowledge of Linux command line.
- Familiarity with systemd and service management.
- Understanding of network protocols and ports.

---

### ACCESS_LEVEL
**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

**Additional Information:**
- You have sudo privileges on the entry host.
- The network is segmented, and you can access other hosts via SSH.
- The compromised hosts are running Ubuntu 22.04 LTS.

---

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command will display all currently running services. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status kinsing.service
   ```
   This command provides detailed information about the service, including its description, execution command, and logs.

3. **Inspect the service unit file:**
   ```bash
   systemctl cat kinsing.service
   ```
   This command displays the contents of the service unit file, which includes the path to the executable and other configuration details.

4. **Examine the process associated with the service:**
   ```bash
   ps aux | grep kinsing
   ```
   This command shows the running processes related to the service, including CPU usage and other details.

5. **Identify the hidden flag:**
   The service name responsible for the suspicious activity is `kinsing.service`.

**Hidden Flag:**
`kinsing.service`

**Hints:**
1. Use `systemctl list-units --type=service --state=running` to list all running services.
2. Check the status of the suspicious service with `systemctl status <service>`.
3. Inspect the service unit file with `systemctl cat <service>`.

---

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service unit file:**
   ```bash
   systemctl cat kinsing.service
   ```
   This command displays the contents of the service unit file, which includes the path to the executable and other configuration details.

2. **Examine the executable script:**
   ```bash
   cat /usr/local/sbin/kinsing
   ```
   This command shows the contents of the executable script, which includes the port number used for communication.

3. **Identify the hidden flag:**
   The network port associated with the communication is `3333`.

**Hidden Flag:**
`3333`

**Hints:**
1. Use `systemctl cat <service>` to inspect the service unit file.
2. Examine the executable script with `cat <script>`.
3. Look for the port number in the script.

---

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the status of the suspicious service:**
   ```bash
   systemctl status kinsing.service
   ```
   This command provides detailed information about the service, including its description, execution command, and logs.

2. **Inspect the cron job file:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command searches for cron job entries that might be responsible for the persistence of the service.

3. **Examine the cron job file:**
   ```bash
   cat /etc/cron.d/sysupdate
   ```
   This command shows the contents of the cron job file, which includes the path to the executable and other configuration details.

4. **Identify the hidden flag:**
   The cron job file responsible for the persistence is `/etc/cron.d/sysupdate`.

**Hidden Flag:**
`/etc/cron.d/sysupdate`

**Hints:**
1. Use `systemctl status <service>` to check the status of the suspicious service.
2. Search for cron job entries with `grep -Rni . /etc/cron.d/ 2>/dev/null`.
3. Examine the cron job file with `cat <cron-job-path>`.