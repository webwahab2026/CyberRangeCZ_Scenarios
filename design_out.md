# Ransomware Incident Response Scenario

## INFO_LEVEL
This scenario simulates a ransomware attack on a Linux system. Your task is to investigate the incident, identify the malware's behavior, and gather evidence for further analysis. The scenario is based on the Linux P2P Ransom botnet malware family, which combines ransomware capabilities with botnet functionality.

## ACCESS_LEVEL
You will start your investigation on the victim machine with the following access:
- **Hostname**: victim
- **Username**: cyrano
- **Password**: cyrano

## TRAINING_LEVEL
### Task 1: C2 Server Communication Port Discovery

**Task Description**
The victim machine was attacked by the ransomware. The attackers encrypted some files and left the ransom note behind. Read this note and identify the C2 server port number.

**Step-by-Step Solution**
1. Log in to the victim machine using the provided credentials.
2. Navigate to the home directory of the user cyrano.
   ```
   cd
   ```
3. List the files in the current directory to locate the ransom note.
   ```
   ls -la
   ```
4. Read the contents of the ransom note file named `RANSOM_NOTE.txt`.
   ```
   cat RANSOM_NOTE.txt
   ```
5. Identify the C2 server port number mentioned in the ransom note. The note states: "Connect to: c2-server:4443".

**Hidden Flag**
4443

**Hints**
1. Use the `cd` command to navigate to the home directory of the user cyrano.
2. List the files in the current directory using the `ls -la` command to locate the ransom note.
3. Read the contents of the ransom note file named `RANSOM_NOTE.txt` using the `cat` command.
4. Look for the line in the ransom note that mentions the C2 server port number.

### Task 2: Identification of the Ransomware Script

**Task Description**
The attacker left the ransomware script describing different steps performed by the ransomware malware. Identify the path of this script.

**Step-by-Step Solution**
1. Navigate to the `/tmp` directory.
   ```
   cd /tmp/
   ```
2. List the files in the `/tmp` directory to locate the ransomware script.
   ```
   ls -la
   ```
3. Identify the ransomware script named `.crypt_agent`.
4. Verify the contents of the script to confirm it is the ransomware script.
   ```
   cat .crypt_agent
   ```

**Hidden Flag**
/tmp/.crypt_agent

**Hints**
1. Use the `cd /tmp/` command to navigate to the `/tmp` directory.
2. List the files in the `/tmp` directory using the `ls -la` command to locate the ransomware script.
3. Identify the ransomware script named `.crypt_agent`.
4. Verify the contents of the script to confirm it is the ransomware script.

### Task 3: Exfiltration Remote Destination

**Task Description**
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution**
1. Navigate to the `/tmp` directory if you are not already there.
   ```
   cd /tmp/
   ```
2. List the files in the `/tmp` directory to locate the ransomware script.
   ```
   ls -la
   ```
3. Read the contents of the ransomware script named `.crypt_agent`.
   ```
   cat .crypt_agent
   ```
4. Search for the `_exfil` function in the script.
   ```
   grep -n '_exfil' .crypt_agent
   ```
5. Identify the remote destination used to send files to the exfiltration server. The destination is mentioned in the `_exfil` function as `exfil-server:/var/exfil/victim/`.

**Hidden Flag**
exfil-server:/var/exfil/victim/

**Hints**
1. Use the `cd /tmp/` command to navigate to the `/tmp` directory.
2. List the files in the `/tmp` directory using the `ls -la` command to locate the ransomware script.
3. Read the contents of the ransomware script named `.crypt_agent` using the `cat` command.
4. Search for the `_exfil` function in the script using the `grep -n '_exfil' .crypt_agent` command.
5. Identify the remote destination used to send files to the exfiltration server.