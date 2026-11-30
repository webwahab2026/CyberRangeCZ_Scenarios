### INFO_LEVEL
**Scenario Title:** Linux.Bew Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Linux.Bew backdoor. This malware is designed for Bitcoin mining and communicates with a command and control (C&C) server. Your goal is to identify the malicious activities, understand the infection vector, and gather evidence for further analysis.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Discover network communication patterns.
- Investigate persistence mechanisms.
- Analyze lateral movement activities.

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
   This command lists all services, including inactive ones.

2. **Filter running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Check service details:**
   ```bash
   systemctl status kdeinit4.service
   ```
   This command provides detailed information about the `kdeinit4.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `kdeinit4.service` appears to be suspicious due to its unusual description and the fact that it is a network-facing service.

**Hidden Flag:** kdeinit4.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter running services with `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services using `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat kdeinit4.service
   ```
   This command displays the configuration file of the `kdeinit4.service`.

2. **Identify the port in the ExecStart command:**
   The ExecStart command in the service configuration shows the port number being used. For example:
   ```bash
   ExecStart=/bin/sh -c '/usr/bin/ncat -lk 443 -c "cat /var/log/local-inventory/inventory.log" >> /var/log/lab-checkin.log 2>&1'
   ```
   Here, the port number is `443`.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners and confirms that port `443` is being used by the `kdeinit4.service`.

**Hidden Flag:** 443

**Hints:**
1. Use `systemctl cat <service>` to view the service configuration.
2. Look for the port number in the ExecStart command.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all timers, including inactive ones.

2. **Filter active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This command shows only the timers that are currently active.

3. **Check timer details:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command provides detailed information about the `lab-checkin.timer`, including its schedule and the service it triggers.

4. **Identify the scheduling mechanism:**
   The `lab-checkin.timer` is responsible for scheduling the `kdeinit4.service` to run periodically.

**Hidden Flag:** lab-checkin.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter active timers with `systemctl list-timers --state=active`.
3. Check the status of suspicious timers using `systemctl status <timer>`.