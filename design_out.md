### INFO_LEVEL
**Scenario Title:** KAITEN Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux network. The network has been infected with the KAITEN botnet malware, which is known to establish command-and-control (C2) connections and perform network activities. Your goal is to identify and analyze the malicious activities on the infected hosts.

**Learning Objectives:**
- Identify suspicious services and their associated ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate network communication patterns to uncover C2 connections.

### ACCESS_LEVEL
**Entry Host:**
- Hostname: bot1
- Username: cyrano
- Password: cyrano
- Access Method: SSH

**Network Topology:**
- bot1 (192.168.70.10)
- bot2 (192.168.70.11)
- c2-server (192.168.70.5)
- victim (192.168.80.100)

### TRAINING_LEVEL
#### Task 1: Suspicious C2 Beacon Service Discovery
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones.

2. **Identify suspicious services:**
   Look for services with unusual names or descriptions. Pay attention to services that might be related to network communication.

3. **Check the status of suspicious services:**
   ```bash
   systemctl status <service_name>
   ```
   Replace `<service_name>` with the name of the suspicious service identified in the previous step.

4. **Identify the C2 beacon service:**
   The service responsible for sending beacon to the C2 server is likely to have a name related to "beacon" or "health check". In this case, the service name is `bot-beacon-bot1.service`.

**Hidden Flag:**
bot-beacon-bot1.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services.
2. **Hint 2:** Look for services with names that include "beacon" or "health check".
3. **Hint 3:** Use `systemctl status <service_name>` to check the status of suspicious services.

#### Task 2: C2 Communication Discovery (Port)
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the C2 beacon service:**
   ```bash
   systemctl cat bot-beacon-bot1.service
   ```
   This command will show the service definition, including the ExecStart line.

2. **Identify the communication port:**
   The ExecStart line in the service definition specifies the path of the script launched by the service. Check the script to find the communication port with the C2 server.

3. **Check the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   Look for the `c2_port` variable in the script.

4. **Determine the C2 port:**
   The port number is specified in the `c2_port` variable. In this case, the port number is `8080`.

**Hidden Flag:**
8080

**Hints:**
1. **Hint 1:** Use `systemctl cat <service_name>` to inspect the service definition.
2. **Hint 2:** Look for the ExecStart line in the service definition.
3. **Hint 3:** Check the beacon script for the `c2_port` variable.

#### Task 3: Persistence Discovery for C2 Beaconing Service
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Identify suspicious timers:**
   Look for timers with unusual names or descriptions. Pay attention to timers that might be related to the C2 beacon service.

3. **Check the status of suspicious timers:**
   ```bash
   systemctl status <timer_name>
   ```
   Replace `<timer_name>` with the name of the suspicious timer identified in the previous step.

4. **Identify the persistence timer:**
   The timer responsible for scheduling the C2 beacon service is likely to have a name related to "beacon" or "health check". In this case, the timer name is `bot-beacon-bot1.timer`.

**Hidden Flag:**
bot-beacon-bot1.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers.
2. **Hint 2:** Look for timers with names that include "beacon" or "health check".
3. **Hint 3:** Use `systemctl status <timer_name>` to check the status of suspicious timers.