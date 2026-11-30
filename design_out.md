### INFO_LEVEL
**Scenario Title:** Linux.Proxy.10 Incident Response

**Scenario Description:**
You are an incident responder tasked with investigating a compromised Linux host infected with the Linux.Proxy.10 trojan. This trojan is designed to run a SOCKS5 proxy server on the infected device, allowing cybercriminals to remain anonymous online. Your mission is to identify the malicious activities, understand the infection vector, and gather evidence for further analysis.

**Learning Objectives:**
- Identify and analyze suspicious services and processes.
- Investigate systemd timers and services for persistence mechanisms.
- Examine network connections and communication patterns.
- Gather evidence of malicious activities for further analysis.

### ACCESS_LEVEL
**Entry Host:** victim
**Username:** cyrano
**Password:** cyrano
**Access Method:** SSH

### TRAINING_LEVEL
**Task 1: Suspicious Service Discovery**

**Task Description:**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity of periodically collecting `/etc/passwd`, home directory listings, and sensitive files, then exfiltrating them to a C2 server.

**Step-by-Step Solution:**
1. **List all services:**
   ```bash
   systemctl list-units --type=service --all
   ```
   Look for any unfamiliar or suspicious service names.

2. **Check the status of suspicious services:**
   ```bash
   systemctl status net-diag-harvest.service
   ```
   This will show you the details of the service, including the script it runs.

3. **Examine the script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   This script is responsible for collecting sensitive information and sending it to the C2 server.

4. **Identify the service name:**
   The service name is `net-diag-harvest.service`.

**Hidden Flag:**
The hidden flag is the service name: `net-diag-harvest.service`.

**Hints:**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Check the status of suspicious services with `systemctl status <service>`.
3. Examine the script with `cat /usr/local/lib/.netd/harvester.sh`.

---

**Task 2: Communication Port Discovery**

**Task Description:**
An unfamiliar network service appears to be involved in unauthorized communication with an external system for exfiltrating data to a C2 server. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution:**
1. **Examine the service definition:**
   ```bash
   systemctl cat net-diag-harvest.service
   ```
   This will show you the ExecStart line, which specifies the script launched by the service.

2. **Examine the script:**
   ```bash
   cat /usr/local/lib/.netd/harvester.sh
   ```
   Look for the port number used in the `nc` command.

3. **Identify the port number:**
   The port number is `18902`.

**Hidden Flag:**
The hidden flag is the port number: `18902`.

**Hints:**
1. Use `systemctl cat net-diag-harvest.service` to examine the service definition.
2. Look for the port number in the `nc` command within the script.
3. Examine the script with `cat /usr/local/lib/.netd/harvester.sh`.

---

**Task 3: Persistence Mechanism Discovery**

**Task Description:**
Investigators suspect that a mechanism keeps the Credential Harvester Service running across reboots and process termination. Determine which system component is responsible for this activity.

**Step-by-Step Solution:**
1. **List all timers:**
   ```bash
   systemctl list-timers --all
   ```
   Look for any unfamiliar or suspicious timer names.

2. **Examine the timer definition:**
   ```bash
   systemctl cat net-diag-harvest.timer
   ```
   This will show you the details of the timer, including the service it triggers.

3. **Identify the timer name:**
   The timer name is `net-diag-harvest.timer`.

**Hidden Flag:**
The hidden flag is the timer name: `net-diag-harvest.timer`.

**Hints:**
1. Use `systemctl list-timers --all` to list all timers.
2. Examine the timer definition with `systemctl cat net-diag-harvest.timer`.
3. Look for the service it triggers in the timer definition.