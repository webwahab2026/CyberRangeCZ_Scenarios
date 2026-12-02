### INFO_LEVEL
**Scenario Title:** KrustyLoader Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a potential compromise involving the KrustyLoader malware on a Linux system. KrustyLoader is a Rust-based malware linked to Ivanti ConnectSecure compromises and is designed to download and execute a Sliver backdoor. Your mission is to identify and analyze the malicious activities associated with this malware.

**Learning Objectives:**
- Identify suspicious services and their associated activities.
- Determine the network port used for communication with the command and control (C2) server.
- Investigate the persistence mechanism used by the malware.
- Analyze the initial compromise and deployment of the malware.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends a message to a server.

**Step-by-Step Solution:**
1. **List all running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command will list all running services on the system.

2. **List all inactive services:**
   ```bash
   systemctl list-units --type=service --state=inactive
   ```
   This command will list all inactive services on the system.

3. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers on the system, which can help identify services that run periodically.

4. **Identify the suspicious service:**
   Look for any unfamiliar or suspicious service names, especially those with unusual descriptions or startup behavior. Pay particular attention to services that might be related to network communication or periodic tasks.

5. **Check the status of the suspicious service:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous steps. This command will provide detailed information about the service, including its execution path and any recent logs.

6. **Examine the service configuration:**
   ```bash
   systemctl cat <service_name>
   ```
   This command will display the service unit file, which contains the configuration details, including the ExecStart command that specifies the path to the script launched by the payload dropper service.

7. **Identify the service name:**
   From the service unit file, note the service name, which is the hidden flag.

**Hidden Flag:**
session-mgr.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services, both running and inactive.
2. **Hint 2:** Look for services with unusual names or descriptions that might indicate malicious activity.
3. **Hint 3:** Use `systemctl status <service_name>` to check the status of a suspicious service and examine its execution path and logs.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the suspicious service:**
   From the previous task, you should have identified the suspicious service named `session-mgr.service`.

2. **Check the status of the service:**
   ```bash
   systemctl status session-mgr.service
   ```
   This command will provide detailed information about the service, including its execution path and any recent logs.

3. **Examine the service configuration:**
   ```bash
   systemctl cat session-mgr.service
   ```
   This command will display the service unit file, which contains the configuration details, including the ExecStart command that specifies the path to the script launched by the payload dropper service.

4. **Inspect the script:**
   ```bash
   cat /tmp/.session/rat.sh
   ```
   This command will display the contents of the script, which includes the port number used for communication with the C2 server.

5. **Identify the port number:**
   Look for the port number specified in the script, which is the hidden flag.

**Hidden Flag:**
6060

**Hints:**
1. **Hint 1:** Use `systemctl status session-mgr.service` to check the status of the suspicious service and examine its execution path and logs.
2. **Hint 2:** Use `systemctl cat session-mgr.service` to display the service unit file and identify the ExecStart command.
3. **Hint 3:** Use `cat /tmp/.session/rat.sh` to inspect the script and find the port number used for communication with the C2 server.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the RAT beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers on the system, which can help identify the mechanism responsible for recurring unauthorized execution of the miner service.

2. **Identify the suspicious timer:**
   Look for any unfamiliar or suspicious timer names, especially those with unusual descriptions or startup behavior. Pay particular attention to timers that might be related to network communication or periodic tasks.

3. **Check the status of the suspicious timer:**
   ```bash
   systemctl status <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer identified in the previous steps. This command will provide detailed information about the timer, including its execution path and any recent logs.

4. **Examine the timer configuration:**
   ```bash
   systemctl cat <timer_name>
   ```
   This command will display the timer unit file, which contains the configuration details, including the OnCalendar command that specifies the schedule for the timer.

5. **Identify the timer name:**
   From the timer unit file, note the timer name, which is the hidden flag.

**Hidden Flag:**
session-mgr.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers on the system and identify any suspicious timers.
2. **Hint 2:** Use `systemctl status <timer_name>` to check the status of a suspicious timer and examine its execution path and logs.
3. **Hint 3:** Use `systemctl cat <timer_name>` to display the timer unit file and identify the OnCalendar command that specifies the schedule for the timer.