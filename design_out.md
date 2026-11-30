### INFO_LEVEL
**Scenario Title:** Sednit Xagent Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a potential Sednit Xagent backdoor infection on a compromised Linux host. Your goal is to identify and analyze the malicious activities, understand the attack vector, and gather evidence for further remediation.

**Learning Objectives:**
- Identify suspicious services and their behaviors.
- Analyze network communication patterns.
- Investigate lateral movement activities.
- Gather evidence for incident reporting.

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
   This command lists all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

4. **Identify the suspicious service:**
   Based on the output, identify the service that stands out as suspicious. This could be a service with an unusual name or one that you do not recognize as part of the standard system configuration.

**Hidden Flag:**
The hidden flag is the name of the suspicious service. For example, if the suspicious service is named `bkd.service`, the hidden flag would be `bkd.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Use `systemctl list-units --type=service --state=running` to filter for active services.
3. Look for services with unusual names or descriptions.

### TRAINING_LEVEL 2
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the suspicious service:**
   ```bash
   systemctl cat bkd.service
   ```
   This command displays the configuration of the `bkd.service` service.

2. **Check the service status:**
   ```bash
   systemctl status bkd.service
   ```
   This command provides information about the service, including its current status and any recent logs.

3. **Identify the port:**
   Look for the `ExecStart` line in the service configuration. This line specifies the command launched by the service and often includes the port number as an argument.

4. **Verify the port:**
   ```bash
   ss -tulnp
   ```
   This command lists all listening ports and the processes using them. Verify that the port identified in the service configuration is indeed listening.

**Hidden Flag:**
The hidden flag is the port number associated with the suspicious service. For example, if the port is `4444`, the hidden flag would be `4444`.

**Hints:**
1. Use `systemctl cat bkd.service` to inspect the service configuration.
2. Use `systemctl status bkd.service` to check the service status.
3. Look for the `ExecStart` line in the service configuration to identify the port.

### TRAINING_LEVEL 3
**Task Description:**
Investigate the compromised host to identify the component responsible for transferring files to another host.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command lists all services, including inactive ones.

2. **Filter for active services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This command shows only the services that are currently running.

3. **Inspect the suspicious service:**
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

4. **Identify the suspicious service:**
   Based on the output, identify the service that stands out as suspicious. This could be a service with an unusual name or one that you do not recognize as part of the standard system configuration.

5. **Check network connections:**
   ```bash
   ss -tnp
   ```
   This command lists all TCP connections and the processes using them. Look for any connections to other hosts that appear suspicious.

6. **Inspect the service configuration:**
   ```bash
   systemctl cat payload-transfer.service
   ```
   This command displays the configuration of the `payload-transfer.service` service.

7. **Verify the service status:**
   ```bash
   systemctl status payload-transfer.service
   ```
   This command provides information about the service, including its current status and any recent logs.

**Hidden Flag:**
The hidden flag is the name of the service responsible for transferring files to another host. For example, if the service is named `payload-transfer.service`, the hidden flag would be `payload-transfer.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Use `systemctl list-units --type=service --state=running` to filter for active services.
3. Use `ss -tnp` to check network connections.
4. Use `systemctl cat payload-transfer.service` to inspect the service configuration.
5. Use `systemctl status payload-transfer.service` to check the service status.