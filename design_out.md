### INFO_LEVEL
**Scenario Title:** Hajime Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a suspected Hajime botnet infection on a Linux-based IoT network. The Hajime botnet is known for targeting Linux IoT devices, spreading through default or weak credentials, and forming a botnet for various malicious activities. Your goal is to identify and analyze the botnet's behavior, communication methods, and persistence mechanisms.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Analyze network communication patterns.
- Investigate persistence mechanisms.
- Correlate findings to understand the botnet's operations.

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
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bot-beacon.service
   ```
   This command will provide details about the service, including its description, execution command, and status.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the service unit file, which contains the service definition and execution details.

4. **Identify the service responsible for beaconing:**
   From the service configuration, note the service name responsible for sending beacon to the C2 server.

**Hidden Flag:**
The service name is `bot-beacon.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.

**Hint 2:**
Check the status of the suspicious service using `systemctl status <service>`.

**Hint 3:**
Inspect the service configuration with `systemctl cat <service>` to understand its behavior and execution details.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tunap
   ```
   This command will list all listening ports and the associated processes.

2. **Identify the process using the suspicious port:**
   Look for the process associated with the `bot-beacon.service` and note the port number it is using.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the service unit file, which contains the service definition and execution details.

4. **Check the beacon script for the port number:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the port number used for communication with the C2 server.

**Hidden Flag:**
The C2 port number is `2222`.

**Hint 1:**
Use `ss -tunap` to list all listening ports and identify the process using the suspicious port.

**Hint 2:**
Inspect the service configuration with `systemctl cat <service>` to understand its behavior and execution details.

**Hint 3:**
Check the beacon script for the port number used for communication with the C2 server.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status bot-beacon.timer
   ```
   This command will provide details about the timer, including its description, execution command, and status.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat bot-beacon.timer
   ```
   This command will display the timer unit file, which contains the timer definition and execution details.

4. **Identify the timer responsible for scheduling the beacon service:**
   From the timer configuration, note the timer name responsible for scheduling the beacon service.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hint 1:**
Use `systemctl list-timers --all` to list all timers and look for any unfamiliar or suspicious timer names.

**Hint 2:**
Check the status of the suspicious timer using `systemctl status <timer>`.

**Hint 3:**
Inspect the timer configuration with `systemctl cat <timer>` to understand its behavior and execution details.