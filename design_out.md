### INFO_LEVEL
**Scenario Title:** Mirai Worm Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Mirai worm infection in your organization's network. The worm has compromised multiple Linux-based IoT devices, including IP cameras and routers. Your goal is to identify the extent of the infection, understand the worm's behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify compromised hosts and the worm's propagation mechanism.
- Analyze the worm's behavior, including its command and control (C2) communication and persistence mechanisms.
- Gather evidence of the infection for further forensic analysis.

### ACCESS_LEVEL
**Entry Host:**
- **Hostname:** patient-zero
- **Username:** cyrano
- **Password:** cyrano
- **IP Address:** 192.168.90.5

**Access Method:**
SSH access is available to the entry host. Use the provided credentials to log in and begin your investigation.

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all running and inactive services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display a list of all services, including their state (running, inactive, etc.).

2. **Identify unfamiliar or suspicious services:**
   Look for services with unusual names or descriptions. Pay particular attention to services that are running or enabled but do not correspond to known legitimate services.

3. **Inspect the suspicious service:**
   ```bash
   systemctl status sysnet-monitor.service
   ```
   This command will provide detailed information about the service, including its description, execution command, and status.

4. **Examine the service unit file:**
   ```bash
   systemctl cat sysnet-monitor.service
   ```
   This command will display the contents of the service unit file, which includes the path to the executable script and other configuration details.

5. **Identify the service name:**
   From the service unit file, note the service name, which is `sysnet-monitor.service`.

**Hidden Flag:**
sysnet-monitor.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services and look for unfamiliar or suspicious entries.
2. Inspect the status of the suspicious service using `systemctl status <service>` to gather more information.
3. Examine the service unit file with `systemctl cat <service>` to identify the service name and other configuration details.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat sysnet-monitor.service
   ```
   This command will display the contents of the service unit file, which includes the path to the executable script.

2. **Examine the executable script:**
   ```bash
   cat /opt/.worm/beacon.sh
   ```
   This command will display the contents of the script, which includes the port number used for communication.

3. **Identify the communication port:**
   Look for the `C2_PORT` variable in the script. The port number is `7777`.

**Hidden Flag:**
7777

**Hints:**
1. Use `systemctl cat <service>` to inspect the service unit file and identify the path to the executable script.
2. Examine the script with `cat <script>` to find the `C2_PORT` variable and determine the communication port.
3. Look for network-related configurations in the script that indicate the port used for communication.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display a list of all timers, including their state and the services they trigger.

2. **Identify the timer associated with the suspicious service:**
   Look for a timer that triggers the `sysnet-monitor.service`. The timer name is `sysnet-monitor.timer`.

3. **Inspect the timer unit file:**
   ```bash
   systemctl cat sysnet-monitor.timer
   ```
   This command will display the contents of the timer unit file, which includes the schedule and the service it triggers.

4. **Identify the timer name:**
   From the timer unit file, note the timer name, which is `sysnet-monitor.timer`.

**Hidden Flag:**
sysnet-monitor.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers and look for the one associated with the suspicious service.
2. Inspect the timer unit file with `systemctl cat <timer>` to gather more information about its schedule and the service it triggers.
3. Identify the timer name from the unit file and note it as the hidden flag.