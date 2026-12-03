### INFO_LEVEL
**Scenario Title:** Mirai Worm Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Mirai worm infection in a Linux-based IoT network. The worm has compromised multiple hosts and established communication with a command and control (C2) server. Your goal is to identify the compromised hosts, understand the worm's behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify compromised hosts and services.
- Analyze worm behavior and communication patterns.
- Gather evidence for further investigation.

### ACCESS_LEVEL
**Entry Host:** patient-zero
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual CPU-intensive and network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **Access the patient-zero host:**
   ```bash
   ssh cyrano@192.168.90.5
   ```

2. **List all running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```

3. **Identify the suspicious service:**
   Look for a service with an unusual name or description. The suspicious service is likely named `sysnet-monitor.service`.

4. **Verify the suspicious service:**
   ```bash
   systemctl status sysnet-monitor.service
   ```

5. **The hidden flag is the name of the suspicious service:**
   ```bash
   sysnet-monitor.service
   ```

**Hidden Flag:**
sysnet-monitor.service

**Hints:**
1. **Hint 1:** Use `systemctl` to list all running services.
   ```bash
   systemctl list-units --type=service --state=running
   ```

2. **Hint 2:** Look for a service with an unusual name or description.
   ```bash
   systemctl status <service-name>
   ```

3. **Hint 3:** The suspicious service is likely named `sysnet-monitor.service`.
   ```bash
   systemctl status sysnet-monitor.service
   ```

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Access the patient-zero host:**
   ```bash
   ssh cyrano@192.168.90.5
   ```

2. **Inspect the suspicious service configuration:**
   ```bash
   systemctl cat sysnet-monitor.service
   ```

3. **Identify the port number in the service configuration:**
   Look for the `ExecStart` line in the service configuration. The port number is specified in the script path.

4. **The hidden flag is the port number:**
   ```bash
   7777
   ```

**Hidden Flag:**
7777

**Hints:**
1. **Hint 1:** Use `systemctl cat` to inspect the service configuration.
   ```bash
   systemctl cat sysnet-monitor.service
   ```

2. **Hint 2:** Look for the `ExecStart` line in the service configuration.
   ```bash
   systemctl cat sysnet-monitor.service | grep ExecStart
   ```

3. **Hint 3:** The port number is specified in the script path.
   ```bash
   systemctl cat sysnet-monitor.service | grep ExecStart | awk '{print $3}' | awk -F' ' '{print $2}'
   ```

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that a mechanism keeps the beaconing service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **Access the patient-zero host:**
   ```bash
   ssh cyrano@192.168.90.5
   ```

2. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```

3. **Identify the timer responsible for the beaconing service:**
   Look for a timer with a name related to the beaconing service. The timer is likely named `sysnet-monitor.timer`.

4. **Verify the timer configuration:**
   ```bash
   systemctl cat sysnet-monitor.timer
   ```

5. **The hidden flag is the name of the timer:**
   ```bash
   sysnet-monitor.timer
   ```

**Hidden Flag:**
sysnet-monitor.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers` to list all timers.
   ```bash
   systemctl list-timers --all
   ```

2. **Hint 2:** Look for a timer with a name related to the beaconing service.
   ```bash
   systemctl list-timers --all | grep sysnet
   ```

3. **Hint 3:** The timer is likely named `sysnet-monitor.timer`.
   ```bash
   systemctl cat sysnet-monitor.timer
   ```