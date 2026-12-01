### INFO_LEVEL
**Scenario Title:** Kobalos Malware Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a potential Kobalos malware infection on a compromised host. Kobalos is a complex malware that targets high-performance computing (HPC) clusters and other high-profile systems. It is known for its remote access capabilities, credential stealing, and lateral movement within networks. Your goal is to identify and analyze the malware's behavior, communication channels, and persistence mechanisms.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Investigate systemd timers and services for unauthorized activities.
- Discover and analyze scripts responsible for data collection and lateral movement.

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

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Inspect the suspicious service:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command will show details about the service, including its description and the command it executes.

4. **Identify the service name:**
   The service name is `lab-checkin.timer`.

**Hidden Flag:**
The hidden flag is `lab-checkin.timer`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Inspect the suspicious service with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   Identify the suspicious service from the previous task.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command will display the service configuration file.

3. **Look for the port number:**
   In the service configuration file, look for the `ExecStart` line. The port number is specified as an argument to the `ncat` command.

4. **Identify the port number:**
   The port number is `7070`.

**Hidden Flag:**
The hidden flag is `7070`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line in the configuration file.
3. The port number is specified as an argument to the `ncat` command.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service, identified previously, automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   Look for any unfamiliar or suspicious timer names.

3. **Inspect the suspicious timer:**
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command will show details about the timer, including its description and the command it executes.

4. **Identify the timer name:**
   The timer name is `lab-checkin.timer`.

**Hidden Flag:**
The hidden flag is `lab-checkin.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-unit-files --type=timer`.
3. Inspect the suspicious timer with `systemctl status <timer>`.