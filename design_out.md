### INFO_LEVEL
**Scenario Title:** Mirai Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network infected with the Mirai botnet variant known as Linux/Mirai-Hilix. This malware targets Realtek and Huawei routers using default credentials and exploits vulnerabilities to deliver payloads. It employs various DDoS attack methods and communicates with C2 servers for further instructions.

Your mission is to investigate the compromised hosts, identify the malicious activities, and gather evidence to understand the extent of the infection.

**Learning Objectives:**
- Enumerate running services to identify suspicious activities.
- Investigate network communication to discover C2 beaconing.
- Analyze systemd timers to uncover persistence mechanisms.
- Correlate evidence to understand the botnet's behavior.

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
   systemctl status bot-beacon-Hilix.sh.service
   ```
   This command will provide details about the service, including its description and the path to the executable script.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.service
   ```
   This command will show the service unit file, which contains the ExecStart directive pointing to the beacon script.

4. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script is responsible for sending beacon messages to the C2 server. The hidden flag is the name of this service.

**Hidden Flag:**
`bot-beacon-Hilix.sh.service`

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. Use `systemctl status <service>` to check the status of a suspicious service.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tunap
   ```
   This command will display all listening ports and the processes using them. Look for any unfamiliar or suspicious ports.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.service
   ```
   This command will show the service unit file, which contains the ExecStart directive pointing to the beacon script.

3. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script is responsible for sending beacon messages to the C2 server. The hidden flag is the port number used for communication.

**Hidden Flag:**
`2222`

**Hints:**
1. Use `ss -tunap` to list all listening ports.
2. Look for ports with unfamiliar or suspicious processes.
3. Use `systemctl cat <service>` to inspect the service configuration.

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
   systemctl status bot-beacon-Hilix.sh.timer
   ```
   This command will provide details about the timer, including its description and the path to the service it triggers.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.timer
   ```
   This command will show the timer unit file, which contains the OnCalendar directive specifying the schedule.

**Hidden Flag:**
`bot-beacon-Hilix.sh.timer`

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Look for timers with unusual names or descriptions.
3. Use `systemctl status <timer>` to check the status of a suspicious timer.