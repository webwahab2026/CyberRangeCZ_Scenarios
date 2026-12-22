### INFO_LEVEL
**Scenario Title:** Sofacy Fysbis Backdoor Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host that exhibits suspicious DNS activity. The host appears to be infected with the Sofacy Fysbis backdoor, a modular Linux trojan/backdoor known for its use in cyber espionage. Your goal is to investigate the host, identify the backdoor's behavior, and determine how it maintains persistence and performs lateral movement.

**Scenario Learning Objectives:**
- Investigate suspicious DNS activity.
- Identify and analyze backdoor scripts.
- Discover persistence mechanisms.
- Identify planted credentials for lateral movement.

### ACCESS_LEVEL
**Entry Host:**
- Hostname: target
- Username: cyrano
- Password: cyrano

**Access Method:**
SSH access to the target host.

### TRAINING_LEVEL
**Task Description:**
Security monitoring reports repeated name-resolution traffic toward an unfamiliar domain. Investigate the host's DNS activity and identify the domain being queried.

**Step-by-Step Solution:**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any suspicious processes, particularly those related to DNS queries.

2. **Inspect Network Connections:**
   ```bash
   ss -unp
   ```
   Identify any unusual network connections, especially those involving DNS (port 53).

3. **Capture DNS Traffic:**
   ```bash
   sudo tcpdump -nn -i any port 53
   ```
   Monitor DNS traffic to observe the domain being queried.

4. **Analyze Logs:**
   ```bash
   journalctl
   ```
   Review system logs for any suspicious DNS-related entries.

5. **Identify the Domain:**
   From the `tcpdump` output, observe the domain being queried. The domain should be `mozillaplagins.com`.

**Hidden Flag:**
mozillaplagins.com

**Hints:**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep dns
   ```
   Look for any processes related to DNS queries.

2. **Inspect Network Connections:**
   ```bash
   ss -unp | grep 53
   ```
   Identify any unusual network connections involving DNS (port 53).

3. **Capture DNS Traffic:**
   ```bash
   sudo tcpdump -nn -i any port 53 -c 10
   ```
   Monitor DNS traffic to observe the domain being queried.

### TRAINING_LEVEL
**Task Description:**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution:**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any suspicious processes, particularly those related to DNS queries.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Identify the PID of the process generating the DNS traffic.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
   Search for hidden scripts in the `/usr/local` directory.

4. **Inspect the Script:**
   ```bash
   cat /usr/local/bin/.dns-sync
   ```
   Review the script to confirm its DNS-tunnel behavior.

**Hidden Flag:**
/usr/local/bin/.dns-sync

**Hints:**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep sync
   ```
   Look for any processes related to DNS queries.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Identify the PID of the process generating the DNS traffic.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null | grep sync
   ```
   Search for hidden scripts in the `/usr/local` directory.

### TRAINING_LEVEL
**Task Description:**
Investigators suspect the beacon restarts whenever the user logs in. Determine which component is responsible for relaunching it.

**Step-by-Step Solution:**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc
   ```
   Review the `.bashrc` file for any suspicious entries.

2. **Search for Autostart Blocks:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify any blocks related to autostarting the beacon script.

3. **Analyze the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc
   ```
   Review the autostart block to confirm it relaunches the beacon script.

**Hidden Flag:**
/home/cyrano/.bashrc

**Hints:**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc | grep -i autostart
   ```
   Review the `.bashrc` file for any suspicious entries.

2. **Search for Autostart Blocks:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify any blocks related to autostarting the beacon script.

3. **Analyze the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 -B 5 autostart
   ```
   Review the autostart block to confirm it relaunches the beacon script.