### INFO_LEVEL
**Scenario Title:** Remaiten Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a suspected Remaiten botnet infection on a network. The botnet targets routers and IoT devices, performing telnet scanning to infect new victims and transferring appropriate downloaders based on the victim device's platform. Your goal is to identify and analyze the malicious activities on the compromised hosts.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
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
   This command will display all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will show you the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system services.

4. **Check the service details:**
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service you identified. This command will show you the service configuration file, which can provide more information about its behavior.

5. **Examine the service logs:**
   ```bash
   journalctl -u <service_name>
   ```
   This command will display the logs for the suspicious service, which can help you understand its activities.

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

4. **Inspect the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the details of the communication with the C2 server.

5. **Identify the communication port:**
   Within the beacon script, look for the port number used for communication with the C2 server.

**Hidden Flag:**
The C2 port number is `443`.

**Hints:**
1. Use `systemctl cat bot-beacon.service` to inspect the service configuration.
2. Look for the `ExecStart` line in the service configuration.
3. Inspect the beacon script to find the communication port.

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
   This will show you the timers that are currently active.

3. **Inspect the suspicious timer:**
   Look for any unfamiliar or suspicious timer names. Pay attention to timers with unusual descriptions or those that you do not recognize as part of the standard system timers.

4. **Check the timer details:**
   ```bash
   systemctl cat <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer you identified. This command will show you the timer configuration file, which can provide more information about its behavior.

5. **Examine the timer logs:**
   ```bash
   journalctl -u <timer_name>
   ```
   This command will display the logs for the suspicious timer, which can help you understand its activities.

6. **Identify the timer responsible for scheduling the beacon service:**
   Based on the information gathered, identify the timer responsible for scheduling the C2 beacon service.

**Hidden Flag:**
The timer name is `bot-beacon.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Look for timers with unusual names or descriptions.
3. Use `systemctl cat <timer_name>` to inspect the timer configuration.