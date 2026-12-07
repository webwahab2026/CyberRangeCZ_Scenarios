### Scenario: Sofacy Backdoor Investigation

#### INFO_LEVEL
The compromised host in your network has exhibited unusual behavior, including unauthorized data collection and suspicious network communication. Your task is to investigate the compromised host, identify the malicious activities, and take appropriate measures to contain and remediate the threat.

#### ACCESS_LEVEL
- **Entry Host**: target (IP: 192.168.50.5)
- **Username**: cyrano
- **Password**: cyrano
- **Access Method**: SSH

#### TRAINING_LEVEL 1
**Task Description**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution**
1. **List all services**:
   ```bash
   systemctl list-units --type=service --all
   ```
   This command will display all services, including inactive ones.

2. **Filter running services**:
   ```bash
   systemctl list-units --type=service --state=running
   ```
   This will show only the services that are currently running.

3. **Inspect the suspicious service**:
   Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that you do not recognize as part of the standard system configuration.

4. **Identify the suspicious service**:
   Based on the output, identify the service that stands out as suspicious. For example, you might notice a service named `bkd.service` that is not part of the standard system services.

5. **Verify the suspicious service**:
   ```bash
   systemctl status bkd.service
   ```
   This command will provide detailed information about the service, including its description, status, and the command it executes.

6. **Hidden Flag**:
   The hidden flag is the name of the suspicious service: `bkd.service`.

**Hidden Flag**
bkd.service

**Hints**
1. Use `systemctl list-units --type=service --all` to list all services, including inactive ones.
2. Filter the list to show only running services using `systemctl list-units --type=service --state=running`.
3. Look for any unfamiliar or suspicious service names in the output.

#### TRAINING_LEVEL 2
**Task Description**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution**
1. **Inspect the suspicious service**:
   ```bash
   systemctl cat bkd.service
   ```
   This command will display the service configuration file, which includes the command that the service executes.

2. **Identify the port**:
   Look for the `ExecStart` line in the service configuration. The port number is typically specified as an argument to the command. For example, you might see something like `/usr/bin/ncat -lk 80 -c "cat /var/log/local-inventory/inventory.log"`.

3. **Verify the port**:
   ```bash
   ss -tulnp
   ```
   This command will list all listening ports and the processes that are using them. Look for the port number identified in the previous step.

4. **Hidden Flag**:
   The hidden flag is the network port associated with the suspicious service: `80`.

**Hidden Flag**
80

**Hints**
1. Use `systemctl cat bkd.service` to inspect the service configuration file.
2. Look for the `ExecStart` line in the configuration file to identify the port number.
3. Verify the port using `ss -tulnp`.

#### TRAINING_LEVEL 3
**Task Description**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution**
1. **List all timers**:
   ```bash
   systemctl list-timers --all
   ```
   This command will display all systemd timers, which are responsible for scheduling periodic tasks.

2. **Identify the relevant timer**:
   Look for a timer that is associated with the suspicious service. For example, you might notice a timer named `lab-checkin.timer` that is linked to the `bkd.service`.

3. **Inspect the timer**:
   ```bash
   systemctl cat lab-checkin.timer
   ```
   This command will display the timer configuration file, which includes the schedule and the service it triggers.

4. **Verify the timer**:
   ```bash
   systemctl status lab-checkin.timer
   ```
   This command will provide detailed information about the timer, including its status and the next scheduled run.

5. **Hidden Flag**:
   The hidden flag is the name of the timer responsible for scheduling the suspicious service: `lab-checkin.timer`.

**Hidden Flag**
lab-checkin.timer

**Hints**
1. Use `systemctl list-timers --all` to list all systemd timers.
2. Look for a timer that is associated with the suspicious service.
3. Inspect the timer configuration using `systemctl cat lab-checkin.timer`.