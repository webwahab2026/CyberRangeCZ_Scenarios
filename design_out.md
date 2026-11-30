### INFO_LEVEL
**Scenario Title:** Rakos Backdoor Investigation

**Scenario Description:**
Security monitoring has detected unusual network activity on the target system. Your task is to investigate the compromised host, identify the suspicious activities, and determine the extent of the compromise. The malware involved is known as Linux/Rakos, a backdoor that scans for SSH services and communicates with a command and control (C&C) server.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for unauthorized activities.
- Discover and analyze lateral movement activities.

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

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Check service details:**
   ```bash
   systemctl status javaxxx.service
   ```
   This command provides detailed information about the `javaxxx.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `javaxxx.service` is unusual and likely responsible for the suspicious activity.

**Hidden Flag:** javaxxx.service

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
   systemctl cat javaxxx.service
   ```
   This command displays the configuration file for the `javaxxx.service`.

2. **Identify the port in the ExecStart command:**
   The ExecStart command in the service configuration includes the port number as an argument.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners and confirms the port used by the `javaxxx.service`.

**Hidden Flag:** 4444

**Hint 1:**
Use `systemctl cat <service>` to view the service configuration.

**Hint 2:**
Look for the port number in the ExecStart command of the service configuration.

**Hint 3:**
Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service, identified previously, automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all systemd timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   This command shows all timer unit files.

3. **Check the timer details:**
   ```bash
   systemctl cat javaxxx.timer
   ```
   This command provides detailed information about the `javaxxx.timer`, including its schedule and associated service.

4. **Identify the timer responsible for the service:**
   The `javaxxx.timer` is responsible for scheduling the `javaxxx.service`.

**Hidden Flag:** javaxxx.timer

**Hint 1:**
Use `systemctl list-timers --all` to list all timers.

**Hint 2:**
Filter for active timers using `systemctl list-unit-files --type=timer`.

**Hint 3:**
Check the details of the timer with `systemctl cat <timer>`.