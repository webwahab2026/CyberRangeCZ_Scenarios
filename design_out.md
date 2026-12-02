### INFO_LEVEL
**Scenario Title:** KAITEN Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux network. Initial monitoring has detected unusual network activity and suspicious services running on multiple hosts. Your objective is to identify and analyze the malicious activities associated with the KAITEN botnet.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Discover persistence mechanisms used by the malware.
- Analyze systemd timers and services to understand the malware's behavior.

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

2. **Filter running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will show only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as legitimate system services.

4. **Check the service details:**
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service you identified. This will display the service configuration file, which may contain clues about its behavior.

5. **Identify the beacon service:**
   The beacon service is likely to have a name that suggests it is related to network communication or system health monitoring. Look for services with names like `bot-beacon.service` or similar.

6. **Verify the service:**
   ```bash
   systemctl status <service_name>
   ```
   This will provide additional information about the service, including its status and recent logs.

7. **Discover the hidden flag:**
   The hidden flag is the name of the beacon service. For example, if the service name is `bot-beacon.service`, the hidden flag would be `bot-beacon`.

**Hidden Flag:**
bot-beacon

**Hints:**
1. **Hint 1:**
   Use `systemctl list-units --type=service --all` to list all services and look for any that seem unusual or out of place.

2. **Hint 2:**
   Filter the list of services to show only running services using `systemctl list-units --type=service --state=running`. This will help narrow down your search.

3. **Hint 3:**
   Inspect the details of the suspicious service using `systemctl cat <service_name>`. Look for any clues in the configuration file that indicate it is related to network communication or system health monitoring.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the beacon service:**
   From the previous task, you should have identified the beacon service. Let's assume it is named `bot-beacon.service`.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This will display the service configuration file.

3. **Locate the ExecStart directive:**
   In the service configuration file, look for the `ExecStart` directive. This specifies the path of the script launched by the service.

4. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This will display the contents of the beacon script. Look for the `nc` (netcat) command, which is used for network communication.

5. **Identify the port number:**
   In the `nc` command, the port number is specified after the hostname or IP address. For example, `nc -w 5 c2-server 8080` indicates that the port number is `8080`.

6. **Discover the hidden flag:**
   The hidden flag is the port number used for the beacon communication. In this example, the hidden flag would be `8080`.

**Hidden Flag:**
8080

**Hints:**
1. **Hint 1:**
   Use `systemctl cat bot-beacon.service` to inspect the service configuration file and locate the `ExecStart` directive.

2. **Hint 2:**
   Examine the beacon script using `cat /usr/local/lib/.botcache/beacon.sh`. Look for the `nc` command, which is used for network communication.

3. **Hint 3:**
   In the `nc` command, the port number is specified after the hostname or IP address. Identify the port number used for the beacon communication.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all systemd timers, including inactive ones.

2. **Filter active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will show only the timers that are currently active.

3. **Identify the suspicious timer:**
   Look for any unfamiliar or suspicious timer names. Pay attention to timers with names that suggest they are related to network communication or system health monitoring.

4. **Inspect the timer details:**
   ```bash
   systemctl cat <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer you identified. This will display the timer configuration file, which may contain clues about its behavior.

5. **Verify the timer:**
   ```bash
   systemctl status <timer_name>
   ```
   This will provide additional information about the timer, including its status and recent logs.

6. **Discover the hidden flag:**
   The hidden flag is the name of the timer responsible for scheduling the beacon service. For example, if the timer name is `bot-beacon.timer`, the hidden flag would be `bot-beacon.timer`.

**Hidden Flag:**
bot-beacon.timer

**Hints:**
1. **Hint 1:**
   Use `systemctl list-timers --all` to list all timers and look for any that seem unusual or out of place.

2. **Hint 2:**
   Filter the list of timers to show only active timers using `systemctl list-timers --state=active`. This will help narrow down your search.

3. **Hint 3:**
   Inspect the details of the suspicious timer using `systemctl cat <timer_name>`. Look for any clues in the configuration file that indicate it is related to scheduling the beacon service.