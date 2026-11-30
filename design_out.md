### INFO_LEVEL
**Scenario Title:** Adwind/jRAT Incident Response

**Scenario Description:**
You are an incident responder tasked with investigating a potential Adwind/jRAT infection on a compromised host. Adwind/jRAT is a cross-platform remote access Trojan (RAT) that can steal credentials, record keystrokes, and exfiltrate data. Your goal is to identify and analyze the malicious activities, understand the extent of the compromise, and take appropriate actions to contain and remediate the threat.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Investigate periodic system information collection activities.
- Analyze lateral movement mechanisms and unauthorized file transfers.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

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

3. **Inspect the suspicious service:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will show the service configuration file, which includes details about the service's execution.

4. **Check the status of the suspicious service:**
   ```bash
   systemctl status bkd.service
   ```
   This will provide information on whether the service is running and its recent activity.

5. **Identify the service name:**
   From the output of the previous commands, note the name of the suspicious service.

**Hidden Flag:**
The service name is `bkd.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service with `systemctl cat <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   Look for the `ExecStart` line, which specifies the command launched by the service.

2. **Identify the port number:**
   The `ExecStart` line will include a port number as an argument. For example, `/usr/bin/ncat -lk 1033 -c "cat /var/log/local-inventory/inventory.log"` indicates port `1033`.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command will list all network listeners and confirm the port number.

**Hidden Flag:**
The C2 port number is `1033`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line to find the port number.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   Look for any unfamiliar or suspicious timer names.

3. **Inspect the suspicious timer:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This command will show the timer configuration file, which includes details about the timer's execution.

4. **Check the status of the suspicious timer:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This will provide information on whether the timer is active and its recent activity.

5. **Identify the timer name:**
   From the output of the previous commands, note the name of the suspicious timer.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-timers --state=active`.
3. Inspect the suspicious timer with `systemctl cat <timer>`.