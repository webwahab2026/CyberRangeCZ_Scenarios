### INFO_LEVEL
**Scenario Title:** Rhombus Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a suspected Rhombus botnet infection on a compromised Linux host. The Rhombus botnet is known to target VPS and IoT devices, acting as a dropper for additional malware payloads. Your goal is to identify and analyze the malicious activities associated with this botnet.

**Learning Objectives:**
- Identify suspicious services and their associated network communications.
- Discover persistence mechanisms used by the botnet.
- Analyze system logs to understand the botnet's behavior.

### ACCESS_LEVEL
**Entry Host:** bot1
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
#### Task 1: Suspicious C2 Beacon Service Discovery
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter for suspicious services:**
   Look for services with unusual names or descriptions. Pay attention to services that might be related to network communication or system health monitoring.

3. **Check the status of suspicious services:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step.

4. **Identify the beacon service:**
   The beacon service is likely to have a name related to system health or network diagnostics. Look for services that are periodically activated.

5. **Verify the service's execution:**
   ```bash
   systemctl cat <service_name>
   ```
   This command will show the service configuration, including the ExecStart command that launches the service.

6. **Discover the hidden flag:**
   The hidden flag is the name of the beacon service. For example, if the service name is `bot-beacon-RHOMBUS.service`, the hidden flag is `bot-beacon-RHOMBUS`.

**Hidden Flag:**
bot-beacon-RHOMBUS

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any that seem unusual or related to network communication.
2. **Hint 2:** Check the status of suspicious services using `systemctl status <service_name>` to see if they are periodically activated.
3. **Hint 3:** The beacon service is likely to have a name related to system health or network diagnostics. Look for services that are periodically activated and have unusual descriptions.

#### Task 2: C2 Communication Discovery (Port)
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the beacon service:**
   From Task 1, you should have identified the beacon service. Let's assume it is named `bot-beacon-RHOMBUS.service`.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon-RHOMBUS.service
   ```
   This command will display the service configuration, including the ExecStart command.

3. **Locate the beacon script:**
   The ExecStart command in the service configuration points to a script. Note the path to this script.

4. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the details of the communication with the C2 server.

5. **Identify the C2 port:**
   Look for the `c2_port` variable in the beacon script. This variable specifies the port used for communication with the C2 server.

6. **Discover the hidden flag:**
   The hidden flag is the port number used for C2 communication. For example, if the port is `2222`, the hidden flag is `2222`.

**Hidden Flag:**
2222

**Hints:**
1. **Hint 1:** Use `systemctl cat <service_name>` to inspect the service configuration and identify the beacon script.
2. **Hint 2:** Examine the beacon script to find the `c2_port` variable, which specifies the port used for communication with the C2 server.
3. **Hint 3:** The port number is likely to be a standard or non-standard port. Look for any unusual ports in the beacon script.

#### Task 3: Persistence Discovery for C2 Beaconing Service
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Identify the timer associated with the beacon service:**
   Look for timers with names related to the beacon service. The timer name is likely to be similar to the service name but with a `.timer` suffix.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat <timer_name>
   ```
   Replace `<timer_name>` with the name of the timer identified in the previous step.

4. **Verify the timer's execution:**
   The timer configuration will show the schedule and the service it activates. Ensure that it matches the beacon service identified in Task 1.

5. **Discover the hidden flag:**
   The hidden flag is the name of the timer. For example, if the timer name is `bot-beacon-RHOMBUS.timer`, the hidden flag is `bot-beacon-RHOMBUS.timer`.

**Hidden Flag:**
bot-beacon-RHOMBUS.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any that seem related to the beacon service.
2. **Hint 2:** Inspect the timer configuration using `systemctl cat <timer_name>` to verify that it activates the beacon service.
3. **Hint 3:** The timer name is likely to be similar to the service name but with a `.timer` suffix. Look for timers with names related to system health or network diagnostics.