### INFO_LEVEL
**Scenario Title:** Mirai Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network that has been infected with the Mirai botnet variant known as Linux/Mirai-Hilix. This malware targets Realtek and Huawei routers using default credentials to gain access and employs various DDoS attack methods. Your goal is to identify and analyze the malicious activities on the infected hosts.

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

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including those that are inactive or failed.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will show you the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any services with unusual names or descriptions. For example, you might find a service named `bot-beacon-Hilix.sh.service`.

4. **Check the service details:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.service
   ```
   This will display the service configuration file, which includes the `ExecStart` path.

5. **Identify the beacon service:**
   The service responsible for sending beacon periodically to the C2 Server is `bot-beacon-Hilix.sh.service`.

**Hidden Flag:**
bot-beacon-Hilix.sh.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services, including inactive ones.
2. **Hint 2:** Filter the list to show only running services using `systemctl list-units --type=service --state=running`.
3. **Hint 3:** Look for services with unusual names or descriptions. Use `systemctl cat <service>` to inspect the service details.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Identify the suspicious service:**
   From the previous task, you identified the service `bot-beacon-Hilix.sh.service`.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.service
   ```
   This will show you the `ExecStart` path, which is the script responsible for the beaconing activity.

3. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the details of the communication with the C2 server.

4. **Find the port number:**
   Look for the `c2_port` variable in the beacon script. The port number is `80`.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** Use `systemctl cat <service>` to inspect the service configuration and find the `ExecStart` path.
2. **Hint 2:** Examine the beacon script located at `/usr/local/lib/.botcache/beacon.sh`.
3. **Hint 3:** Look for the `c2_port` variable in the beacon script to find the communication port.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including those that are inactive.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will show you the timers that are currently active.

3. **Inspect the suspicious timer:**
   Look for any timers with unusual names or descriptions. For example, you might find a timer named `bot-beacon-Hilix.sh.timer`.

4. **Check the timer details:**
   ```bash
   systemctl cat bot-beacon-Hilix.sh.timer
   ```
   This will display the timer configuration file, which includes the `OnCalendar` schedule.

5. **Identify the timer responsible for scheduling the beacon service:**
   The timer responsible for scheduling the C2 beacon service is `bot-beacon-Hilix.sh.timer`.

**Hidden Flag:**
bot-beacon-Hilix.sh.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers, including inactive ones.
2. **Hint 2:** Filter the list to show only active timers using `systemctl list-timers --state=active`.
3. **Hint 3:** Look for timers with unusual names or descriptions. Use `systemctl cat <timer>` to inspect the timer details.