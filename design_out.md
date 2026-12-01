### INFO_LEVEL
**Scenario Title:** WHIRLPOOL Malware Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the WHIRLPOOL malware. This malware is known to establish a reverse shell and communicate with a command and control (C2) server. Your mission is to identify the malicious activities, understand the infection vector, and gather evidence for further analysis.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for persistence mechanisms.
- Discover and analyze suspicious files and their behavior.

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
   systemctl status ssld.service
   ```
   This command provides detailed information about the `ssld.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   Based on the output from the previous commands, you will notice that the `ssld.service` is unusual and likely responsible for the suspicious activity.

**Hidden Flag:**
The service name is `ssld.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services, including inactive ones.

**Hint 2:**
Filter for running services using `systemctl list-units --type=service --state=running`.

**Hint 3:**
Check the details of the suspicious service with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat ssld.service
   ```
   This command will display the configuration file for the `ssld.service`.

2. **Inspect the ExecStart line:**
   Look for the `ExecStart` line in the configuration file. It specifies the command launched by the service, which includes the port number as an argument.

3. **Identify the port number:**
   The `ExecStart` line will show something like `/usr/bin/ncat -lk 4444 -c "cat /var/log/local-inventory/inventory.log"`. The port number here is `4444`.

**Hidden Flag:**
The C2 port number is `4444`.

**Hint 1:**
Use `systemctl cat <service>` to inspect the service configuration.

**Hint 2:**
Look for the `ExecStart` line in the configuration file to find the port number.

**Hint 3:**
The port number is specified as an argument in the `ExecStart` command.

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
   Based on the output from the previous commands, you will notice that the `local-inventory.timer` is unusual and likely responsible for the automatic system information collection.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hint 1:**
Use `systemctl list-timers --all` to list all timers, including inactive ones.

**Hint 2:**
Filter for active timers using `systemctl list-timers --state=active`.

**Hint 3:**
Check the details of the suspicious timer with `systemctl status <timer>`.