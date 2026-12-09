### Scenario: Linux/Remaiten Botnet Investigation

#### INFO_LEVEL
The network has detected unusual outbound traffic from multiple devices. Initial analysis suggests a potential botnet infection. Your task is to investigate the compromised hosts, identify the botnet components, and understand their behavior.

#### ACCESS_LEVEL
You have SSH access to the following hosts with the username `cyrano` and password `cyrano`:
- `bot1` (IP: 192.168.70.10)
- `bot2` (IP: 192.168.70.11)
- `c2-server` (IP: 192.168.70.5)

You can use standard Linux commands and tools for your investigation.

---

### TRAINING_LEVEL 1

#### Task Description
Security monitoring has detected an unusual outbound traffic toward an IP address. Investigate the running services on `bot1` and identify the service responsible for sending periodic beacons to the command-and-control (C2) server.

#### Step-by-Step Solution
1. **SSH into `bot1`:**
   ```bash
   ssh cyrano@192.168.70.10
   ```
   Enter the password `cyrano` when prompted.

2. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   Look for any unfamiliar or suspicious service names.

3. **Check inactive services:**
   ```bash
   systemctl list-units --type=service --state=inactive
   ```
   Identify any services that might be related to the unusual traffic.

4. **Inspect network connections:**
   ```bash
   ss -tunap
   ```
   Look for any connections to external IPs, especially `192.168.70.5`.

5. **Identify the suspicious service:**
   The service responsible for sending periodic beacons is likely named `bot-beacon.service`.

#### Hidden Flag
bot-beacon.service

#### Hints
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar names.
2. **Hint 2:** Check inactive services with `systemctl list-units --type=service --state=inactive` to see if any services might be related to the unusual traffic.
3. **Hint 3:** Use `ss -tunap` to inspect network connections and look for any connections to external IPs, especially `192.168.70.5`.

---

### TRAINING_LEVEL 2

#### Task Description
The previously identified service appears to be involved in unauthorized communication with an external system. Investigate the service on `bot1` and determine the network port associated with this communication.

#### Step-by-Step Solution
1. **SSH into `bot1`:**
   ```bash
   ssh cyrano@192.168.70.10
   ```
   Enter the password `cyrano` when prompted.

2. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon.service
   ```
   Look for the `ExecStart` line to identify the script path.

3. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   Look for the `nc` command to identify the port number.

4. **Identify the C2 port:**
   The port number used for communication with the C2 server is `443`.

#### Hidden Flag
443

#### Hints
1. **Hint 1:** Use `systemctl cat bot-beacon.service` to inspect the service configuration and look for the `ExecStart` line.
2. **Hint 2:** Examine the beacon script at `/usr/local/lib/.botcache/beacon.sh` to find the `nc` command.
3. **Hint 3:** The port number used for communication with the C2 server is specified in the `nc` command.

---

### TRAINING_LEVEL 3

#### Task Description
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity on `bot1`.

#### Step-by-Step Solution
1. **SSH into `bot1`:**
   ```bash
   ssh cyrano@192.168.70.10
   ```
   Enter the password `cyrano` when prompted.

2. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   Look for any timers related to the `bot-beacon.service`.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat bot-beacon.timer
   ```
   Verify the timer's schedule and associated service.

4. **Identify the timer name:**
   The timer responsible for scheduling the C2 beacon service is `bot-beacon.timer`.

#### Hidden Flag
bot-beacon.timer

#### Hints
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers and look for any related to `bot-beacon.service`.
2. **Hint 2:** Inspect the timer configuration with `systemctl cat bot-beacon.timer` to verify the schedule and associated service.
3. **Hint 3:** The timer name is `bot-beacon.timer`.