### INFO_LEVEL

**Scenario Title:** Mirai-Fbot Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network infected with the Mirai-Fbot botnet. Your goal is to identify and analyze the botnet's command-and-control (C2) communication, persistence mechanisms, and attack activities. The scenario involves investigating multiple hosts to gather evidence and understand the botnet's behavior.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate network communication patterns.
- Discover and analyze malicious scripts and their functions.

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
   systemctl status bot-beacon.service
   ```
   This command will provide details about the service, including its description, execution command, and status.

3. **Inspect the service unit file:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will show the contents of the service unit file, which includes the ExecStart command that launches the service.

4. **Analyze the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script is responsible for sending beacon messages to the C2 server. Examine its contents to understand its behavior.

**Hidden Flag:**
The service name is `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Check the status of suspicious services with `systemctl status <service>`.
3. Inspect the service unit file with `systemctl cat <service>`.

### TRAINING_LEVEL 2

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tunap
   ```
   This command will display all listening ports and the associated processes.

2. **Identify the process using the suspicious port:**
   ```bash
   ss -tnp | grep <port>
   ```
   Replace `<port>` with the port number identified in the previous step. This command will show the process using that port.

3. **Inspect the service unit file for the suspicious service:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will show the contents of the service unit file, which includes the ExecStart command that launches the service.

4. **Analyze the beacon script to find the C2 port:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   Look for the `c2_port` variable in the script to determine the network port used for C2 communication.

**Hidden Flag:**
The C2 port number is `2222`.

**Hints:**
1. Use `ss -tunap` to list all listening ports.
2. Identify the process using the suspicious port with `ss -tnp | grep <port>`.
3. Inspect the service unit file with `systemctl cat <service>`.

### TRAINING_LEVEL 3

**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all systemd timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all systemd timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status bot-beacon.timer
   ```
   This command will provide details about the timer, including its description, execution command, and status.

3. **Inspect the timer unit file:**
   ```bash
   systemctl cat bot-beacon.timer
   ```
   This command will show the contents of the timer unit file, which includes the OnCalendar directive that specifies the schedule for the timer.

4. **Analyze the timer unit file to understand its behavior:**
   ```bash
   cat /etc/systemd/system/bot-beacon.timer
   ```
   This file contains the configuration for the timer, including the schedule and the service it triggers.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all systemd timers.
2. Check the status of suspicious timers with `systemctl status <timer>`.
3. Inspect the timer unit file with `systemctl cat <timer>`.