### Scenario: Sofacy Fysbis Backdoor Investigation

#### INFO_LEVEL
The Sofacy group has been detected compromising Linux systems using the Fysbis backdoor. This modular Linux trojan implements plug-in and controller modules as distinct classes. It includes both 32-bit and 64-bit versions of ELF binaries and can install itself with or without root privileges. The backdoor is known to use DNS tunneling for command and control (C2) communication and has been observed exfiltrating data.

Your task is to investigate the compromised host, identify the backdoor components, and contain the threat.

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
   Look for any suspicious processes, especially those related to DNS queries.

2. **Inspect Network Connections:**
   ```bash
   ss -unp
   ```
   Identify any unusual network connections, particularly those involving DNS (port 53).

3. **Capture DNS Traffic:**
   ```bash
   sudo tcpdump -nn -i any port 53
   ```
   Monitor DNS traffic to observe the domain being queried.

4. **Analyze System Logs:**
   ```bash
   journalctl
   ```
   Look for logs related to DNS queries or suspicious activities.

5. **Identify the Suspicious Domain:**
   From the `tcpdump` output, observe the repeated DNS queries to a specific domain. The domain being queried is `mozilla-plugins.com`.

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
   sudo tcpdump -nn -i any port 53 -c 10
   ```
   Monitor DNS traffic to observe the domain being queried.

#### TRAINING_LEVEL 2
**Task Description**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution**
1. **Check Running Processes:**
   ```bash
   ps auxww
   ```
   Look for any suspicious processes, especially those related to DNS queries.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Identify the PID of the suspicious process.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
   Search for hidden files in the `/usr/local` directory.

4. **Inspect the Script:**
   ```bash
   cat /usr/local/bin/.dns-sync
   ```
   Examine the script to confirm its DNS-tunnel behavior.

**Hidden Flag**
/usr/local/bin/.dns-sync

**Hints**
1. **Check Running Processes:**
   ```bash
   ps auxww | grep sync
   ```
   Look for any processes related to DNS queries.

2. **Identify the Process ID (PID):**
   ```bash
   ls -la /var/run/ | grep sync
   ```
   Identify the PID of the suspicious process.

3. **Find the Script Path:**
   ```bash
   find /usr/local -name '.*' 2>/dev/null | grep sync
   ```
   Search for hidden files in the `/usr/local` directory related to DNS queries.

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
   Identify the autostart block in the `.bashrc` file.

3. **Analyze the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc
   ```
   Examine the autostart block to confirm it is responsible for relaunching the beacon.

**Hidden Flag**
/home/cyrano/.bashrc

**Hints**
1. **Inspect the User's .bashrc File:**
   ```bash
   cat /home/cyrano/.bashrc | grep -i autostart
   ```
   Look for any suspicious entries that might be responsible for restarting the beacon.

2. **Search for Autostart Blocks:**
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
   Identify the autostart block in the `.bashrc` file.

3. **Analyze the Autostart Block:**
   ```bash
   cat /home/cyrano/.bashrc | grep -A 5 -B 5 autostart
   ```
   Examine the autostart block to confirm it is responsible for relaunching the beacon.