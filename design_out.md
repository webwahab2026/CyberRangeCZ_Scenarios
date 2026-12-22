### Scenario: Sofacy Fysbis Backdoor Investigation

#### INFO_LEVEL
The Sofacy group has been detected compromising Linux systems using the Fysbis backdoor. This modular trojan implements plug-in and controller modules as distinct classes, with both 32-bit and 64-bit versions of Executable and Linking Format (ELF) binaries. Fysbis can install itself on a victim system with or without root privileges. The backdoor is known to use DNS tunneling for command and control (C2) communication and can exfiltrate data.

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
1. Connect to the target host using SSH:
   ```bash
   ssh cyrano@192.168.50.5
   ```
2. Check the running processes to identify any suspicious activities:
   ```bash
   ps auxww
   ```
3. Look for any unusual DNS queries using tcpdump:
   ```bash
   sudo tcpdump -nn -i any port 53
   ```
4. Observe the DNS queries and identify the domain being queried. The domain being queried is `mozilla-plugins.com`.

**Hidden Flag**
mozilla-plugins.com

**Hints**
1. Use `ps auxww` to check running processes and look for any suspicious activities.
2. Use `sudo tcpdump -nn -i any port 53` to monitor DNS traffic and identify the domain being queried.
3. Look for repeated queries to a specific domain in the DNS traffic.

#### TRAINING_LEVEL 2
**Task Description**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution**
1. From the previous task, identify the process responsible for the DNS traffic. Look for a process with a PID file in `/var/run/`.
2. Use the PID to find the full path of the script:
   ```bash
   ls -la /var/run/ | grep sync
   ```
3. Search for hidden files in the `/usr/local` directory:
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
4. The script responsible for the DNS traffic is located at `/usr/local/bin/.dns-sync`.

**Hidden Flag**
/usr/local/bin/.dns-sync

**Hints**
1. Use `ls -la /var/run/ | grep sync` to find the PID file associated with the suspicious process.
2. Use `find /usr/local -name '.*' 2>/dev/null` to search for hidden files in the `/usr/local` directory.
3. The script responsible for the DNS traffic is a hidden dotfile in the `/usr/local/bin` directory.

#### TRAINING_LEVEL 3
**Task Description**
Investigators suspect the beacon restarts whenever the user logs in. Determine which component is responsible for relaunching it.

**Step-by-Step Solution**
1. Inspect the user's `.bashrc` file for any autostart blocks:
   ```bash
   cat /home/cyrano/.bashrc
   ```
2. Look for any references to the beacon script or autostart mechanisms:
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
3. The component responsible for relaunching the beacon is the `.bashrc` file, which contains an autostart block for the beacon script.

**Hidden Flag**
/home/cyrano/.bashrc

**Hints**
1. Use `cat /home/cyrano/.bashrc` to inspect the user's `.bashrc` file.
2. Use `grep -n autostart /home/cyrano/.bashrc` to look for any autostart blocks in the `.bashrc` file.
3. The component responsible for relaunching the beacon is the `.bashrc` file with an autostart block.