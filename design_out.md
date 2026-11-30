### INFO_LEVEL
**Scenario Title:** Sofacy Fysbis Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that appears to be infected with the Sofacy Fysbis backdoor. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Analyze network communication for signs of command and control (C2) activity.
- Investigate persistence mechanisms used by the backdoor.
- Discover lateral movement activities.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL 1
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will list all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will help you identify which services are currently active.

3. **Check service details:**
   ```bash
   systemctl status systemkernelservicedefender.service
   ```
   This command provides detailed information about the suspicious service, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The service `systemkernelservicedefender.service` appears to be unusual and could be the one responsible for the suspicious activity.

**Hidden Flag:**
The hidden flag is the name of the suspicious service: `systemkernelservicedefender.service`

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Filter for running services using `systemctl list-units --type=service --state=running`.
3. Check the status of suspicious services with `systemctl status <service>`.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Check the service configuration:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This command will display the service unit file, which contains the configuration details.

2. **Identify the port in the ExecStart command:**
   The ExecStart command in the service unit file specifies the port number as an argument. Look for the port number in the command.

3. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners and their associated ports. Confirm that the port identified in the service configuration is listed here.

**Hidden Flag:**
The hidden flag is the port number used by the suspicious service: `80`

**Hints:**
1. Use `systemctl cat <service>` to view the service configuration.
2. Look for the port number in the ExecStart command.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all systemd timers, which are responsible for scheduling services to run periodically.

2. **Identify the timer associated with the suspicious service:**
   Look for a timer that references the suspicious service `systemkernelservicedefender.service`.

3. **Check the timer details:**
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command provides detailed information about the timer, including its schedule and the service it triggers.

**Hidden Flag:**
The hidden flag is the name of the timer responsible for scheduling the suspicious service: `lab-checkin.timer`

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Identify the timer associated with the suspicious service.
3. Check the timer details with `systemctl cat <timer>`.