### INFO_LEVEL
**Scenario Title:** Mirai Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network that appears to be part of a Mirai botnet. Your goal is to identify and analyze the malicious activities, understand the infection chain, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate persistence mechanisms.
- Correlate findings to understand the botnet's operation.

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

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will help you identify which services are currently active.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you don't recognize as part of the standard system services.

4. **Check the service details:**
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service you identified. This command will show you the service configuration file, which can provide more information about its behavior.

5. **Examine the service logs:**
   ```bash
   journalctl -u <service_name>
   ```
   This command will display the logs associated with the service, which can help you understand its activity.

6. **Identify the beacon service:**
   Based on the information gathered, identify the service responsible for sending beacon periodically to the C2 Server.

**Hidden Flag:**
The service name is `bot-beacon.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. Use `systemctl cat <service_name>` to inspect the service configuration.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the suspicious service:**
   From the previous task, you should have identified the `bot-beacon.service` as the suspicious service.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   This command will show you the service configuration file.

3. **Examine the ExecStart line:**
   Look for the `ExecStart` line in the service configuration. This line specifies the path of the script launched by the service.

4. **Check the script for the communication port:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the command that establishes the communication with the C2 server. Look for the port number specified in the `nc` (netcat) command.

5. **Determine the communication port:**
   The port number is specified in the `nc` command within the beacon script.

**Hidden Flag:**
The C2 port number is `2222`.

**Hints:**
1. Use `systemctl cat bot-beacon.service` to inspect the service configuration.
2. Look for the `ExecStart` line in the service configuration.
3. Check the beacon script for the port number specified in the `nc` command.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will help you identify which timers are currently active.

3. **Inspect the suspicious timer:**
   Look for any unfamiliar or suspicious timer names. Pay attention to timers with unusual descriptions or those that you don't recognize as part of the standard system timers.

4. **Check the timer details:**
   ```bash
   systemctl cat <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer you identified. This command will show you the timer configuration file, which can provide more information about its behavior.

5. **Examine the timer logs:**
   ```bash
   journalctl -u <timer_name>
   ```
   This command will display the logs associated with the timer, which can help you understand its activity.

6. **Identify the timer responsible for scheduling the beacon service:**
   Based on the information gathered, identify the timer responsible for scheduling the `bot-beacon.service`.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Look for timers with unusual names or descriptions.
3. Use `systemctl cat <timer_name>` to inspect the timer configuration.