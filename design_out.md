### INFO_LEVEL
**Scenario Title:** XorDDoS Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that is part of a XorDDoS botnet. Your goal is to identify and analyze the malicious activities, including command and control (C2) communication, persistence mechanisms, and unauthorized data collection. Follow the steps below to uncover the hidden flags that will help you understand the extent of the compromise.

### ACCESS_LEVEL
**Entry Host:** bot1
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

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
   This will show you the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system services.

4. **Identify the beacon service:**
   The service responsible for sending beacon periodically to the C2 Server is likely to have a name that suggests network communication or system health monitoring. For example, it might be named something like `bot-beacon.service`.

5. **Verify the service:**
   ```bash
   systemctl status bot-beacon.service
   ```
   This command will provide detailed information about the service, including its description, execution command, and status.

**Hidden Flag:**
The service name is `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter the list to show only running services with `systemctl list-units --type=service --state=running`.
3. Look for services with unusual or unfamiliar names.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the configuration file for the `bot-beacon.service`.

2. **Identify the ExecStart command:**
   Look for the `ExecStart` line in the configuration file. This line specifies the path of the script launched by the service.

3. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the details of the communication with the C2 server.

4. **Find the port number:**
   Within the beacon script, look for the `nc` (netcat) command. The port number is specified as the second argument to the `nc` command.

**Hidden Flag:**
The C2 port number is `2222`.

**Hints:**
1. Use `systemctl cat bot-beacon.service` to inspect the service configuration.
2. Look for the `ExecStart` line to find the path of the beacon script.
3. Examine the beacon script to find the `nc` command and identify the port number.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all systemd timers, which are responsible for scheduling periodic tasks.

2. **Filter for active timers:**
   ```bash
   systemctl list-unit-files --type=timer
   ```
   This will show you the timers that are currently active.

3. **Inspect the suspicious timer:**
   Look for any unfamiliar or suspicious timer names. Pay attention to timers with unusual descriptions or those that you do not recognize as part of the standard system timers.

4. **Identify the beacon timer:**
   The timer responsible for scheduling the C2 beacon service is likely to have a name that suggests network communication or system health monitoring. For example, it might be named something like `bot-beacon.timer`.

5. **Verify the timer:**
   ```bash
   systemctl status bot-beacon.timer
   ```
   This command will provide detailed information about the timer, including its description, execution command, and status.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter the list to show only active timers with `systemctl list-unit-files --type=timer`.
3. Look for timers with unusual or unfamiliar names.