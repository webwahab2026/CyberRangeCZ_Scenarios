### INFO_LEVEL
The victim machine was attacked by the Xbash ransomware. The attackers encrypted some files and left a ransom note behind. Your task is to investigate the attack and gather information about the ransomware's behavior, communication, and encryption methods.

### ACCESS_LEVEL
- **Entry Host:** victim
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

### TRAINING_LEVEL
#### Task 1: C2 Server Communication Port Discovery
**Task Description:**
The attackers left a ransom note on the victim machine. Read this note and identify the C2 server port number used by the ransomware.

**Step-by-Step Solution:**
1. SSH into the victim machine using the provided credentials:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the home directory of the user:
   ```bash
   cd /home/cyrano
   ```
3. Read the ransom note:
   ```bash
   cat RANSOM_NOTE.txt
   ```
4. Look for the line that mentions connecting to the C2 server. The port number is specified after the C2 server address.

**Hidden Flag:**
The C2 server port number is `4443`.

**Hints:**
1. Use the `cat` command to read the contents of the ransom note.
2. Look for the line that starts with "Connect to:" in the ransom note.
3. The port number is the last part of the C2 server address.

---

#### Task 2: Identification of the Ransomware Script
**Task Description:**
The attacker left a ransomware script describing different steps performed by the ransomware malware. Identify this script.

**Step-by-Step Solution:**
1. SSH into the victim machine using the provided credentials:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. List all files in the directory, including hidden files:
   ```bash
   ls -la
   ```
4. Identify the ransomware script. It is named `.crypt_agent`.

**Hidden Flag:**
The ransomware script name is `.crypt_agent`.

**Hints:**
1. Use the `ls -la` command to list all files in the `/tmp` directory.
2. Look for a file that starts with a dot (hidden file).
3. The script name is `.crypt_agent`.

---

#### Task 3: Exfiltration Remote Destination
**Task Description:**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution:**
1. SSH into the victim machine using the provided credentials:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. Read the contents of the ransomware script:
   ```bash
   cat .crypt_agent
   ```
4. Look for the `_exfil` function in the script. The remote destination is specified in the `rsync` command.

**Hidden Flag:**
The remote destination path is `/var/exfil/victim/`.

**Hints:**
1. Use the `cat` command to read the contents of the ransomware script.
2. Look for the `_exfil` function in the script.
3. The remote destination is specified in the `rsync` command.