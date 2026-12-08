### INFO_LEVEL
**Scenario Title:** Linux P2P Ransom Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Linux P2P Ransom botnet attack. The malware combines ransomware capabilities with botnet functionality, targeting Linux systems. It uses a peer-to-peer (P2P) network for communication and propagation, making it resilient to traditional takedown methods. Your goal is to identify the attack vectors, understand the malware's behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify the ransomware script left behind by the attacker.
- Analyze the script to find the remote destination used for exfiltration.
- Determine the directory targeted by the ransomware attack.

### ACCESS_LEVEL
**Entry Host:**
- **Hostname:** victim
- **Username:** cyrano
- **Password:** cyrano
- **Access Method:** SSH

**Network Topology:**
- **victim (192.168.90.10)**
- **c2-server (192.168.90.5)**
- **exfil-server (192.168.90.20)**

### TRAINING_LEVEL
**Task 1: Identification of the Ransomware Script**

**Task Description:**
The attacker left a ransomware script describing different steps performed by the ransomware malware. Identify this script.

**Step-by-Step Solution:**
1. **Access the victim host:**
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. **Navigate to the /tmp directory:**
   ```bash
   cd /tmp
   ```
3. **List the contents of the directory to find the ransomware script:**
   ```bash
   ls -la
   ```
4. **Identify the ransomware script:**
   ```bash
   find /tmp -maxdepth 2 -type f -print 2>/dev/null
   ```
   The script is named `.crypt_agent`.

**Hidden Flag:**
.crypt_agent

**Hints:**
1. **Hint 1:** The script is located in the /tmp directory. Use the `ls -la` command to list the contents.
2. **Hint 2:** The script might be hidden. Use the `find` command to search for files in the /tmp directory.
3. **Hint 3:** The script name starts with a dot (.). Use the `find` command with the `-name` option to search for hidden files.

**Task 2: Exfiltration Remote Destination**

**Task Description:**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution:**
1. **Navigate to the /tmp directory:**
   ```bash
   cd /tmp
   ```
2. **List the contents of the directory to find the ransomware script:**
   ```bash
   ls -la
   ```
3. **View the contents of the ransomware script:**
   ```bash
   cat .crypt_agent
   ```
4. **Search for the exfiltration destination in the script:**
   ```bash
   grep -n 'rsync' .crypt_agent
   ```
   The remote destination is `exfil-server:/var/exfil/victim/`.

**Hidden Flag:**
exfil-server:/var/exfil/victim/

**Hints:**
1. **Hint 1:** The exfiltration destination is specified in the `rsync` command within the script. Use the `grep` command to search for the `rsync` keyword.
2. **Hint 2:** The destination is specified as an argument to the `rsync` command. Look for the `rsync` command in the script.
3. **Hint 3:** The destination is in the format `host:path`. Use the `grep` command to search for the `rsync` command and look for the destination argument.

**Task 3: The Directory Targeted by the Attack**

**Task Description:**
Analyze the script identified in the previous steps to find the directory targeted by the ransomware attack.

**Step-by-Step Solution:**
1. **Navigate to the /tmp directory:**
   ```bash
   cd /tmp
   ```
2. **List the contents of the directory to find the ransomware script:**
   ```bash
   ls -la
   ```
3. **View the contents of the ransomware script:**
   ```bash
   cat .crypt_agent
   ```
4. **Search for the targeted directory in the script:**
   ```bash
   grep -n 'Target' .crypt_agent
   ```
   The targeted directory is `/home/cyrano`.

**Hidden Flag:**
/home/cyrano

**Hints:**
1. **Hint 1:** The targeted directory is specified in the script. Use the `grep` command to search for the `Target` keyword.
2. **Hint 2:** The targeted directory is specified as a variable in the script. Look for the `Target` variable in the script.
3. **Hint 3:** The targeted directory is `/home/cyrano`. Use the `grep` command to search for the `Target` variable and look for the directory path.