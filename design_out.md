### Scenario: Kobalos Malware Investigation

#### INFO_LEVEL
The Kobalos malware is a complex, multiplatform backdoor that targets high-performance computing (HPC) clusters and other high-profile systems. It is known to grant remote access to the file system, spawn terminal sessions, and proxy connections to other infected servers. Kobalos also includes a credential stealer component that captures SSH credentials. In this scenario, you will investigate a compromised system to identify and mitigate the Kobalos malware.

#### ACCESS_LEVEL
You have SSH access to the `target` host with the following credentials:
- Username: cyrano
- Password: cyrano

You can use the following command to access the `target` host:
```bash
ssh cyrano@192.168.50.5
```

#### TRAINING_LEVEL 1
**Task Description**
Security monitoring has detected an unusual network-facing component on the compromised host. Investigate the running services and identify the service responsible for the suspicious activity.

**Step-by-Step Solution**
1. SSH into the `target` host using the provided credentials.
2. List all services to identify the suspicious one:
```bash
systemctl list-units --type=service --all
```
3. Look for any unfamiliar or suspicious service names. Pay attention to services with unusual descriptions or those that are not part of the standard system services.
4. The suspicious service is `lab-checkin.timer`.

**Hidden Flag**
lab-checkin.timer

**Hints**
1. Use `systemctl list-units --type=service --all` to list all services.
2. Look for services with unusual names or descriptions.
3. The suspicious service is related to periodic check-ins.

#### TRAINING_LEVEL 2
**Task Description**
An unfamiliar network service appears to be involved in unauthorized communication with an external system. Investigate the service and determine the network port associated with this communication.

**Step-by-Step Solution**
1. Investigate the suspicious service identified in the previous task:
```bash
systemctl cat lab-checkin.timer
```
2. Check the status of the service to see its configuration and recent activity:
```bash
systemctl status lab-checkin.timer
```
3. Look for the port number in the service configuration. The port number is specified in the `ExecStart` line.
4. The network port associated with this communication is `7070`.

**Hidden Flag**
7070

**Hints**
1. Use `systemctl cat lab-checkin.timer` to view the service configuration.
2. Look for the port number in the `ExecStart` line.
3. The port number is used for unauthorized communication.

#### TRAINING_LEVEL 3
**Task Description**
Investigators suspect that the suspicious data collection service automatically resumes after the system starts and continues to execute periodically. Determine which system component is responsible for scheduling this activity.

**Step-by-Step Solution**
1. List all timers to identify the one responsible for scheduling the suspicious service:
```bash
systemctl list-timers --all
```
2. Investigate the timer associated with the suspicious service:
```bash
systemctl cat lab-checkin.timer
```
3. Check the status of the timer to see its configuration and recent activity:
```bash
systemctl status lab-checkin.timer
```
4. The timer responsible for scheduling this activity is `lab-checkin.timer`.

**Hidden Flag**
lab-checkin.timer

**Hints**
1. Use `systemctl list-timers --all` to list all timers.
2. Look for the timer associated with the suspicious service.
3. The timer is responsible for scheduling the periodic execution of the service.