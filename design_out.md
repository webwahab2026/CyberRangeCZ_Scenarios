### INFO_LEVEL
**Scenario Title:** Cryptocurrency Miner Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU usage and network activity on the miner-host system. Your task is to investigate the compromised host, identify the cryptocurrency mining activity, and determine how it was deployed and maintained. This scenario focuses on discovering the miner service, its communication with the pool server, and its persistence mechanism.

**Learning Objectives:**
- Enumerate running services and identify suspicious activities.
- Investigate network communication to determine the pool server connection.
- Analyze persistence mechanisms to understand how the miner service is maintained.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
- Familiarity with cryptocurrency mining concepts.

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
   - Connect to the miner-host using SSH:
     ```bash
     ssh cyrano@miner-host
     ```
   - List all running services:
     ```bash
     systemctl list-units --type=service --all
     ```
   - Identify the service with high CPU usage by sorting processes by CPU usage:
     ```bash
     ps aux --sort=-%cpu | head -20
     ```
   - Check the status of the identified service:
     ```bash
     systemctl status xmrig.service
     ```
   - The service responsible for the suspicious activity is `xmrig.service`.

2. **Identify the Process Running the Service:**
   - Check the process running the service:
     ```bash
     ps aux | grep xmrig
     ```
   - The process running the service is `/usr/local/sbin/xmrig`.

3. **Hidden Flag:**
   - The hidden flag is the service name: `xmrig.service`.

**Hidden Flag:**
xmrig.service

**Hints:**
1. **Hint 1:** Start by listing all running services to identify any unusual or unfamiliar services.
   ```bash
   systemctl list-units --type=service --all
   ```
2. **Hint 2:** Use the `ps` command to sort processes by CPU usage and identify the process consuming the most resources.
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
3. **Hint 3:** Check the status of the identified service to confirm its details and behavior.
   ```bash
   systemctl status xmrig.service
   ```

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Investigate the Miner Service Configuration:**
   - Connect to the miner-host using SSH:
     ```bash
     ssh cyrano@miner-host
     ```
   - Check the configuration of the `xmrig.service`:
     ```bash
     systemctl cat xmrig.service
     ```
   - Identify the script launched by the service in the `ExecStart` field.

2. **Inspect the Script for Port Information:**
   - Navigate to the script path identified in the previous step:
     ```bash
     cd /usr/local/sbin/
     ```
   - Read the script to find the port number:
     ```bash
     cat xmrig
     ```
   - The port number used for communication is `3333`.

3. **Hidden Flag:**
   - The hidden flag is the port number: `3333`.

**Hidden Flag:**
3333

**Hints:**
1. **Hint 1:** Use the `systemctl cat` command to inspect the configuration of the `xmrig.service`.
   ```bash
   systemctl cat xmrig.service
   ```
2. **Hint 2:** Identify the script launched by the service and navigate to its location.
   ```bash
   cd /usr/local/sbin/
   ```
3. **Hint 3:** Read the script to find the port number used for communication.
   ```bash
   cat xmrig
   ```

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the Status of the Miner Service:**
   - Connect to the miner-host using SSH:
     ```bash
     ssh cyrano@miner-host
     ```
   - Check the status of the `xmrig.service`:
     ```bash
     systemctl status xmrig.service
     ```
   - Note the restart policy and other relevant details.

2. **Investigate Cron Jobs for Persistence:**
   - List all cron jobs:
     ```bash
     grep -Rni . /etc/cron.d/ 2>/dev/null
     ```
   - Identify the cron job responsible for the miner service persistence:
     ```bash
     cat /etc/cron.d/sysupdate
     ```
   - The cron job responsible for the miner service persistence is `/etc/cron.d/sysupdate`.

3. **Hidden Flag:**
   - The hidden flag is the cron-job path: `/etc/cron.d/sysupdate`.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. **Hint 1:** Use the `systemctl status` command to check the status of the `xmrig.service` and identify any restart policies.
   ```bash
   systemctl status xmrig.service
   ```
2. **Hint 2:** List all cron jobs to identify any suspicious or unfamiliar entries.
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
3. **Hint 3:** Read the identified cron job to confirm its role in maintaining the miner service.
   ```bash
   cat /etc/cron.d/sysupdate
   ```