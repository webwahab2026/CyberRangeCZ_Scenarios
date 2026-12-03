### INFO_LEVEL
**Scenario Title:** PACHA Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux server infected with the PACHA backdoor. The malware is known to involve coinminers, iptables rules, and network activity with multiple IP addresses and URLs. Your goal is to identify and analyze the suspicious activities, determine the extent of the compromise, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their associated network ports.
- Analyze systemd timers and services for persistence mechanisms.
- Investigate lateral movement activities and file transfers.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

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

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status bkd.service
   ```
   This command provides detailed information about the `bkd.service`, including its description, execution command, and status.

4. **Identify the network port associated with the service:**
   ```bash
   systemctl cat bkd.service
   ```
   This command displays the service unit file, which contains the `ExecStart` command. The port number is specified as an argument in this command.

5. **Verify the port with network listeners:**
   ```bash
   ss -tulnp
   ```
   This command lists all network listeners and confirms the port number identified in the previous step.

**Hidden Flag:**
80

**Hints:**
1. **Hint 1:** Use `systemctl` commands to list all services and filter for running services.
2. **Hint 2:** Check the status of the suspicious service using `systemctl status <service>`.
3. **Hint 3:** Examine the service unit file with `systemctl cat <service>` to find the port number.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   This command lists all systemd timers, including inactive ones.

2. **Filter for active timers:**
   ```bash
   systemctl list-timers --state=active
   ```
   This command shows only the timers that are currently active.

3. **Check the status of the suspicious timer:**
   ```bash
   systemctl status local-inventory.timer
   ```
   This command provides detailed information about the `local-inventory.timer`, including its schedule and associated service.

4. **Examine the timer unit file:**
   ```bash
   systemctl cat local-inventory.timer
   ```
   This command displays the timer unit file, which contains the scheduling information and the unit it triggers.

**Hidden Flag:**
local-inventory.timer

**Hints:**
1. **Hint 1:** Use `systemctl list-timers` to list all timers and filter for active timers.
2. **Hint 2:** Check the status of the suspicious timer using `systemctl status <timer>`.
3. **Hint 3:** Examine the timer unit file with `systemctl cat <timer>` to find the scheduling information.

### TRAINING_LEVEL
**Task Description:**
Unusual file synchronization activity has been detected between systems in the environment. Investigate the compromised host to identify the component responsible for transferring files to another host.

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

3. **Check the status of the suspicious service:**
   ```bash
   systemctl status payload-transfer.service
   ```
   This command provides detailed information about the `payload-transfer.service`, including its description, execution command, and status.

4. **Examine the service unit file:**
   ```bash
   systemctl cat payload-transfer.service
   ```
   This command displays the service unit file, which contains the `ExecStart` command and other relevant details.

5. **Verify network connections:**
   ```bash
   ss -tnp
   ```
   This command lists all network connections and confirms the service's involvement in file transfer activities.

**Hidden Flag:**
payload-transfer.service

**Hints:**
1. **Hint 1:** Use `systemctl` commands to list all services and filter for running services.
2. **Hint 2:** Check the status of the suspicious service using `systemctl status <service>`.
3. **Hint 3:** Examine the service unit file with `systemctl cat <service>` to find the execution command and other details.