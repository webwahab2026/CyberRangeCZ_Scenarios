### INFO_LEVEL
**Scenario Title:** Rhombus Botnet Investigation

**Scenario Description:**
You are an incident responder investigating a compromised network. The network has been infected with the Rhombus botnet, which targets Linux VPS and IoT devices. Your task is to investigate the compromised hosts, identify the malicious activities, and gather evidence to understand the botnet's behavior.

**Learning Objectives:**
- Enumerate running and inactive services to identify suspicious activities.
- Investigate systemd service activation and scheduling to identify persistence mechanisms.
- Correlate network listeners, service configurations, and running processes to identify communication ports.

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
   This command will list all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command will show only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as legitimate system services.

4. **Check the service details:**
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service you identified. This command will show the service configuration file, which may reveal more details about its behavior.

5. **Identify the beacon service:**
   The beacon service is likely to have a name that suggests it is related to network communication or system health monitoring. Look for services with names like `bot-beacon.service` or similar.

6. **Verify the service is sending beacons:**
   ```bash
   journalctl -u <service_name> -f
   ```
   This command will show the logs for the service, which may confirm that it is sending beacons to the C2 server.

**Hidden Flag:**
bot-beacon.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.
2. **Hint 2:** Use `systemctl cat <service_name>` to inspect the configuration of the suspicious service and look for any unusual settings or paths.
3. **Hint 3:** Use `journalctl -u <service_name> -f` to monitor the logs of the suspicious service and look for any network communication or beacon activity.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tunap
   ```
   This command will list all listening ports and the processes associated with them.

2. **Identify the suspicious service:**
   Look for any unfamiliar or suspicious processes that are listening on a network port. Pay attention to processes with unusual names or those that you do not recognize as legitimate system processes.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service you identified. This command will show the service configuration file, which may reveal the network port it is using.

4. **Check the ExecStart line:**
   Look for the `ExecStart` line in the service configuration file. This line specifies the path of the script launched by the service. The script may contain the network port used for communication.

5. **Inspect the script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This command will show the contents of the beacon script, which may reveal the network port used for communication with the C2 server.

6. **Identify the C2 port number:**
   Look for the `c2_port` variable or any other reference to a network port in the beacon script. This will be the port number used for communication with the C2 server.

**Hidden Flag:**
2222

**Hints:**
1. **Hint 1:** Use `ss -tunap` to list all listening ports and look for any unfamiliar or suspicious processes.
2. **Hint 2:** Use `systemctl cat <service_name>` to inspect the configuration of the suspicious service and look for the `ExecStart` line.
3. **Hint 3:** Use `cat /usr/local/lib/.botcache/beacon.sh` to inspect the beacon script and look for the `c2_port` variable or any other reference to a network port.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This command will show only the timers that are currently active.

3. **Identify the suspicious timer:**
   Look for any unfamiliar or suspicious timer names. Pay attention to timers with unusual descriptions or those that you do not recognize as legitimate system timers.

4. **Inspect the timer details:**
   ```bash
   systemctl cat <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer you identified. This command will show the timer configuration file, which may reveal more details about its behavior.

5. **Check the OnCalendar line:**
   Look for the `OnCalendar` line in the timer configuration file. This line specifies the schedule for the timer. The schedule may reveal how often the timer triggers the beacon service.

6. **Identify the beacon timer:**
   The beacon timer is likely to have a name that suggests it is related to network communication or system health monitoring. Look for timers with names like `bot-beacon.timer` or similar.

**Hidden Flag:**
bot-beacon.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any unfamiliar or suspicious timer names.
2. **Hint 2:** Use `systemctl cat <timer_name>` to inspect the configuration of the suspicious timer and look for the `OnCalendar` line.
3. **Hint 3:** Look for timers with names like `bot-beacon.timer` or similar, which are likely to be related to the beacon service.