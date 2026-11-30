### INFO_LEVEL
**Scenario Title:** Linux.Ngioweb Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux network. The network has been infected with the Linux.Ngioweb botnet, which is known to implant into WordPress web servers and run as a rotating proxy node. Your mission is to identify and analyze the malicious activities on the infected hosts.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Discover persistence mechanisms used by the malware.
- Analyze network communication patterns to identify command and control (C2) activities.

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
   This command will provide details about the service, including its description and the path to the executable script.

3. **Inspect the service unit file:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the contents of the service unit file, which includes the ExecStart directive pointing to the beacon script.

4. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the logic for sending beacons to the C2 server. The service name is mentioned in the script.

**Hidden Flag:**
The service name is `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Check the status of the suspicious service with `systemctl status <service>`.
3. Inspect the service unit file with `systemctl cat <service>`.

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
   ```bash
   ss -tnp | grep <port>
   ```
   Replace `<port>` with the port number identified in the previous step. This command will show the process using that port.

3. **Inspect the service unit file for the suspicious service:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the contents of the service unit file, which includes the ExecStart directive pointing to the beacon script.

4. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the logic for sending beacons to the C2 server. The port number is mentioned in the script.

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
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status bot-beacon.timer
   ```
   This command will provide details about the timer, including its description and the path to the associated service.

3. **Inspect the timer unit file:**
   ```bash
   systemctl cat bot-beacon.timer
   ```
   This command will display the contents of the timer unit file, which includes the OnCalendar directive specifying the schedule.

4. **Examine the associated service:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will display the contents of the service unit file, which includes the ExecStart directive pointing to the beacon script.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Check the status of the suspicious timer with `systemctl status <timer>`.
3. Inspect the timer unit file with `systemctl cat <timer>`.