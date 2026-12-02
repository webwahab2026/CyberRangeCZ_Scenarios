### INFO_LEVEL
**Scenario Title:** Umbreon Rootkit Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Umbreon rootkit. The rootkit is designed to hide its presence and manipulate system processes, making it difficult to detect and remove. Your goal is to identify the rootkit's activities, persistence mechanisms, and any lateral movement attempts.

**Learning Objectives:**
- Identify suspicious services and their communication ports.
- Investigate persistence mechanisms used by the rootkit.
- Discover hidden privileged user accounts created by the rootkit.
- Trace the initial compromise vector.

### ACCESS_LEVEL
**Entry Host:** victim (IP: 192.168.50.5)
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** The user has sudo privileges.

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends beacon to the attacker.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or misspelled service names. Pay attention to services with unusual descriptions or startup behavior.

4. **Check the service details:**
   ```bash
   systemctl cat espeon-shell.service
   ```
   This command displays the configuration file for the `espeon-shell.service`, which is the suspicious service.

5. **Identify the service name:**
   The service name is `espeon-shell.service`.

**Hidden Flag:**
espeon-shell.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter the list to show only running services with `systemctl list-units --type=service --state=running`.
3. Look for any unfamiliar or misspelled service names.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat espeon-shell.service
   ```
   This command displays the configuration file for the `espeon-shell.service`.

2. **Identify the port in the service configuration:**
   Look for the `ExecStart` line in the service configuration file. It specifies the path to the script launched by the beacon service, which contains the port number.

3. **Check the script for the port number:**
   ```bash
   cat /home/cyrano/.kit_beacon.sh
   ```
   This command displays the contents of the script, which includes the port number.

4. **Identify the port number:**
   The port number is `4444`.

**Hidden Flag:**
4444

**Hints:**
1. Use `systemctl cat espeon-shell.service` to inspect the service configuration.
2. Look for the `ExecStart` line in the service configuration file.
3. Check the script specified in the `ExecStart` line for the port number.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Check the service status:**
   ```bash
   systemctl status espeon-shell.service
   ```
   This command shows the status of the `espeon-shell.service`, including whether it is enabled to start at boot.

2. **Verify the service is enabled:**
   ```bash
   systemctl is-enabled espeon-shell.service
   ```
   This command checks if the service is enabled to start at boot.

3. **Inspect cron jobs for persistence:**
   ```bash
   grep -Rni . /etc/cron.d/ 2>/dev/null
   ```
   This command searches for cron jobs that might be responsible for restarting the service.

4. **Identify the cron job file:**
   The cron job file is `/etc/cron.d/dbus-cleanup`.

**Hidden Flag:**
/etc/cron.d/dbus-cleanup

**Hints:**
1. Use `systemctl status espeon-shell.service` to check the service status.
2. Verify the service is enabled with `systemctl is-enabled espeon-shell.service`.
3. Search for cron jobs with `grep -Rni . /etc/cron.d/ 2>/dev/null`.