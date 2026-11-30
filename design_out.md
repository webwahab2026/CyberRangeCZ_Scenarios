### INFO_LEVEL
**Scenario Title:** APT28 Jaguar Tooth Backdoor Investigation

**Scenario Description:**
Security monitoring has detected unusual network activity on the target system, potentially indicating a compromise by the APT28 group using the Jaguar Tooth backdoor malware. Your task is to investigate the compromised system, identify the malicious activities, and gather evidence to understand the extent of the intrusion.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Investigate systemd timers and services for unauthorized persistence mechanisms.
- Discover and analyze scripts responsible for data collection and lateral movement.

**Prerequisites:**
- Basic knowledge of Linux commands and system administration.
- Familiarity with systemd services and timers.
- Understanding of network services and ports.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Suspicious C2 Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones. Look for any unfamiliar or suspicious service names.

2. **Check the status of the suspicious service:**
   ```bash
   systemctl status bkd.service
   ```
   This command will provide detailed information about the service, including its description, execution command, and status.

3. **Inspect the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service unit file, which contains the configuration details of the service.

4. **Identify the service responsible for the suspicious activity:**
   From the service configuration, note the service name `bkd.service`.

**Hidden Flag:**
The service name is `bkd.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services and look for any unfamiliar or suspicious service names.

**Hint 2:**
Use `systemctl status <service>` to check the status of a suspicious service and gather more information.

**Hint 3:**
Use `systemctl cat <service>` to inspect the service configuration and understand its behavior.

---

**Task 2: C2 Communication Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the associated processes.

2. **Identify the port used by the suspicious service:**
   From the output of the previous command, look for the port associated with the `bkd.service`.

3. **Inspect the service configuration to confirm the port:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service unit file, which contains the configuration details of the service, including the port number.

4. **Determine the network port associated with the suspicious activity:**
   From the service configuration, note the port number `4444`.

**Hidden Flag:**
The C2 port number is `4444`.

**Hint 1:**
Use `ss -tulnp` to list all listening ports and identify the port used by the suspicious service.

**Hint 2:**
Use `systemctl cat <service>` to inspect the service configuration and confirm the port number.

**Hint 3:**
Look for the `ExecStart` line in the service configuration to find the port number.

---

**Task 3: Persistence Discovery for Data Collection Service**

**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones. Look for any unfamiliar or suspicious timer names.

2. **Check the status of the suspicious timer:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This command will provide detailed information about the timer, including its description, execution command, and status.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This command will display the timer unit file, which contains the configuration details of the timer.

4. **Identify the timer responsible for scheduling the data collection service:**
   From the timer configuration, note the timer name `local-inventory.timer`.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hint 1:**
Use `systemctl list-timers --all` to list all timers and look for any unfamiliar or suspicious timer names.

**Hint 2:**
Use `systemctl status <timer>` to check the status of a suspicious timer and gather more information.

**Hint 3:**
Use `systemctl cat <timer>` to inspect the timer configuration and understand its behavior.