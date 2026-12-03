### INFO_LEVEL
**Scenario Title:** Mirai Trojan Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host infected with the Mirai trojan. Your goal is to identify the malicious activities, understand the infection vector, and gather evidence for further analysis.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze system logs and configurations to understand persistence mechanisms.
- Investigate network communications to identify command and control (C2) activities.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** User-level access

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity of periodically collecting `/etc/passwd`, home directory listings, and sensitive files, then exfiltrating them to a C2 server.

**Step-by-Step Solution:**
1. **Enumerate Running Services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command lists all running services. Look for any unfamiliar or suspicious service names.

2. **Inspect Service Details:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   This command displays the service unit file for `dvrHelper.service`. Notice that it runs a script located at `/usr/local/lib/.netd/harvester.sh`.

3. **Examine the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   The script collects sensitive information such as `/etc/passwd`, home directory listings, and other sensitive files, then sends them to a C2 server.

4. **Identify the Suspicious Service:**
   The service responsible for the suspicious activity is `dvrHelper.service`.

**Hidden Flag:**
dvrHelper.service

**Hints:**
1. **Hint 1:** Use `systemctl` to list all running services and look for any unfamiliar names.
2. **Hint 2:** Inspect the service unit file for the suspicious service using `systemctl cat <service>`.
3. **Hint 3:** Examine the script executed by the service to understand its behavior.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system for exfiltrating data to a C2 server. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the Service Unit File:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   This command displays the service unit file for `dvrHelper.service`. Notice that it runs a script located at `/usr/local/lib/.netd/harvester.sh`.

2. **Examine the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   The script contains the line `nc -w 10 "$C2" "$PORT"`, where `$PORT` is set to `5556`.

3. **Identify the Communication Port:**
   The network port associated with this communication is `5556`.

**Hidden Flag:**
5556

**Hints:**
1. **Hint 1:** Use `systemctl cat <service>` to inspect the service unit file for the suspicious service.
2. **Hint 2:** Examine the script executed by the service to find the port number used for communication.
3. **Hint 3:** Look for the `nc` command in the script and identify the port number.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the suspicious service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List All Timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all systemd timers. Look for any unfamiliar or suspicious timer names.

2. **Inspect the Timer Unit File:**
   ```bash
   systemctl cat dvrHelper.timer
   ```
   This command displays the timer unit file for `dvrHelper.timer`. Notice that it triggers the `dvrHelper.service` at specified intervals.

3. **Identify the Persistence Mechanism:**
   The timer responsible for recurring unauthorized execution of the suspicious service is `dvrHelper.timer`.

**Hidden Flag:**
dvrHelper.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all systemd timers and look for any unfamiliar names.
2. **Hint 2:** Inspect the timer unit file for the suspicious timer using `systemctl cat <timer>`.
3. **Hint 3:** Examine the timer unit file to understand its relationship with the suspicious service.