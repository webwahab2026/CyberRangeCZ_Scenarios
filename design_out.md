### INFO_LEVEL
**Scenario Title:** BRICKSTORM Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that exhibits suspicious DNS activity. The host appears to be communicating with an unknown domain, and there are indications of potential lateral movement. Your goal is to identify the source of this activity, understand the persistence mechanism, and locate any planted credentials that could facilitate further compromise.

**Scenario Learning Objectives:**
- Identify and analyze suspicious DNS activity.
- Discover and investigate the beacon script responsible for the DNS traffic.
- Locate and understand the persistence mechanism used by the backdoor.
- Identify planted credentials that could enable lateral movement.

### ACCESS_LEVEL
**Entry Host:** target
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
Security monitoring reports repeated name-resolution traffic toward an unfamiliar domain. Investigate the host's DNS activity and identify the domain being queried.

**Step-by-Step Solution:**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any unusual processes, particularly those related to DNS or network activity.

2. **Inspect Network Connections:**
   ```bash
   ss -unp
   ```
   Identify any unusual network connections, especially those involving DNS (port 53).

3. **Capture DNS Traffic:**
   ```bash
   sudo tcpdump -nn -i any port 53
   ```
   Monitor the DNS traffic to observe the domain being queried.

4. **Analyze Logs for DNS Queries:**
   ```bash
   journalctl -u dnsmasq
   ```
   Check the logs for any repeated DNS queries to an unfamiliar domain.

5. **Identify the Domain:**
   From the captured DNS traffic or logs, identify the domain being queried. The domain should be `[redacted].com`.

**Hidden Flag:**
`[redacted].com`

**Hints:**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep dns
   ```
   Look for any processes related to DNS activity.

2. **Inspect Network Connections:**
   ```bash
   ss -unp | grep 53
   ```
   Identify any connections involving DNS (port 53).

3. **Capture DNS Traffic:**
   ```bash
   sudo tcpdump -nn -i any port 53 -c 10
   ```
   Capture a few DNS packets to observe the domain being queried.

### TRAINING_LEVEL
**Task Description:**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution:**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any unusual processes, particularly those related to DNS or network activity.

2. **Identify the Process ID (PID):**
   ```bash
   ps auxww | grep dns-sync
   ```
   Identify the PID of the process generating the DNS traffic.

3. **Locate the Script:**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Find the PID file associated with the process.

4. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
   Search for the script that matches the PID.

5. **Inspect the Script:**
   ```bash
   cat /usr/local/bin/.dns-sync
   ```
   Verify the script's contents to confirm it is responsible for the DNS traffic.

**Hidden Flag:**
`/usr/local/bin/.dns-sync`

**Hints:**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep -i dns
   ```
   Look for any processes related to DNS activity.

2. **Identify the Process ID (PID):**
   ```bash
   ps auxww | grep dns-sync
   ```
   Identify the PID of the process generating the DNS traffic.

3. **Locate the Script:**
   ```bash
   find /var/run -name 'dns-sync.pid'
   ```
   Find the PID file associated with the process.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect the beacon restarts whenever the user logs in. Determine which component is responsible for relaunching it.

**Step-by-Step Solution:**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc
   ```
   Look for any autostart blocks or commands that might relaunch the beacon script.

2. **Search for Autostart Markers:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify the section of the file responsible for relaunching the beacon script.

3. **Verify the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 -B 5 autostart
   ```
   Inspect the autostart block to confirm it relaunches the beacon script.

**Hidden Flag:**
`/home/cyrano/.bashrc`

**Hints:**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc | grep -i autostart
   ```
   Look for any autostart blocks or commands that might relaunch the beacon script.

2. **Search for Autostart Markers:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify the section of the file responsible for relaunching the beacon script.

3. **Verify the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 -B 5 autostart
   ```
   Inspect the autostart block to confirm it relaunches the beacon script.