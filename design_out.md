### Scenario: Sofacy Fysbis Backdoor Investigation

#### INFO_LEVEL
The Sofacy group has been detected compromising Linux systems using the Fysbis backdoor. This modular trojan implements plug-in and controller modules as distinct classes and can install itself with or without root privileges. It uses a rolling double-XOR algorithm to decode malware installation paths, filenames, and descriptions. The backdoor establishes command and control (C2) communication but does not perform lateral movement or exfiltration.

Your task is to investigate the compromised system, identify the backdoor components, and understand its persistence mechanism.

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
4. Analyze the output to identify the domain being queried. You should see repeated queries to a domain ending with `.mozilla-plugins.com`.

The hidden flag is the domain being queried, which is `mozilla-plugins.com`.

**Hidden Flag**
mozilla-plugins.com

**Hints**
1. Use `ps auxww` to check running processes and look for any suspicious activities.
2. Use `sudo tcpdump -nn -i any port 53` to capture DNS traffic and identify the domain being queried.
3. Look for repeated queries to a domain ending with `.mozilla-plugins.com`.

#### TRAINING_LEVEL 2
**Task Description**
A background process is generating the suspicious DNS traffic. Identify the full path of the script responsible.

**Step-by-Step Solution**
1. From the previous task, identify the process responsible for the DNS traffic. It should be a script named `.dns-sync`.
2. Search for the script in the `/usr/local/bin` directory:
   ```bash
   find /usr/local -name '.*' 2>/dev/null
   ```
3. The script should be located at `/usr/local/bin/.dns-sync`.

The hidden flag is the full path of the script, which is `/usr/local/bin/.dns-sync`.

**Hidden Flag**
/usr/local/bin/.dns-sync

**Hints**
1. Use `find /usr/local -name '.*' 2>/dev/null` to search for hidden files in the `/usr/local/bin` directory.
2. Look for a script named `.dns-sync` that is responsible for the DNS traffic.
3. The script should be located at `/usr/local/bin/.dns-sync`.

#### TRAINING_LEVEL 3
**Task Description**
Investigators suspect the beacon restarts whenever the user logs in. Determine which component is responsible for relaunching it.

**Step-by-Step Solution**
1. Inspect the user's `.bashrc` file to look for any autostart blocks:
   ```bash
   cat /home/cyrano/.bashrc
   ```
2. Search for the autostart block within the `.bashrc` file:
   ```bash
   grep -n autostart /home/cyrano/.bashrc
   ```
3. The autostart block should be located in the `.bashrc` file and is responsible for relaunching the beacon script.

The hidden flag is the full path of the persistence file, which is `/home/cyrano/.bashrc`.

**Hidden Flag**
/home/cyrano/.bashrc

**Hints**
1. Use `cat /home/cyrano/.bashrc` to inspect the user's `.bashrc` file.
2. Use `grep -n autostart /home/cyrano/.bashrc` to search for the autostart block within the `.bashrc` file.
3. The autostart block should be located in the `.bashrc` file and is responsible for relaunching the beacon script.