### INFO_LEVEL
**Scenario Title:** Sofacy Fysbis Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux system infected with the Sofacy Fysbis backdoor. Your goal is to identify and analyze the malicious activities, understand the backdoor's behavior, and gather evidence for further remediation.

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

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will show you the services that are currently running.

3. **Check service details:**
   ```bash
   systemctl status ksysdefd.service
   ```
   This command provides detailed information about the `ksysdefd.service`, including its description, execution command, and status.

4. **Identify the suspicious service:**
   The `ksysdefd.service` appears to be suspicious due to its unusual name and description.

**Hidden Flag:**
The service name is `ksysdefd.service`.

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
   systemctl cat ksysdefd.service
   ```
   This command will display the configuration file for the `ksysdefd.service`.

2. **Inspect the ExecStart line:**
   Look for the `ExecStart` line in the configuration file. It should contain the port number used by the service.

3. **Verify the port with network tools:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the associated processes.

4. **Identify the port:**
   The `ExecStart` line in the `ksysdefd.service` configuration shows that the service is listening on port `80`.

**Hidden Flag:**
The C2 port number is `80`.

**Hints:**
1. Use `systemctl cat <service>` to inspect the service configuration.
2. Look for the `ExecStart` line to find the port number.
3. Verify the port with `ss -tulnp`.

### TRAINING_LEVEL 3
**Task Description:**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command will list all timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This will show you the timers that are currently active.

3. **Check timer details:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This command provides detailed information about the `local-inventory.timer`, including its description, execution command, and status.

4. **Identify the suspicious timer:**
   The `local-inventory.timer` appears to be responsible for collecting system information periodically.

**Hidden Flag:**
The timer name is `local-inventory.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Filter for active timers using `systemctl list-timers --state=active`.
3. Check the status of suspicious timers with `systemctl status <timer>`.