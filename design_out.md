### INFO_LEVEL
**Scenario Title:** XOR.DDoS Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux-based host that is part of a botnet. The botnet is associated with the XOR.DDoS malware family, specifically the Groundhog variant. Your goal is to identify and analyze the malicious activities on the infected host, understand the botnet's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Analyze systemd timers and services to understand persistence mechanisms.
- Investigate unauthorized network communication and data collection activities.

### ACCESS_LEVEL
**Entry Host:** bot1
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Suspicious C2 Beacon Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of all services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command will show all running services. Pay attention to any services with unusual descriptions or those that you do not recognize.

3. **Investigate the suspicious service:**
   ```bash
   systemctl status bot-beacon.service
   ```
   This command will provide detailed information about the `bot-beacon.service`, including its description, status, and the path to the executable script.

4. **Identify the service responsible for beaconing:**
   From the output of the previous command, note the service name `bot-beacon.service`.

**Hidden Flag:**
The hidden flag is the name of the service responsible for beaconing: `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Use `systemctl status <service>` to check the status of a specific service.
3. Look for services with unusual descriptions or those that you do not recognize.

---

### TRAINING_LEVEL
**Task 2: C2 Communication Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the configuration file for the `bot-beacon.service`. Look for the `ExecStart` line, which specifies the path to the script launched by the service.

2. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This command will display the contents of the beacon script. Look for the `nc` (netcat) command, which specifies the port used for communication with the C2 server.

3. **Identify the C2 port:**
   From the output of the previous command, note the port number specified in the `nc` command.

**Hidden Flag:**
The hidden flag is the port number used for C2 communication: `2222`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line in the configuration file.
3. Examine the beacon script to find the port number specified in the `nc` command.

---

### TRAINING_LEVEL
**Task 3: Persistence Discovery for C2 Beaconing Service**

**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones. Look for any timers associated with the `bot-beacon.service`.

2. **Inspect the timer configuration:**
   ```bash
   systemctl cat bot-beacon.timer
   ```
   This command will display the configuration file for the `bot-beacon.timer`. Look for the `OnCalendar` line, which specifies the schedule for the timer.

3. **Identify the timer responsible for scheduling the beacon service:**
   From the output of the previous command, note the timer name `bot-beacon.timer`.

**Hidden Flag:**
The hidden flag is the name of the timer responsible for scheduling the beacon service: `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Use `systemctl cat <timer>` to inspect the timer configuration.
3. Look for the `OnCalendar` line in the configuration file.