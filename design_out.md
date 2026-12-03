### INFO_LEVEL
**Scenario Title:** Linux P2P Ransom Botnet Investigation

**Scenario Description:**
You are an incident responder tasked with investigating a Linux P2P Ransom botnet attack. The malware combines ransomware capabilities with botnet functionality, targeting Linux systems. It uses a peer-to-peer (P2P) network for communication and command and control (C2) purposes, making it resilient to traditional takedown methods. Your goal is to analyze the compromised system, identify the malware's behavior, and gather evidence for further investigation.

**Learning Objectives:**
- Investigate a compromised Linux system.
- Identify malware artifacts and indicators of compromise (IOCs).
- Analyze malware behavior and communication patterns.
- Gather evidence for further investigation and response.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH
**Privilege Boundaries:** Standard user privileges

### TRAINING_LEVEL
**Task 1: Identify the Ransomware Script**

**Task Description:**
The attacker left a ransomware script describing different steps performed by the ransomware malware. Identify this script.

**Step-by-Step Solution:**
1. **Access the Victim Machine:**
   ```bash
   ssh cyrano@192.168.90.10
   ```
   Enter the password `cyrano` when prompted.

2. **Navigate to the /tmp Directory:**
   ```bash
   cd /tmp
   ```

3. **List Hidden Files:**
   ```bash
   ls -la
   ```
   Look for any suspicious files, especially those with unusual names or permissions.

4. **Identify the Ransomware Script:**
   The script is likely named `.crypt_agent`. Verify its presence:
   ```bash
   ls -la .crypt_agent
   ```

5. **Examine the Script:**
   ```bash
   cat .crypt_agent
   ```
   Review the script to confirm it contains the ransomware functionality described in the task.

**Hidden Flag:**
.crypt_agent

**Hints:**
1. **Hint 1:** The script is located in the `/tmp` directory. Use `ls -la` to list all files, including hidden ones.
2. **Hint 2:** The script name starts with a dot (.). Look for files that match this pattern.
3. **Hint 3:** The script is named `.crypt_agent`. Use `cat .crypt_agent` to view its contents.

---

**Task 2: Determine the Exfiltration Destination**

**Task Description:**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution:**
1. **Access the Victim Machine:**
   ```bash
   ssh cyrano@192.168.90.10
   ```
   Enter the password `cyrano` when prompted.

2. **Navigate to the /tmp Directory:**
   ```bash
   cd /tmp
   ```

3. **View the Ransomware Script:**
   ```bash
   cat .crypt_agent
   ```

4. **Identify the Exfiltration Function:**
   Look for the `_exfil` function in the script. This function contains the exfiltration logic.

5. **Extract the Exfiltration Destination:**
   The exfiltration destination is specified in the `rsync` command within the `_exfil` function. The destination is `exfil-server:/var/exfil/victim/`.

**Hidden Flag:**
exfil-server:/var/exfil/victim/

**Hints:**
1. **Hint 1:** The exfiltration destination is specified in the `_exfil` function. Use `grep -n '_exfil' .crypt_agent` to locate this function.
2. **Hint 2:** The destination is specified in the `rsync` command. Look for the `-e` option and the destination path.
3. **Hint 3:** The exfiltration destination is `exfil-server:/var/exfil/victim/`. This is where the files are sent.

---

**Task 3: Identify the Targeted Directory**

**Task Description:**
Analyze the script identified in the previous steps to find the directory targeted by the ransomware attack.

**Step-by-Step Solution:**
1. **Access the Victim Machine:**
   ```bash
   ssh cyrano@192.168.90.10
   ```
   Enter the password `cyrano` when prompted.

2. **Navigate to the /tmp Directory:**
   ```bash
   cd /tmp
   ```

3. **View the Ransomware Script:**
   ```bash
   cat .crypt_agent
   ```

4. **Identify the Target Directory:**
   Look for the `TARGET` variable in the script. This variable specifies the directory that the ransomware targets for encryption.

5. **Extract the Target Directory:**
   The target directory is specified as `/home/cyrano`.

**Hidden Flag:**
/home/cyrano

**Hints:**
1. **Hint 1:** The target directory is specified in the `TARGET` variable. Use `grep -n 'TARGET' .crypt_agent` to locate this variable.
2. **Hint 2:** The target directory is `/home/cyrano`. This is where the ransomware encrypts files.
3. **Hint 3:** The target directory is specified in the script as `/home/cyrano`. This is the directory that the ransomware targets for encryption.