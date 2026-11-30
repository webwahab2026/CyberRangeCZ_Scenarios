### INFO_LEVEL
**Scenario Title:** AirDropBot Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network infected with the AirDropBot botnet. This malware targets IoT devices and is designed to create malicious processes, connect to a command and control (C2) server, and perform DDoS attacks. Your mission is to identify and analyze the malicious activities on the infected hosts.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Discover persistence mechanisms used by the malware.
- Analyze systemd timers and services to understand the malware's behavior.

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
   This command will display all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bot-beacon-cloudprocess.service
   ```
   This command will provide details about the service, including its description and the path to the executable script.

3. **Inspect the service unit file:**
   ```bash
   systemctl cat bot-beacon-cloudprocess.service
   ```
   This command will show the contents of the service unit file, which includes the ExecStart directive pointing to the script responsible for the beaconing activity.

4. **Identify the service name:**
   The service name is `bot-beacon-cloudprocess.service`.

**Hidden Flag:**
The hidden flag is `bot-beacon-cloudprocess.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Check the status of suspicious services with `systemctl status <service>`.
3. Inspect the service unit file with `systemctl cat <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service unit file:**
   ```bash
   systemctl cat bot-beacon-cloudprocess.service
   ```
   This command will show the contents of the service unit file, which includes the ExecStart directive pointing to the script responsible for the beaconing activity.

2. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the command used to connect to the C2 server. Look for the `nc` (netcat) command and the port number specified.

3. **Identify the C2 port number:**
   The port number is `455`.

**Hidden Flag:**
The hidden flag is `455`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service unit file.
2. Examine the beacon script to find the port number used for communication.
3. Look for the `nc` command in the script.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status bot-beacon-cloudprocess.timer
   ```
   This command will provide details about the timer, including its description and the path to the associated service.

3. **Inspect the timer unit file:**
   ```bash
   systemctl cat bot-beacon-cloudprocess.timer
   ```
   This command will show the contents of the timer unit file, which includes the OnCalendar directive specifying the schedule.

4. **Identify the timer name:**
   The timer name is `bot-beacon-cloudprocess.timer`.

**Hidden Flag:**
The hidden flag is `bot-beacon-cloudprocess.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Check the status of suspicious timers with `systemctl status <timer>`.
3. Inspect the timer unit file with `systemctl cat <timer>`.