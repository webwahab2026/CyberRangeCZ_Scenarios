### Scenario: Linux Coinminer Investigation

#### INFO_LEVEL
**Scenario Overview:**
Security monitoring has detected unusual CPU usage and network activity on a Linux host. Initial analysis suggests the presence of a cryptocurrency miner. Your task is to investigate the compromised host, identify the malicious service, and determine how it persists and communicates with external systems.

**Learning Objectives:**
- Enumerate running services and identify suspicious processes.
- Investigate network communication and persistence mechanisms.
- Analyze system logs and configuration files for evidence of compromise.

#### ACCESS_LEVEL
**Access Information:**
- **Entry Host:** miner-host
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

**Network Topology:**
- **miner-host:** 192.168.50.5
- **second-host:** 192.168.50.6
- **pool-server:** 192.168.40.5

#### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **Connect to the miner-host:**
   ```bash
   ssh cyrano@192.168.50.5
   ```
2. **List all running processes sorted by CPU usage:**
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
   This command will show the top CPU-consuming processes. Look for any unfamiliar or suspicious processes.

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status ofd.service
   ```
   This command will provide details about the service, including its description, status, and the process it is running.

4. **Identify the service name:**
   The service name is `ofd.service`.

**Hidden Flag:**
`ofd.service`

**Hints:**
1. **Hint 1:** Use the `ps` command to list processes sorted by CPU usage.
   ```bash
   ps aux --sort=-%cpu | head -20
   ```
2. **Hint 2:** Check the status of the suspicious service using `systemctl`.
   ```bash
   systemctl status <service_name>
   ```
3. **Hint 3:** Look for services that are not part of the standard system services.

#### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat ofd.service
   ```
   This command will display the service configuration file, which includes the `ExecStart` directive specifying the script launched by the service.

2. **Inspect the script specified in the `ExecStart` directive:**
   ```bash
   cat /usr/local/sbin/ofd
   ```
   This script contains the port number used for communication with the pool server.

3. **Identify the port number:**
   The port number is `80`.

**Hidden Flag:**
`80`

**Hints:**
1. **Hint 1:** Use `systemctl cat` to view the service configuration.
   ```bash
   systemctl cat ofd.service
   ```
2. **Hint 2:** Look for the `ExecStart` directive in the service configuration.
3. **Hint 3:** Inspect the script specified in the `ExecStart` directive to find the port number.
   ```bash
   cat /usr/local/sbin/ofd
   ```

#### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the status of the miner service:**
   ```bash
   systemctl status ofd.service
   ```
   This command will show if the service is enabled and set to start at boot.

2. **Search for cron jobs that might be responsible for the service's persistence:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command will search for cron jobs in the `/etc/cron.d/` directory.

3. **Inspect the cron job file:**
   ```bash
   cat /etc/cron.d/sysupdate
   ```
   This file contains the cron job responsible for ensuring the miner service is running.

4. **Identify the cron job path:**
   The cron job path is `/etc/cron.d/sysupdate`.

**Hidden Flag:**
`/etc/cron.d/sysupdate`

**Hints:**
1. **Hint 1:** Use `systemctl status` to check if the service is enabled and set to start at boot.
   ```bash
   systemctl status ofd.service
   ```
2. **Hint 2:** Search for cron jobs in the `/etc/cron.d/` directory.
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
3. **Hint 3:** Inspect the cron job file to identify the mechanism responsible for the service's persistence.
   ```bash
   cat /etc/cron.d/sysupdate
   ```