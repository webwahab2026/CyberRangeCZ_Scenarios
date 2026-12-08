### Scenario: Linux/Remaiten Botnet Investigation

#### INFO_LEVEL
The Linux/Remaiten botnet is a sophisticated malware family that targets routers and IoT devices. It combines capabilities of Tsunami (Kaiten) and Gafgyt, with improvements and new features. The botnet uses telnet scanning to infect new victims and carries downloader executables for common architectures in embedded Linux devices. It is known for its command-and-control (C2) capabilities, lateral movement, and persistence mechanisms.

Your task is to investigate a compromised network where Linux/Remaiten has been detected. You will need to identify the malicious services, their communication patterns, and persistence mechanisms to understand the extent of the infection and plan for remediation.

#### ACCESS_LEVEL
- **Entry Host**: bot1
- **Username**: cyrano
- **Password**: cyrano
- **Access Method**: SSH

#### TRAINING_LEVEL
1. **Task Description**
   Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

2. **Step-by-Step Solution**
   - **Step 1**: List all systemd services to identify suspicious ones.
     ```bash
     systemctl list-units --type=service --all
     ```
   - **Step 2**: Check the status of all services to find any unusual or unfamiliar services.
     ```bash
     systemctl list-units --type=service --state=running
     ```
   - **Step 3**: Look for services with unusual names or descriptions that might indicate malicious activity.
     ```bash
     systemctl list-units --type=service --state=inactive
     ```
   - **Step 4**: Identify the service named `bot-beacon.service` as the suspicious service responsible for beaconing to the C2 server.
     ```bash
     systemctl status bot-beacon.service
     ```
   - **Hidden Flag**: The hidden flag is the name of the suspicious service: `bot-beacon.service`

3. **Hidden Flag**
   `bot-beacon.service`

4. **Hints**
   - **Hint 1**: Use `systemctl list-units --type=service --all` to list all services and look for any unusual or unfamiliar names.
   - **Hint 2**: Check the status of all running services using `systemctl list-units --type=service --state=running` to identify any suspicious services.
   - **Hint 3**: The suspicious service is named `bot-beacon.service`. Use `systemctl status bot-beacon.service` to verify its status and behavior.

#### TRAINING_LEVEL
1. **Task Description**
   An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

2. **Step-by-Step Solution**
   - **Step 1**: Inspect the service configuration to find the network port used for communication.
     ```bash
     systemctl cat bot-beacon.service
     ```
   - **Step 2**: Check the ExecStart line in the service configuration to identify the script responsible for the communication.
     ```bash
     systemctl show bot-beacon.service -p ExecStart
     ```
   - **Step 3**: Examine the script specified in the ExecStart line to find the network port.
     ```bash
     cat /usr/local/lib/.botcache/beacon.sh
     ```
   - **Step 4**: Identify the network port `443` used for communication with the C2 server.
     ```bash
     grep -E "nc -w 5 [^ ]+ [0-9]+" /usr/local/lib/.botcache/beacon.sh
     ```
   - **Hidden Flag**: The hidden flag is the network port used for communication: `443`

3. **Hidden Flag**
   `443`

4. **Hints**
   - **Hint 1**: Use `systemctl cat bot-beacon.service` to inspect the service configuration and identify the script responsible for communication.
   - **Hint 2**: Check the ExecStart line in the service configuration using `systemctl show bot-beacon.service -p ExecStart` to find the script path.
   - **Hint 3**: Examine the script specified in the ExecStart line using `cat /usr/local/lib/.botcache/beacon.sh` to find the network port used for communication.

#### TRAINING_LEVEL
1. **Task Description**
   Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

2. **Step-by-Step Solution**
   - **Step 1**: List all systemd timers to identify the one responsible for scheduling the beacon service.
     ```bash
     systemctl list-timers --all
     ```
   - **Step 2**: Check the status of the timer to understand its scheduling behavior.
     ```bash
     systemctl status bot-beacon.timer
     ```
   - **Step 3**: Inspect the timer configuration to confirm its association with the beacon service.
     ```bash
     systemctl cat bot-beacon.timer
     ```
   - **Step 4**: Identify the timer named `bot-beacon.timer` as the component responsible for scheduling the beacon service.
     ```bash
     systemctl show bot-beacon.timer -p Unit
     ```
   - **Hidden Flag**: The hidden flag is the name of the timer: `bot-beacon.timer`

3. **Hidden Flag**
   `bot-beacon.timer`

4. **Hints**
   - **Hint 1**: Use `systemctl list-timers --all` to list all systemd timers and look for the one associated with the beacon service.
   - **Hint 2**: Check the status of the timer using `systemctl status bot-beacon.timer` to understand its scheduling behavior.
   - **Hint 3**: Inspect the timer configuration using `systemctl cat bot-beacon.timer` to confirm its association with the beacon service. The timer name is `bot-beacon.timer`.