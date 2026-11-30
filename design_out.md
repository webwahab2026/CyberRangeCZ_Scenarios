### INFO_LEVEL
The victim machine was attacked by the Linux P2P Ransom botnet malware. The attackers encrypted some files and left a ransom note behind. Your task is to investigate the attack and gather information about the malware's behavior and the attack's impact.

### ACCESS_LEVEL
- **Hostname**: victim
- **Username**: cyrano
- **Password**: cyrano

### TRAINING_LEVEL 1
**Task Description**:
The attackers left a ransom note behind. Read this note and identify the C2 server port number.

**Step-by-Step Solution**:
1. Access the victim machine using the provided credentials.
2. Navigate to the home directory of the user `cyrano`.
3. Read the contents of the file `RANSOM_NOTE.txt`.
4. Identify the C2 server port number mentioned in the ransom note.

**Hidden Flag**:
The C2 server port number is `4443`.

**Hints**:
1. Use the `cd` command to navigate to the home directory.
2. Use the `cat` command to read the contents of the file.
3. Look for the line that mentions the C2 server port number.

### TRAINING_LEVEL 2
**Task Description**:
The attacker left the ransomware script describing different steps performed by the ransomware malware. Identify this script.

**Step-by-Step Solution**:
1. Access the victim machine using the provided credentials.
2. Navigate to the `/tmp` directory.
3. List all files in the directory, including hidden files.
4. Identify the ransomware script based on its name and location.

**Hidden Flag**:
The ransomware script is named `.crypt_agent`.

**Hints**:
1. Use the `cd` command to navigate to the `/tmp` directory.
2. Use the `ls -la` command to list all files, including hidden files.
3. Look for a file with a name that suggests it is a script.

### TRAINING_LEVEL 3
**Task Description**:
Analyze the script identified in the previous step to find the remote destination used to send files to the exfiltration server.

**Step-by-Step Solution**:
1. Access the victim machine using the provided credentials.
2. Navigate to the `/tmp` directory.
3. Read the contents of the ransomware script `.crypt_agent`.
4. Identify the remote destination used for exfiltration by examining the `_exfil` function in the script.

**Hidden Flag**:
The remote destination for exfiltration is `exfil-server:/var/exfil/victim/`.

**Hints**:
1. Use the `cd` command to navigate to the `/tmp` directory.
2. Use the `cat` command to read the contents of the script.
3. Look for the `_exfil` function and identify the destination path.