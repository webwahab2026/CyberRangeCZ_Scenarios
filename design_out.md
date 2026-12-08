### INFO_LEVEL
**Scenario Title:** Linux P2P Ransom Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Linux P2P Ransom botnet attack. The malware combines ransomware capabilities with botnet functionality, targeting Linux systems. It uses a peer-to-peer (P2P) network for communication and command and control (C2) purposes, making it resilient to traditional takedown methods. Your goal is to identify key indicators of compromise (IOCs) and understand the malware's behavior to contain and mitigate the threat.

**Learning Objectives:**
- Identify the ransomware script left behind by the attacker.
- Determine the remote destination used for exfiltration.
- Analyze the script to find the directory targeted by the ransomware attack.
- Discover the encryption algorithm used by the attacker.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Identification of the Ransomware Script**

**Task Description:**
The attacker left a ransomware script describing different steps performed by the ransomware malware. Identify the path of this script.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. List the contents of the directory to look for hidden files:
   ```bash
   ls -la
   ```
4. You should see a file named `.crypt_agent`. This is the ransomware script left behind by the attacker.

**Hidden Flag:**
/tmp/.crypt_agent

**Hints:**
1. The script is located in a common temporary directory.
2. Use the `ls -la` command to list all files, including hidden ones.
3. Look for a file with a name that suggests it is related to encryption or cryptography.

---

**Task 2: Exfiltration Remote Destination**

**Task Description:**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. Open the ransomware script for inspection:
   ```bash
   cat .crypt_agent
   ```
4. Search for the `_exfil` function in the script:
   ```bash
   grep -n '_exfil' .crypt_agent
   ```
5. The `_exfil` function contains the remote destination. Look for the `rsync` command and the destination path:
   ```bash
   grep -n 'rsync' .crypt_agent
   ```
6. The remote destination is `exfil-server:/var/exfil/victim/`.

**Hidden Flag:**
exfil-server:/var/exfil/victim/

**Hints:**
1. The remote destination is specified in the `_exfil` function.
2. Use the `grep` command to search for the `rsync` command in the script.
3. The destination path is specified after the `rsync` command.

---

**Task 3: The Directory Targeted by the Attack**

**Task Description:**
Analyze the script identified in the previous steps to find the directory targeted by the ransomware attack.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@192.168.90.10
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. Open the ransomware script for inspection:
   ```bash
   cat .crypt_agent
   ```
4. Search for the `Target` variable in the script:
   ```bash
   grep -n 'Target' .crypt_agent
   ```
5. The `Target` variable specifies the directory targeted by the ransomware. The directory is `/home/cyrano`.

**Hidden Flag:**
/home/cyrano

**Hints:**
1. The targeted directory is specified in the `Target` variable.
2. Use the `grep` command to search for the `Target` variable in the script.
3. The directory path is specified after the `Target` variable.