### INFO_LEVEL
**Scenario Title:** CDRThief Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised VoIP platform targeted by the CDRThief malware. Your goal is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communications for signs of command and control (C2) activity.
- Investigate lateral movement and data exfiltration techniques.
- Gather evidence for incident reporting and remediation.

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
   This command will list all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will help you identify which services are currently active.

3. **Check service details:**
   ```bash
   systemctl status bkd.service
   ```
   This command provides detailed information about the `bkd.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `bkd.service` is unusual because it is a listening service that does not correspond to any known legitimate service on the system.

**Hidden Flag:**
The service name is `bkd.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the configuration file for the `bkd.service`.

2. **Identify the port in the ExecStart command:**
   The `ExecStart` line in the service configuration contains the port number as an argument. For example:
   ```bash
   ExecStart=/bin/sh -c '/usr/bin/ncat -lk 4444 -c "cat /var/log/local-inventory/inventory.log" >> /var/log/lab-checkin.log 2>&1'
   ```
   Here, the port number is `4444`.

3. **Verify the port with network utilities:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the associated processes. Confirm that port `4444` is listed and associated with the `bkd.service`.

**Hidden Flag:**
The C2 port number is `4444`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the port number in the `ExecStart` command.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will help you identify which timers are currently active.

3. **Check timer details:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This command provides detailed information about the `local-inventory.timer`, including its description, execution command, and status.

4. **Identify the suspicious timer:**
   The `local-inventory.timer` is unusual because it periodically executes a script to collect system information without an authorized administrative purpose.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-timers --state=active`.
3. Check the status of suspicious timers with `systemctl status <timer>`.