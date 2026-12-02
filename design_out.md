### INFO_LEVEL
**Scenario Title:** Mirai Trojan Investigation

**Scenario Description:**
You are an incident responder investigating a compromised Linux system infected with the Mirai trojan. Your task is to analyze the system, identify the malicious activities, and gather evidence to understand the extent of the compromise.

**Learning Objectives:**
- Enumerate running services to identify suspicious activities.
- Investigate systemd services and timers to uncover persistence mechanisms.
- Analyze network communication to determine C2 server connections.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Level:** User

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity of periodically collecting `/etc/passwd`, home directory listings, and sensitive files, then exfiltrating them to a C2 server.

**Step-by-Step Solution:**
1. **Enumerate Running Services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   Look for unfamiliar or suspicious service names.

2. **Inspect Service Details:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   This will show the service definition, including the script it executes.

3. **Analyze the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   The script will reveal that it collects sensitive information and sends it to a C2 server.

4. **Identify the Service Name:**
   The service name is `dvrHelper.service`.

**Hidden Flag:**
dvrHelper.service

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services and look for unfamiliar names.
2. Inspect the service details with `systemctl cat <service>` to understand its functionality.
3. Check the script executed by the service to confirm its malicious behavior.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system for exfiltrating data to a C2 server. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the Service Definition:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   Look for the `ExecStart` line to identify the script being executed.

2. **Analyze the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   The script will show the port number used for communication with the C2 server.

3. **Identify the Port Number:**
   The port number is `5556`.

**Hidden Flag:**
5556

**Hints:**
1. Use `systemctl cat dvrHelper.service` to find the script path.
2. Examine the script with `cat /usr/local/lib/.netd/harvester.sh` to locate the port number.
3. The port number is specified in the script as the destination port for the `nc` command.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the Credential Harvester Service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List All Timers:**
   ```bash
   systemctl list-timers --all
   ```
   Look for timers associated with the `dvrHelper.service`.

2. **Inspect the Timer Details:**
   ```bash
   systemctl cat dvrHelper.timer
   ```
   This will show the timer definition and its schedule.

3. **Identify the Timer Name:**
   The timer name is `dvrHelper.timer`.

**Hidden Flag:**
dvrHelper.timer

**Hints:**
1. Use `systemctl list-timers --all` to list all timers and look for those related to the service.
2. Inspect the timer details with `systemctl cat <timer>` to understand its schedule.
3. The timer name is the same as the service name with `.timer` appended.