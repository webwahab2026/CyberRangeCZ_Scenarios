### INFO_LEVEL
**Scenario Title:** Mirai Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network infected with the Mirai botnet. Your goal is to identify and analyze the malicious activities, understand the botnet's behavior, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate persistence mechanisms.
- Gather evidence for further remediation.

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
   This command will list all services, including inactive ones.

2. **Identify suspicious services:**
   Look for services with unusual names or descriptions. Pay attention to services that might be related to network communication.

3. **Check the status of suspicious services:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step.

4. **Investigate the service configuration:**
   ```bash
   systemctl cat <service_name>
   ```
   This command will show the service configuration file, which might reveal more details about its behavior.

5. **Identify the beacon service:**
   Look for a service that is responsible for sending periodic beacons to the C2 server. This service might have a name related to "beacon" or "health check."

6. **Hidden Flag:**
   The hidden flag is the name of the beacon service. For example, if the service name is `bot-beacon.service`, the hidden flag is `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions related to network communication.
3. Use `systemctl status <service_name>` to check the status of suspicious services.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the beacon service:**
   From the previous task, you should have identified the beacon service. Let's assume it is named `bot-beacon.service`.

2. **Check the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will show the service configuration file.

3. **Look for the ExecStart directive:**
   In the service configuration file, look for the `ExecStart` directive. This directive specifies the path of the script launched by the service.

4. **Inspect the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This command will display the contents of the beacon script.

5. **Identify the communication port:**
   In the beacon script, look for the port number used for communication with the C2 server. This is typically specified in a command like `nc -w 5 <c2_host> <c2_port>`.

6. **Hidden Flag:**
   The hidden flag is the port number used for communication with the C2 server. For example, if the port number is `2222`, the hidden flag is `2222`.

**Hints:**
1. Use `systemctl cat <service_name>` to inspect the service configuration.
2. Look for the `ExecStart` directive in the service configuration file.
3. Inspect the beacon script to find the communication port.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Identify suspicious timers:**
   Look for timers with unusual names or descriptions. Pay attention to timers that might be related to the beacon service.

3. **Check the status of suspicious timers:**
   ```bash
   systemctl status <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer identified in the previous step.

4. **Investigate the timer configuration:**
   ```bash
   systemctl cat <timer_name>
   ```
   This command will show the timer configuration file, which might reveal more details about its behavior.

5. **Identify the beacon timer:**
   Look for a timer that is responsible for scheduling the beacon service. This timer might have a name related to "beacon" or "health check."

6. **Hidden Flag:**
   The hidden flag is the name of the beacon timer. For example, if the timer name is `bot-beacon.timer`, the hidden flag is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Look for timers with unusual names or descriptions related to the beacon service.
3. Use `systemctl status <timer_name>` to check the status of suspicious timers.