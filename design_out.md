### Scenario: Sofacy Fysbis Backdoor Investigation

#### INFO_LEVEL
The Sofacy group, also known as APT29, has been attributed to the Fysbis malware, a modular Linux trojan/backdoor. This malware is known for its persistence mechanisms and command-and-control (C2) capabilities. Your task is to investigate a compromised host within your network that exhibits suspicious DNS activity. The malware is known to use DNS tunneling for communication and may have planted credentials for lateral movement.

#### ACCESS_LEVEL
- **Entry Host:** target (IP: 192.168.50.5)
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

#### TRAINING_LEVEL 1
**Task Description**
Security monitoring reports repeated name-resolution traffic toward an unfamiliar domain. Investigate the host's DNS activity and identify the domain being queried.

**Step-by-Step Solution**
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
   Observe the DNS queries being made. Look for repeated queries to a specific domain.

4. **Analyze System Logs:**
   ```bash
   journalctl
   ```
   Check for any logs related to DNS queries or suspicious activities.

5. **Identify the C2 Domain:**
   From the `tcpdump` output, you should see repeated queries to a domain like `mozilla-plugins.com`. This is the C2 domain used by the malware.

**Hidden Flag**
mozilla-plugins.com

**Hints**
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
   sudo tcpdump -nn -i any port 53 | grep -A 5 "mozilla-plugins.com"
   ```
   Observe the DNS queries being made to the C2 domain.

#### TRAINING_LEVEL 2
**Task Description**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any suspicious processes, particularly those related to DNS queries.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Identify the PID file associated with the suspicious process.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
   Search for hidden files in the `/usr/local` directory that might be related to the suspicious process.

4. **Inspect the Script:**
   ```bash
   cat /usr/local/bin/.dns-sync
   ```
   Examine the script to confirm its role in generating DNS traffic.

**Hidden Flag**
/usr/local/bin/.dns-sync

**Hints**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep dns-sync
   ```
   Look for the `dns-sync` process.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep dns-sync
   ```
   Identify the PID file associated with the `dns-sync` process.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.dns-sync' 2>/dev/null
   ```
   Search for the hidden `dns-sync` script in the `/usr/local` directory.

#### TRAINING_LEVEL 3
**Task Description**
Investigators suspect the beacon restarts whenever the user logs in. Determine which component is responsible for relaunching it.

**Step-by-Step Solution**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc
   ```
   Look for any suspicious entries that might be responsible for restarting the beacon.

2. **Search for Autostart Blocks:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify the block responsible for relaunching the beacon.

3. **Confirm the Persistence Mechanism:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 "autostart"
   ```
   Examine the autostart block to confirm its role in restarting the beacon.

**Hidden Flag**
/home/cyrano/.bashrc

**Hints**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc | grep -i "dns-sync"
   ```
   Look for any entries related to `dns-sync`.

2. **Search for Autostart Blocks:**
   ```bash
   grep -n "autostart" /home/cyrano/.bashrc
   ```
   Identify the block responsible for restarting the beacon.

3. **Confirm the Persistence Mechanism:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 "autostart" | grep -i "dns-sync"
   ```
   Examine the autostart block to confirm its role in restarting the beacon.