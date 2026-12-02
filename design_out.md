### INFO_LEVEL
**Scenario Title:** Sofacy Fysbis Backdoor Investigation

**Scenario Description:**
You are an incident responder investigating a compromised Linux host infected with the Sofacy Fysbis backdoor. Your task is to analyze the compromised system, identify the malicious activities, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Analyze network communication for signs of command and control (C2) activity.
- Investigate persistence mechanisms used by the malware.
- Discover lateral movement activities.

**Scenario Complexity:** Intermediate

**Scenario Type:** Exercise

**Scenario Duration:** 60 minutes

### ACCESS_LEVEL
**Access Information:**
- **Entry Host:** target
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

**Network Topology:**
- **target (192.168.50.5)**
- **next-target (192.168.50.6)**
- **c2-server (192.168.40.5)**

**Tools Available:**
- Standard Linux command-line tools
- Systemd service management tools
- Network analysis tools (e.g., ss, tcpdump)

### TRAINING_LEVEL
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Inspect the suspicious service:**
   ```bash
   systemctl status systemkernelservicedefender.service
   ```
   This command provides detailed information about the `systemkernelservicedefender.service`, including its description, execution command, and status.

4. **Check the service configuration:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This command displays the service unit file, which contains the service definition and configuration.

5. **Identify the service responsible for the suspicious activity:**
   From the service configuration, you can see that `systemkernelservicedefender.service` is responsible for the suspicious activity.

**Hidden Flag:**
systemkernelservicedefender.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services, including inactive ones.
2. **Hint 2:** Filter the list to show only running services using `systemctl list-units --type=service --state=running`.
3. **Hint 3:** Inspect the suspicious service using `systemctl status systemkernelservicedefender.service` and `systemctl cat systemkernelservicedefender.service`.

### TRAINING_LEVEL
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **List all listening ports:**
   ```bash
   ss -tulnp
   ```
   This command lists all listening ports and the associated processes.

2. **Identify the port used by the suspicious service:**
   From the output of the previous command, you can see that `systemkernelservicedefender.service` is listening on port 80.

3. **Verify the port configuration:**
   ```bash
   systemctl cat systemkernelservicedefender.service
   ```
   This command shows the service unit file, which confirms that the service is configured to listen on port 80.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** Use `ss -tulnp` to list all listening ports and the associated processes.
2. **Hint 2:** Identify the port used by the suspicious service from the output of the previous command.
3. **Hint 3:** Verify the port configuration using `systemctl cat systemkernelservicedefender.service`.

### TRAINING_LEVEL
**Task Description:**
System information appears to be collected automatically without an authorized administrative purpose. Investigate the host and identify the service responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all timers, including inactive ones.

2. **Identify the timer responsible for the data collection:**
   From the output of the previous command, you can see that `local-inventory.timer` is responsible for periodically executing the `local-inventory.service`.

3. **Inspect the timer configuration:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This command displays the timer unit file, which contains the timer definition and configuration.

4. **Inspect the service configuration:**
   ```bash
   systemctl cat local-inventory.service
   ```
   This command displays the service unit file, which contains the service definition and configuration.

5. **Identify the service responsible for the data collection:**
   From the service configuration, you can see that `local-inventory.service` is responsible for collecting system information.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers --all` to list all timers, including inactive ones.
2. **Hint 2:** Identify the timer responsible for the data collection from the output of the previous command.
3. **Hint 3:** Inspect the timer and service configurations using `systemctl cat local-inventory.timer` and `systemctl cat local-inventory.service`.