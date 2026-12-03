### INFO_LEVEL
**Scenario Title:** KrustyLoader Investigation

**Scenario Description:**
You are an incident responder investigating a potential compromise involving the KrustyLoader malware. This Rust-based malware is known to download and execute a Sliver backdoor. Your task is to analyze the victim machine, identify the malicious activities, and gather evidence to understand the extent of the compromise.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate persistence mechanisms.
- Reconstruct the initial compromise vector.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that periodically sends a message to a server.

**Step-by-Step Solution:**
1. **List all running and inactive services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including those that are inactive or failed.

2. **Identify the suspicious service:**
   Look for services with unusual names or descriptions. Pay particular attention to services that are not part of the standard system services.

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status session-mgr.timer
   ```
   This command will provide details about the service, including its execution history and any errors.

4. **Examine the service configuration:**
   ```bash
   systemctl cat session-mgr.timer
   ```
   This command will display the configuration file for the service, which may contain clues about its behavior.

5. **Identify the service responsible for the suspicious activity:**
   The service name is `session-mgr.timer`.

**Hidden Flag:**
session-mgr.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services.
2. **Hint 2:** Look for services with unusual names or descriptions.
3. **Hint 3:** Use `systemctl status <service>` to check the status of a suspicious service.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Examine the service configuration:**
   ```bash
   systemctl cat session-mgr.timer
   ```
   This command will display the configuration file for the service.

2. **Identify the script executed by the service:**
   Look for the `ExecStart` directive in the service configuration. This directive specifies the path to the script launched by the payload dropper service.

3. **Examine the script:**
   ```bash
   cat /tmp/.session/rat.sh
   ```
   This command will display the contents of the script, which may contain the port number used for communication.

4. **Identify the network port:**
   The port number is `6060`.

**Hidden Flag:**
6060

**Hints:**
1. **Hint 1:** Use `systemctl cat <service>` to examine the service configuration.
2. **Hint 2:** Look for the `ExecStart` directive in the service configuration.
3. **Hint 3:** Use `cat <script>` to examine the script executed by the service.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that a mechanism keeps the RAT beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including those that are inactive or failed.

2. **Identify the timer responsible for the suspicious activity:**
   Look for timers with unusual names or descriptions. Pay particular attention to timers that are not part of the standard system timers.

3. **Check the status of the suspicious timer:**
   ```bash
   systemctl status session-mgr.timer
   ```
   This command will provide details about the timer, including its execution history and any errors.

4. **Examine the timer configuration:**
   ```bash
   systemctl cat session-mgr.timer
   ```
   This command will display the configuration file for the timer, which may contain clues about its behavior.

5. **Identify the timer responsible for the suspicious activity:**
   The timer name is `session-mgr.timer`.

**Hidden Flag:**
session-mgr.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers.
2. **Hint 2:** Look for timers with unusual names or descriptions.
3. **Hint 3:** Use `systemctl status <timer>` to check the status of a suspicious timer.