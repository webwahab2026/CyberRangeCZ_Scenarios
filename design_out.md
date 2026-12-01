### INFO_LEVEL
**Scenario Title:** UPSTYLE Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that appears to be infected with the UPSTYLE backdoor. This backdoor allows attackers to execute additional commands on the device via specially crafted network requests. Your goal is to identify and analyze the malicious activity, understand the backdoor's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Identify suspicious services and their behavior.
- Analyze network communication for signs of command and control (C2) activity.
- Investigate file transfers and lateral movement techniques.
- Understand the persistence mechanisms used by the backdoor.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
#### Task 1: Suspicious C2 Service Discovery
**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter for running services:**
   ```bash
   systemctl list-units --type=service --state=running
   ```
   Look for any unfamiliar or suspicious service names.

3. **Inspect the suspicious service:**
   ```bash
   systemctl cat update.py.service
   ```
   This command will show the service configuration file, which may reveal details about the service's behavior.

4. **Check the service status:**
   ```bash
   systemctl status update.py.service
   ```
   This will provide information on the service's current state and recent activity.

5. **Identify the hidden flag:**
   The hidden flag is the name of the suspicious service. From the previous steps, you should have identified the service named `update.py.service`.

**Hidden Flag:**
update.py.service

**Hints:**
1. **Hint 1:** Use `systemctl list-units --type=service --all` to list all services, including inactive ones.
2. **Hint 2:** Filter for running services using `systemctl list-units --type=service --state=running`.
3. **Hint 3:** Inspect the suspicious service configuration with `systemctl cat update.py.service`.

#### Task 2: C2 Communication Discovery (Port)
**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat update.py.service
   ```
   Look for the `ExecStart` line, which specifies the command launched by the service.

2. **Identify the port number:**
   The `ExecStart` line should contain a port number as an argument. For example, `/usr/bin/ncat -lk 443 -c "cat /var/log/local-inventory/inventory.log"` indicates that the service is listening on port 443.

3. **Verify the port with network tools:**
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the associated processes.

4. **Identify the hidden flag:**
   The hidden flag is the port number associated with the suspicious service. From the previous steps, you should have identified port `443`.

**Hidden Flag:**
443

**Hints:**
1. **Hint 1:** Use `systemctl cat update.py.service` to inspect the service configuration.
2. **Hint 2:** Look for the `ExecStart` line to find the port number.
3. **Hint 3:** Verify the port with `ss -tulnp`.

#### Task 3: Suspicious File Discovery
**Task Description:**
Investigation indicates that an unauthorized component is executing files on the compromised host. Identify the full path of the script responsible for collecting system information.

**Step-by-Step Solution:**
1. **Inspect the service configuration:**
   ```bash
   systemctl cat update.py.service
   ```
   Look for the `ExecStart` line, which specifies the command launched by the service.

2. **Identify the script path:**
   The `ExecStart` line should contain the path to the script. For example, `/usr/bin/ncat -lk 443 -c "cat /var/log/local-inventory/inventory.log"` indicates that the script is located at `/var/log/local-inventory/inventory.log`.

3. **Verify the script path:**
   ```bash
   ls -lah /var/log/local-inventory/inventory.log
   ```
   This command will confirm the existence and details of the script.

4. **Identify the hidden flag:**
   The hidden flag is the full path of the script. From the previous steps, you should have identified the path `/var/log/local-inventory/inventory.log`.

**Hidden Flag:**
/var/log/local-inventory/inventory.log

**Hints:**
1. **Hint 1:** Use `systemctl cat update.py.service` to inspect the service configuration.
2. **Hint 2:** Look for the `ExecStart` line to find the script path.
3. **Hint 3:** Verify the script path with `ls -lah /var/log/local-inventory/inventory.log`.