### Scenario: Linux/Remaiten Botnet Investigation

#### INFO_LEVEL
The Linux/Remaiten botnet is a sophisticated malware targeting routers and IoT devices. It combines capabilities of Tsunami (Kaiten) and Gafgyt with improvements and new features. The botnet performs telnet scanning to spread, guessing login credentials from an embedded list. It establishes command-and-control (C2) communication and can perform lateral movement within the network. Your task is to investigate the compromised hosts, identify the malicious activities, and gather evidence for incident response.

#### ACCESS_LEVEL
You have SSH access to the following hosts with the username `cyrano` and password `cyrano`:
- **bot1**: 192.168.70.10
- **bot2**: 192.168.70.11
- **c2-server**: 192.168.70.5

You can use standard Linux commands and tools to investigate the hosts. Ensure you document your findings and preserve evidence for further analysis.

---

### TRAINING_LEVEL 1

#### Task Description
Security monitoring has detected an unusual outbound traffic toward an IP address. Investigate the running services on **bot1** and identify the service responsible for sending periodic flood traffic to the target.

#### Step-by-Step Solution
1. **List all services**:
   ```bash
   systemctl list-units --type=service --all
   ```
   Look for any unfamiliar or suspicious service names.

2. **Check inactive services**:
   ```bash
   systemctl list-units --type=service --state=inactive
   ```
   Identify any services that might be related to the unusual traffic.

3. **Inspect network connections**:
   ```bash
   ss -tunap
   ```
   Look for any connections to the target IP address (192.168.80.100) on port 8888.

4. **Investigate the suspicious service**:
   ```bash
   systemctl cat bot-flood.service
   ```
   Examine the service configuration to understand its behavior.

5. **Check the service status**:
   ```bash
   systemctl status bot-flood.service
   ```
   Verify if the service is active and running.

6. **Identify the service name**:
   The service responsible for the flood traffic is named `bot-flood.service`.

**Hidden Flag**
bot-flood.service

#### Hints
1. **Hint 1**: Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar names.
2. **Hint 2**: Use `ss -tunap` to inspect network connections and identify any unusual traffic.
3. **Hint 3**: Use `systemctl cat <service>` to inspect the configuration of the suspicious service.

---

### TRAINING_LEVEL 2

#### Task Description
The previously identified service appears to be involved in unauthorized communication with an external system. Investigate the service on **bot1** and determine the network port associated with this communication.

#### Step-by-Step Solution
1. **Inspect the service configuration**:
   ```bash
   systemctl cat bot-flood.service
   ```
   Look for the `ExecStart` line to identify the script path.

2. **Examine the script**:
   ```bash
   cat /usr/local/lib/.botcache/flood.sh
   ```
   Identify the port number used for communication.

3. **Verify the port**:
   ```bash
   ss -tnp | grep <port>
   ```
   Confirm the port is actively used by the service.

4. **Identify the port number**:
   The port number used for the flood traffic is `8888`.

**Hidden Flag**
8888

#### Hints
1. **Hint 1**: Use `systemctl cat bot-flood.service` to inspect the service configuration and find the script path.
2. **Hint 2**: Use `cat /usr/local/lib/.botcache/flood.sh` to examine the script and identify the port number.
3. **Hint 3**: Use `ss -tnp | grep <port>` to verify the port is actively used by the service.

---

### TRAINING_LEVEL 3

#### Task Description
Investigators suspect that the flood service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity on **bot1**.

#### Step-by-Step Solution
1. **List all timers**:
   ```bash
   systemctl list-timers --all
   ```
   Look for any timers related to the flood service.

2. **Inspect the timer configuration**:
   ```bash
   systemctl cat bot-flood.timer
   ```
   Examine the timer configuration to understand its behavior.

3. **Check the timer status**:
   ```bash
   systemctl status bot-flood.timer
   ```
   Verify if the timer is active and running.

4. **Identify the timer name**:
   The timer responsible for scheduling the flood service is named `bot-flood.timer`.

**Hidden Flag**
bot-flood.timer

#### Hints
1. **Hint 1**: Use `systemctl list-timers --all` to list all timers and look for any related to the flood service.
2. **Hint 2**: Use `systemctl cat bot-flood.timer` to inspect the timer configuration.
3. **Hint 3**: Use `systemctl status bot-flood.timer` to verify if the timer is active and running.