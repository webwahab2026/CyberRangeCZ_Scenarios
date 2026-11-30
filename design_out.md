### INFO_LEVEL
**Scenario Title:** The Supreme Backdoor Factory Investigation

**Scenario Description:**
Security monitoring has detected unusual network activity involving a compromised host. Your task is to investigate the suspicious behavior, identify the malicious components, and determine the extent of the compromise. The malware involved is known as "The Supreme Backdoor Factory," which uses malicious GitHub accounts and repositories to deliver payloads. It involves network activity with URLs and dynamic DNS services.

**Learning Objectives:**
- Enumerate running and inactive services to identify suspicious activity.
- Correlate network listeners, service configurations, and running processes to identify communication ports.
- Investigate systemd service activation and scheduling to identify persistence mechanisms.
- Detect unauthorized remote file transfers and identify the source and destination of suspicious activity.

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

3. **Identify the service responsible for the suspicious activity:**
   From the status output, note the service name `bkd.service`.

**Hidden Flag:**
The service name is `bkd.service`.

**Hint 1:**
Use `systemctl list-units --type=service --all` to list all services.

**Hint 2:**
Check the status of the suspicious service using `systemctl status <service>`.

**Hint 3:**
Look for unfamiliar or suspicious service names in the list.

---

**Task 2: C2 Communication Discovery (Port)**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service configuration file, which includes the `ExecStart` command.

2. **Identify the port number in the `ExecStart` command:**
   The `ExecStart` command in the service configuration file specifies the port number as an argument to `ncat`.

3. **Verify the port number:**
   ```bash
   ss -tulnp | grep ncat
   ```
   This command will show the network connections associated with `ncat` and confirm the port number.

**Hidden Flag:**
The C2 port number is `4444`.

**Hint 1:**
Use `systemctl cat <service>` to inspect the service configuration.

**Hint 2:**
Look for the `ExecStart` command in the service configuration file.

**Hint 3:**
Verify the port number using `ss -tulnp | grep ncat`.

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

2. **Inspect the timer configuration:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This command will display the timer configuration file, which includes the `OnUnitActiveSec` and `Unit` fields.

3. **Identify the timer responsible for scheduling the data collection service:**
   From the timer configuration file, note the timer name `local-inventory.timer`.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hint 1:**
Use `systemctl list-timers --all` to list all timers.

**Hint 2:**
Inspect the timer configuration using `systemctl cat <timer>`.

**Hint 3:**
Look for the `OnUnitActiveSec` and `Unit` fields in the timer configuration file.