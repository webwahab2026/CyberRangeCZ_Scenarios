### INFO_LEVEL
**Scenario Title:** Mirai Trojan Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host infected with the Mirai trojan. Your goal is to identify the malicious activities, understand the infection vector, and gather evidence for further analysis.

**Learning Objectives:**
- Enumerate running services to identify suspicious activities.
- Investigate systemd services and timers for persistence mechanisms.
- Analyze network communication to identify command and control (C2) servers.
- Gather evidence of the initial compromise and malware deployment.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Suspicious Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity of periodically collecting sensitive files and exfiltrating them to a C2 server.

**Step-by-Step Solution:**
1. **Enumerate Running Services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command lists all running services on the system.

2. **Identify Suspicious Services:**
   Look for services with unusual names or descriptions. Pay attention to services that might be related to network diagnostics or data collection.

3. **Inspect the Suspicious Service:**
   ```bash
   systemctl status dvrHelper.service
   ```
   This command provides detailed information about the `dvrHelper.service`, including its description, execution command, and status.

4. **Examine the Service Configuration:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   This command displays the configuration file for the `dvrHelper.service`, revealing the path to the script it executes.

5. **Analyze the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   This command shows the contents of the script, confirming its role in collecting and exfiltrating data.

**Hidden Flag:**
The hidden flag is the name of the suspicious service: `dvrHelper.service`

**Hints:**
1. Use `systemctl list-units --type=service --state=running` to list all running services.
2. Look for services with unusual names or descriptions related to network diagnostics or data collection.
3. Use `systemctl status <service>` to inspect the suspicious service and `systemctl cat <service>` to examine its configuration.

---

### TRAINING_LEVEL
**Task 2: Communication Port Discovery**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system for exfiltrating data to a C2 server. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the Suspicious Service:**
   From Task 1, we identified the suspicious service as `dvrHelper.service`.

2. **Inspect the Service Configuration:**
   ```bash
   systemctl cat dvrHelper.service
   ```
   This command displays the configuration file for the `dvrHelper.service`, revealing the path to the script it executes.

3. **Analyze the Script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   This command shows the contents of the script, which includes the port number used for communication with the C2 server.

4. **Extract the Port Number:**
   Look for the line in the script that specifies the port number, such as:
   ```bash
   PORT="5556"
   ```

**Hidden Flag:**
The hidden flag is the port number used for communication: `5556`

**Hints:**
1. Use `systemctl cat dvrHelper.service` to inspect the service configuration.
2. Look for the path to the script executed by the service.
3. Use `cat /usr/local/lib/.netd/harvester.sh` to analyze the script and identify the port number.

---

### TRAINING_LEVEL
**Task 3: Persistence Mechanism Discovery**

**Task Description:**
Investigators suspect that a mechanism keeps the suspicious service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List All Timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all systemd timers, which are used to schedule periodic tasks.

2. **Identify the Relevant Timer:**
   Look for a timer associated with the suspicious service `dvrHelper.service`. The timer name is typically related to the service name.

3. **Inspect the Timer Configuration:**
   ```bash
   systemctl cat dvrHelper.timer
   ```
   This command displays the configuration file for the `dvrHelper.timer`, revealing its schedule and the service it triggers.

4. **Verify the Timer Status:**
   ```bash
   systemctl status dvrHelper.timer
   ```
   This command provides detailed information about the timer, including its next run time and status.

**Hidden Flag:**
The hidden flag is the name of the timer responsible for the persistence mechanism: `dvrHelper.timer`

**Hints:**
1. Use `systemctl list-timers --all` to list all systemd timers.
2. Look for a timer associated with the suspicious service `dvrHelper.service`.
3. Use `systemctl cat dvrHelper.timer` to inspect the timer configuration and `systemctl status dvrHelper.timer` to verify its status.