### INFO_LEVEL
**Scenario Title:** Mirai Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised network infected with the Mirai botnet variant known as Linux/Mirai-Hilix. This malware targets Realtek and Huawei routers using default credentials and exploits vulnerabilities to deliver payloads. It employs various DDoS attack methods and communicates with C2 servers to receive commands and updates.

Your mission is to investigate the compromised hosts, identify the malicious activities, and gather evidence to understand the extent of the infection.

### ACCESS_LEVEL
**Entry Host:** bot1
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for sending beacon periodically to the C2 Server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bot-beacon-Hilix.x86.elf.service
   ```
   This command will provide details about the service, including its description and the path to the executable script.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.x86.elf.service
   ```
   This command will display the service unit file, which contains the ExecStart directive pointing to the beacon script.

4. **Identify the beacon script:**
   The ExecStart directive in the service unit file points to the beacon script located at `/usr/local/lib/.botcache/beacon.sh`.

**Hidden Flag:**
The service name is `bot-beacon-Hilix.x86.elf.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Check the status of suspicious services with `systemctl status <service>`.
3. Inspect the service configuration with `systemctl cat <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the beacon service configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.x86.elf.service
   ```
   This command will display the service unit file, which contains the ExecStart directive pointing to the beacon script.

2. **Examine the beacon script:**
   ```bash
   cat /usr/local/lib/.botcache/beacon.sh
   ```
   This script contains the network communication details, including the port number used to connect to the C2 server.

3. **Identify the C2 port:**
   The beacon script contains the line `nc -w 5 {{ c2_host | quote }} {{ c2_port | int }}`, where `{{ c2_port | int }}` is the port number.

**Hidden Flag:**
The C2 port number is `44382`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Examine the beacon script located at `/usr/local/lib/.botcache/beacon.sh`.
3. Look for the `nc` command in the script to find the port number.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the C2 beacon service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status bot-beacon-Hilix.x86.elf.timer
   ```
   This command will provide details about the timer, including its description and the path to the associated service.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat bot-beacon-Hilix.x86.elf.timer
   ```
   This command will display the timer unit file, which contains the scheduling details.

**Hidden Flag:**
The timer name is `bot-beacon-Hilix.x86.elf.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Check the status of suspicious timers with `systemctl status <timer>`.
3. Inspect the timer configuration with `systemctl cat <timer>`.