### INFO_LEVEL
**Scenario Title:** BiBi-Linux Wiper Malware Investigation

**Scenario Description:**
Security monitoring systems have detected unusual activity on the workstation host in your network. Initial analysis suggests the presence of the BiBi-Linux wiper malware, known for deleting files and data on infected systems. Your task is to investigate the compromised workstation, identify the malware's activities, and determine how it was deployed and spread within the network.

**Learning Objectives:**
- Enumerate and analyze running services to identify suspicious activities.
- Investigate network communication to uncover unauthorized connections.
- Examine system logs and artifacts to trace the malware's deployment and spread.
- Understand the persistence mechanisms used by the malware.

**Prerequisites:**
- Basic knowledge of Linux command line.
- Familiarity with systemd service management.
- Understanding of network communication and security logs.

---

### ACCESS_LEVEL
**Entry Host:** workstation
**Username:** cyrano
**Password:** cyrano

**Access Method:**
SSH into the workstation host using the provided credentials.

**Initial Investigation:**
Start by checking the system logs and running services to identify any unusual activities.

---

### TRAINING_LEVEL
**Task 1: Suspicious Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity that enumerated, zeroed, and renamed the company files on the workstation.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter for inactive services:**
   ```bash
   systemctl list-units --type=service --state=inactive
   ```
   Look for any services that are not commonly associated with standard system operations.

3. **Identify the suspicious service:**
   Pay attention to services with unusual names or descriptions. In this case, the service named `disk-maintenance.service` stands out as it is not a standard system service.

4. **Verify the service details:**
   ```bash
   systemctl cat disk-maintenance.service
   ```
   This command will show the service configuration, confirming its suspicious nature.

**Hidden Flag:**
The name of the suspicious service is `disk-maintenance.service`.

**Hint 1:**
Use `systemctl` commands to list all services, including inactive ones.

**Hint 2:**
Look for services with unusual names or descriptions that do not match standard system services.

**Hint 3:**
The suspicious service is related to disk maintenance, which is not a typical system service.

---

### TRAINING_LEVEL
**Task 2: Communication Port Discovery**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat disk-maintenance.service
   ```
   This will show the `ExecStart` line, which specifies the path to the script launched by the service.

2. **Inspect the script:**
   ```bash
   cat /usr/local/sbin/disk-maintenance
   ```
   Look for the `C2_HOST` and `C2_PORT` variables within the script. The `C2_PORT` variable contains the port number used for communication.

3. **Verify the port:**
   ```bash
   ss -tulnp | grep <port_number>
   ```
   This command will confirm that the port is actively listening.

**Hidden Flag:**
The network port used for communication is `4444`.

**Hint 1:**
Use `systemctl cat` to inspect the service configuration and identify the script path.

**Hint 2:**
Look for `C2_PORT` within the script to find the communication port.

**Hint 3:**
Use `ss -tulnp` to verify that the port is actively listening.

---

### TRAINING_LEVEL
**Task 3: Persistence Mechanism Discovery**

**Task Description:**
Investigators suspect that a mechanism keeps the suspicious service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will display all timers, including inactive ones.

2. **Identify the relevant timer:**
   Look for timers associated with the `disk-maintenance.service`. In this case, the timer named `disk-maintenance.timer` is responsible for triggering the service.

3. **Verify the timer details:**
   ```bash
   systemctl cat disk-maintenance.timer
   ```
   This command will show the timer configuration, confirming its role in maintaining the service's persistence.

**Hidden Flag:**
The timer responsible for the persistence mechanism is `disk-maintenance.timer`.

**Hint 1:**
Use `systemctl list-timers --all` to list all timers, including inactive ones.

**Hint 2:**
Look for timers associated with the `disk-maintenance.service`.

**Hint 3:**
Use `systemctl cat` to inspect the timer configuration and confirm its role in maintaining the service's persistence.

---