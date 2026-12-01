### INFO_LEVEL
**Scenario Title:** Cryptominer Investigation

**Scenario Description:**
Security monitoring has detected unusual CPU usage and network activity on a Linux host. Your task is to investigate the compromised system, identify the cryptominer malware, and determine its behavior, communication patterns, and persistence mechanisms.

**Learning Objectives:**
- Enumerate running services and processes to identify suspicious activities.
- Investigate network connections and service configurations to determine communication endpoints.
- Analyze persistence mechanisms to understand how the malware maintains its presence on the system.
- Investigate lateral movement techniques to identify how the malware spreads to other hosts.

### ACCESS_LEVEL
**Entry Host:** miner-host
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. Connect to the miner-host using SSH:
   ```bash
   ssh cyrano@miner-host
   ```
2. List all running and inactive services:
   ```bash
   systemctl list-units --type=service --all
   ```
3. Identify the service with an unusual name or description. Look for services that are not standard system services.
4. Check the status of the suspicious service to gather more information:
   ```bash
   systemctl status qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
5. The service name is the hidden flag.

**Hidden Flag:**
qZB28SMvlS1byupesR2K9oJQ9MbM.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. Use `systemctl status <service>` to gather more information about the suspicious service.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. Connect to the miner-host using SSH:
   ```bash
   ssh cyrano@miner-host
   ```
2. Check the status of the suspicious service identified in the previous task:
   ```bash
   systemctl status qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
3. Look for the ExecStart parameter in the service configuration to identify the script launched by the service.
4. Inspect the script to find the port number used for communication:
   ```bash
   cat /usr/local/sbin/qZB28SMvlS1byupesR2K9oJQ9MbM
   ```
5. The port number is the hidden flag.

**Hidden Flag:**
3333

**Hints:**
1. Use `systemctl status <service>` to check the service configuration.
2. Look for the ExecStart parameter to identify the script launched by the service.
3. Inspect the script to find the port number used for communication.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the miner service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. Connect to the miner-host using SSH:
   ```bash
   ssh cyrano@miner-host
   ```
2. Check the status of the suspicious service identified in the previous tasks:
   ```bash
   systemctl status qZB28SMvlS1byupesR2K9oJQ9MbM.service
   ```
3. Look for the path to the cron job file in the service configuration.
4. Inspect the cron job file to confirm its role in maintaining the service's persistence:
   ```bash
   cat /etc/cron.d/sysupdate
   ```
5. The path to the cron job file is the hidden flag.

**Hidden Flag:**
/etc/cron.d/sysupdate

**Hints:**
1. Use `systemctl status <service>` to check the service configuration.
2. Look for the path to the cron job file in the service configuration.
3. Inspect the cron job file to confirm its role in maintaining the service's persistence.