### INFO_LEVEL
**Scenario Title:** Linux P2P Ransom Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Linux P2P Ransom botnet attack. The malware combines ransomware capabilities with botnet functionality, targeting Linux systems. It uses a peer-to-peer (P2P) network for communication and command and control (C2) purposes, making it resilient to traditional takedown methods. Your goal is to identify the attack vectors, understand the malware's behavior, and gather evidence for further analysis.

**Learning Objectives:**
- Identify the ransomware script left behind by the attacker.
- Analyze the script to determine the exfiltration destination.
- Investigate the targeted directory and encryption algorithm used by the ransomware.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task Description:**
The attacker left a ransomware script describing different steps performed by the ransomware malware. Identify the path of this script.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@victim
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. List the files in the directory to identify the ransomware script:
   ```bash
   ls -la
   ```
4. You should see a file named `.crypt_agent`. This is the ransomware script left behind by the attacker.
5. The path of the ransomware script is `/tmp/.crypt_agent`.

**Hidden Flag:**
`/tmp/.crypt_agent`

**Hints:**
1. The script is located in a common temporary directory. Try listing the files in `/tmp`.
2. The script might be hidden. Use the `ls -la` command to list all files, including hidden ones.
3. The script name starts with a dot (`.`), indicating it is a hidden file. Look for files with unusual names in the `/tmp` directory.

### TRAINING_LEVEL
**Task Description:**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@victim
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. View the contents of the ransomware script:
   ```bash
   cat .crypt_agent
   ```
4. Search for the `_exfil` function in the script:
   ```bash
   grep -n '_exfil' .crypt_agent
   ```
5. The `_exfil` function contains the command used to exfiltrate files. Look for the destination path:
   ```bash
   grep -n 'rsync' .crypt_agent
   ```
6. The exfiltration destination is `exfil-server:/var/exfil/victim/`.

**Hidden Flag:**
`exfil-server:/var/exfil/victim/`

**Hints:**
1. The exfiltration destination is specified in the `_exfil` function. Search for this function in the script.
2. The script uses the `rsync` command to exfiltrate files. Look for the destination path in the `rsync` command.
3. The destination path is specified after the `@` symbol in the `rsync` command.

### TRAINING_LEVEL
**Task Description:**
Analyze the script identified in the previous steps to find the directory targeted by the ransomware attack.

**Step-by-Step Solution:**
1. Connect to the victim machine using SSH:
   ```bash
   ssh cyrano@victim
   ```
2. Navigate to the `/tmp` directory:
   ```bash
   cd /tmp
   ```
3. View the contents of the ransomware script:
   ```bash
   cat .crypt_agent
   ```
4. Search for the `Target` variable in the script:
   ```bash
   grep -n 'Target' .crypt_agent
   ```
5. The `Target` variable specifies the directory targeted by the ransomware. The targeted directory is `/home/cyrano`.

**Hidden Flag:**
`/home/cyrano`

**Hints:**
1. The targeted directory is specified in the `Target` variable. Search for this variable in the script.
2. The `Target` variable is used to define the directory that the ransomware will encrypt.
3. The targeted directory is the home directory of the user `cyrano`.