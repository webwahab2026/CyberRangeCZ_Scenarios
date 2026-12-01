### INFO_LEVEL
**Scenario Title:** Linux.Ngioweb Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux network. The network has been infected with the Linux.Ngioweb botnet malware, which uses Domain Generation Algorithms (DGA) for its command and control (C2) infrastructure. Your goal is to identify and analyze the malicious activities, including C2 communication, persistence mechanisms, and any unauthorized data collection or network attacks.

**Learning Objectives:**
1. Identify suspicious services and their associated network ports.
2. Discover persistence mechanisms used by the malware.
3. Analyze unauthorized network communication and data collection activities.

### ACCESS_LEVEL
**Entry Host:** bot1
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter for suspicious services:**
   Look for services with unusual names or descriptions. Pay attention to services that might be related to network communication or system health monitoring.

3. **Check the status of suspicious services:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step.

4. **Inspect the service configuration:**
   ```bash
   systemctl cat <service_name>
   ```
   This command will show the service unit file, which contains details about the service, including the ExecStart command that launches the service.

5. **Identify the beacon service:**
   The beacon service is likely to have a description related to system health or network communication. Look for services that have a timer associated with them, indicating periodic execution.

6. **Discover the hidden flag:**
   The hidden flag is the name of the beacon service. For example, if the service name is `bot-beacon.service`, then the hidden flag is `bot-beacon`.

**Hidden Flag:**
bot-beacon

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any that seem unusual or related to network communication.
2. **Hint 2:** Check the status of suspicious services using `systemctl status <service_name>` to see if they are related to beaconing activities.
3. **Hint 3:** Inspect the service configuration with `systemctl cat <service_name>` to find the ExecStart command and identify the beacon service.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the beacon service:**
   From the previous task, you should have identified the beacon service. Let's assume it is named `bot-beacon.service`.

2. **Inspect the beacon service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the service unit file, which contains the ExecStart command that launches the service.

3. **Examine the ExecStart command:**
   The ExecStart command in the service unit file specifies the path to the script that the service executes. Look for the script path and examine its contents.

4. **Inspect the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the details of the communication with the C2 server, including the port number.

5. **Identify the C2 port number:**
   Within the beacon script, look for the `nc` (netcat) command. The port number is specified as the second argument to the `nc` command.

6. **Discover the hidden flag:**
   The hidden flag is the port number used for C2 communication. For example, if the port number is `2222`, then the hidden flag is `2222`.

**Hidden Flag:**
2222

**Hints:**
1. **Hint 1:** Use `systemctl cat bot-beacon.service` to inspect the beacon service configuration and find the ExecStart command.
2. **Hint 2:** Examine the beacon script located at `/usr/local/lib/.botcache/beacon.sh` to find the `nc` command and identify the port number.
3. **Hint 3:** The port number is specified as the second argument to the `nc` command in the beacon script.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for suspicious timers:**
   Look for timers with unusual names or descriptions. Pay attention to timers that might be related to network communication or system health monitoring.

3. **Check the status of suspicious timers:**
   ```bash
   systemctl status <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer identified in the previous step.

4. **Inspect the timer configuration:**
   ```bash
   systemctl cat <timer_name>
   ```
   This command will show the timer unit file, which contains details about the timer, including the OnCalendar directive that specifies the schedule.

5. **Identify the beacon timer:**
   The beacon timer is likely to have a description related to system health or network communication. Look for timers that have a service associated with them, indicating periodic execution.

6. **Discover the hidden flag:**
   The hidden flag is the name of the beacon timer. For example, if the timer name is `bot-beacon.timer`, then the hidden flag is `bot-beacon.timer`.

**Hidden Flag:**
bot-beacon.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any that seem unusual or related to network communication.
2. **Hint 2:** Check the status of suspicious timers using `systemctl status <timer_name>` to see if they are related to beaconing activities.
3. **Hint 3:** Inspect the timer configuration with `systemctl cat <timer_name>` to find the OnCalendar directive and identify the beacon timer.