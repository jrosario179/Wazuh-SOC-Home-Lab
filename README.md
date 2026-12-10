# Wazuh-SOC-Home-Lab

Hands-on, cross-platform SOC home lab demonstrating SIEM
deployment, endpoint security monitoring, threat detection,
log analysis, security event correlation, custom detection
rule development, automated threat containment, incident
investigation, recovery verification, and formal incident
response reporting using Wazuh.

**Project Status:** Completed — 9 of 9 phases

**Featured Deliverable:** [INC-001 — Incident Investigation and Response Report (PDF)](reports/INC-001-Incident-Investigation-and-Response-Report.pdf)

## Project Overview

This project demonstrates the deployment and operation of a
Security Operations Center (SOC) home lab using Wazuh to monitor
Windows and Linux endpoints in a controlled virtual environment.

The lab focuses on collecting and analyzing security telemetry,
simulating suspicious activity, investigating security events,
correlating related activity, and validating security detection
and incident response capabilities.

Key implementations include:

- Centralized SIEM deployment and endpoint monitoring.
- Windows account activity and administrative privilege investigation.
- Linux SSH authentication and session analysis.
- Custom SOC security monitoring dashboards.
- Cross-platform File Integrity Monitoring (FIM).
- Custom Wazuh detection rule development and validation.
- Automated threat containment using Wazuh Active Response.
- Manual and automatic firewall recovery verification.
- End-to-end security incident investigation and response reporting.

The project concludes with a comprehensive incident investigation
(INC-001), documenting security event analysis, detection,
containment, remediation, recovery, evidence limitations,
MITRE ATT&CK mappings, and security recommendations.

All security activities were intentionally performed within
a controlled and authorized virtual lab environment.

## Project Objectives

- Deploy and configure a centralized Wazuh SIEM environment.
- Monitor Windows and Linux endpoints.
- Collect, index, and analyze security telemetry.
- Simulate suspicious activity in a controlled environment.
- Investigate Windows account and administrative group changes.
- Investigate successful and failed SSH authentication.
- Correlate security events using timestamps, SIDs, Logon IDs, and IP addresses.
- Create custom SOC security monitoring dashboards.
- Configure and validate real-time File Integrity Monitoring (FIM).
- Independently verify file integrity changes using SHA-256 hashes.
- Investigate security alerts, rule IDs, and severity levels.
- Map applicable security activity to MITRE ATT&CK techniques.
- Develop, troubleshoot, and validate custom detection rules.
- Implement frequency-based and source IP-based event correlation.
- Configure and validate Wazuh Active Response.
- Implement automated threat containment through source IP blocking.
- Investigate Linux firewall modifications using iptables.
- Perform manual firewall rule rollback and recovery procedures.
- Configure and validate automatic Active Response reversal.
- Verify network connectivity following containment and recovery.
- Troubleshoot SIEM configuration and service failures.
- Conduct an end-to-end security incident investigation.
- Reconstruct a consolidated security incident timeline.
- Evaluate incident severity, potential impact, and evidence limitations.
- Document containment, remediation, and recovery procedures.
- Develop security recommendations and preventive measures.
- Produce a formal incident investigation and response report.

## Technologies Used

### Virtualization and Operating Systems
- VMware Workstation
- Ubuntu Server 24.04
- Windows 10 Pro

### SIEM and Security Monitoring
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Wazuh Agent
- Filebeat
- Microsoft Sysinternals Sysmon
- Sysmon for Linux
- Wazuh File Integrity Monitoring (FIM)
- Wazuh Active Response
- Wazuh Custom Ruleset

### Security Telemetry and Analysis
- Windows Security Event Logs
- Linux journald
- SSH authentication logs
- Pluggable Authentication Modules (PAM)
- Wazuh Active Response logs
- Dashboard Query Language (DQL)
- MITRE ATT&CK Framework
- SHA-256 cryptographic hashing

### Administration and Configuration
- PowerShell
- Windows Command Prompt (CMD)
- Bash
- XML
- OpenSSH
- iptables
- systemd
- PCRE2 Regular Expressions
- Get-FileHash
- Test-NetConnection

### Documentation and Version Control
- GitHub
- Markdown
- Google Docs

## Lab Architecture

The lab consists of three virtual machines hosted on VMware
Workstation within a controlled virtual network.

| Component | Operating System | IP Address | Role |
|---|---|---|---|
| Wazuh Server | Ubuntu Server 24.04 | 192.168.62.128 | Centralized SIEM |
| Windows Endpoint | Windows 10 Pro | 192.168.62.130 | Monitored endpoint |
| Linux Endpoint | Ubuntu Server 24.04 | 192.168.62.129 | Monitored endpoint |

### Architecture Diagram

```mermaid
flowchart TD
    W["Windows 10 Pro<br/>Agent 001<br/>192.168.62.130"]
    L["Ubuntu Server 24.04<br/>Agent 002<br/>192.168.62.129"]

    W -->|Security Telemetry| M
    L -->|Security Telemetry| M
    W -->|SSH Testing| L

    subgraph S["Wazuh Server - 192.168.62.128"]
        M["Wazuh Manager"]
        M -->|Filebeat| I["Wazuh Indexer"]
        I --> D["Wazuh Dashboard"]
    end

    M -.->|Active Response Instruction| L
```

### Architecture Overview

- Windows and Linux endpoints forward security telemetry
  to the centralized Wazuh manager.
- Sysmon provides enhanced endpoint visibility.
- Wazuh processes security events and generates alerts.
- The Wazuh indexer stores searchable security data.
- The Wazuh dashboard provides centralized monitoring
  and investigation capabilities.
- File Integrity Monitoring detects changes to monitored
  files and directories.
- Active Response enables automated containment on
  monitored endpoints.

All security simulations are conducted within the
controlled virtual lab environment.

---  

## Phase 1: Wazuh Infrastructure Deployment

### 1. Virtual Machine Configuration

Configured a virtual machine with the necessary CPU, memory, storage, and network resources to host Ubuntu Server and the Wazuh SIEM infrastructure.

![Virtual Machine Configuration](screenshots/01-vm-configuration.png)

### 2. Ubuntu Server Verification

Verified the operating system, kernel version, hostname, and system architecture of the virtual machine.

![Ubuntu Server](screenshots/02-ubuntu-server.png)

### 3. Hardware Resources

Reviewed the available CPU, memory, and storage resources allocated to the Wazuh server.

![Hardware Resources](screenshots/03-server-resources.png)

### 4. Network Configuration

Reviewed network interfaces, IP addresses, and routing information to verify the server's network configuration.

![Network Configuration](screenshots/04-network-configuration.png)

### 5. Wazuh Service Verification

Verified the operational status of the core Wazuh services:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat

![Wazuh Running Services](screenshots/05-wazuh-services.png)

### 6. Installed Package Verification

Reviewed installed Wazuh packages and their software versions.

![Installed Packages](screenshots/06-wazuh-packages.png)

### 7. Listening Network Ports

Identified listening TCP and UDP ports and their associated services to understand the communication requirements of the Wazuh infrastructure.
Command: sudo ss -tulpn

![Listening Network Ports](screenshots/07-listening-ports.png)

### 8. Wazuh Dashboard Verification

Accessed the Wazuh dashboard to verify that the centralized security monitoring interface was operational.

![Wazuh Dashboard](screenshots/08-wazuh-dashboard.png)

----

## Phase 2: Endpoint Agent Deployment and Sysmon Integration

### Objective

Deploy Wazuh agents on Windows and Linux endpoints, integrate Sysmon for enhanced system visibility, and verify that endpoint telemetry is successfully collected and forwarded to the centralized Wazuh SIEM.

### Endpoint Configuration

| Component | Windows Endpoint | Linux Endpoint |
|---|---|---|
| Agent Name | JROSA-Windows | JROSA-Linux |
| Agent ID | 001 | 002 |
| Operating System | Windows 10 Pro | Ubuntu 24.04 |
| Wazuh Agent | 4.14.10 | 4.14.10 |
| Sysmon Version | 15.22 | 1.6.0 |
| Hypervisor | VMware Workstation | VMware Workstation |

### 1. Windows Wazuh Agent Deployment

Downloaded and installed the Wazuh agent on the Windows 10 virtual machine using administrative PowerShell.

Configured the agent to communicate with the centralized Wazuh manager and assigned it the name JROSA-Windows.

Started the Wazuh service using the following command:

```powershell
NET START Wazuh
```

The service started successfully.

![Windows Agent Installation](screenshots/09-download-install-agent-windows.png)

### 2. Windows Agent Connectivity Verification

Accessed the Wazuh dashboard to verify that the Windows endpoint was successfully registered and actively communicating with the Wazuh manager.

The dashboard displayed the following endpoint information:

- Agent ID and registration status
- Operating system information
- System inventory
- Security events
- Vulnerability detection findings
- Security configuration assessment
- MITRE ATT&CK mappings

The Windows agent was confirmed to be active.

![Windows Agent Running](screenshots/10-windows-agent-running.png)

### 3. Linux Wazuh Agent Deployment

Downloaded and installed the Wazuh agent package on a separate Ubuntu virtual machine.

Configured the Wazuh manager address and assigned the endpoint the agent name JROSA-Linux.

The installation successfully deployed Wazuh Agent version 4.14.10.

![Linux Agent Installation](screenshots/11-dowlonad-install-agent-linux.png)

### 4. Linux Agent Service Activation

Configured the Linux Wazuh agent to start automatically at system boot and started the service.

**Commands used:**

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

![Linux Agent Service Activation](screenshots/12-start-linux-agent.png)

### 5. Windows Sysmon Installation

Installed Microsoft Sysinternals System Monitor (Sysmon) on the Windows endpoint to provide enhanced visibility into system activity.

Sysmon provides detailed telemetry related to process execution, file creation, network connections, and other system activities depending on its configuration.

Executed the installation using administrative PowerShell.

**Command used:**

```powershell
.\Sysmon.exe -i .\sysmonconfig.xml
```

The configuration file was successfully validated, and the Sysmon service and driver were installed and started.

![Windows Sysmon Installation](screenshots/14-start-sysmon-windows.png)

### 6. Windows Sysmon Log Collection Configuration

Modified the Wazuh agent configuration file (ossec.conf) to collect events from the Sysmon Operational event channel.

**Configuration added:**

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

This configuration enables the Wazuh agent to collect Windows Sysmon events and forward them to the centralized Wazuh manager.

![Windows Sysmon Configuration](screenshots/15-configure-sysmon-data-windows.png)

### 7. Windows Sysmon Telemetry Verification

Verified that Sysmon events generated by the Windows endpoint were successfully received and indexed by Wazuh.

Reviewed an event within the Wazuh archives index containing:

- Agent name: JROSA-Windows
- Agent ID: 001
- Process image
- Process ID
- Process GUID
- Target filename
- User context
- Event timestamp
- Sysmon Operational event channel

The captured event showed PowerShell creating a temporary script policy test file under the SYSTEM account.

This provided evidence that Windows endpoint telemetry was successfully collected and available for security analysis.

![Windows Sysmon Telemetry](screenshots/16-sysmon-operational-windows.png)

### 8. Linux Sysmon Repository Configuration

Configured the Microsoft package repository on the Ubuntu endpoint to enable installation of Sysmon for Linux.

**Commands used:**

```bash
wget -q https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb

sudo dpkg -i packages-microsoft-prod.deb
```

![Microsoft Repository Configuration](screenshots/17-install-sysmon-ubuntu.png)

### 9. Linux Sysmon Package Installation

Updated the Ubuntu package repository and installed Sysmon for Linux.

**Commands used:**

```bash
sudo apt-get update
sudo apt-get install sysmonforlinux
```

The installation included Sysmon for Linux and the required Sysinternals eBPF dependency.

![Linux Sysmon Installation](screenshots/18-install-sysmon-linux-end.png)

### 10. Linux Sysmon Configuration Download

Downloaded the collect-all.xml configuration file from Microsoft's MSTIC-Sysmon GitHub repository.

**Command used:**

```bash
wget https://raw.githubusercontent.com/microsoft/MSTIC-Sysmon/refs/heads/main/linux/configs/collect-all.xml
```

The configuration was used to enable broad system telemetry collection within the lab environment.

![Linux Sysmon Configuration Download](screenshots/19-download-sysmon-configuration-file.png)

### 11. Linux Sysmon Activation

Installed and configured Sysmon using the downloaded XML configuration file.

**Command used:**

```bash
sudo sysmon -i collect-all.xml
```

Sysmon successfully validated the configuration and enabled its systemd service.

![Linux Sysmon Activation](screenshots/20-sysmon-installed.png)

### 12. Linux Sysmon Telemetry Verification

Verified that Linux Sysmon events were successfully received and indexed by Wazuh.

Reviewed a Linux Sysmon Event ID 11 (FileCreate) event generated by the monitored endpoint.

**Observed event information:**

| Field | Value |
|---|---|
| Agent Name | JROSA-Linux |
| Agent ID | 002 |
| Event Provider | Linux-Sysmon |
| Event ID | 11 |
| Event Type | FileCreate |
| Process | wazuh-agentd |
| User | wazuh |

The event showed the Wazuh agent process creating a temporary state file.

This confirmed that Linux endpoint telemetry was successfully collected and forwarded to the centralized Wazuh environment.

![Linux Sysmon Telemetry](screenshots/21-agent-sysmon-running.png)

### Phase 2 Results

Successfully established centralized endpoint monitoring for both Windows and Linux virtual machines.

**Completed objectives:**

- Deployed Windows and Linux Wazuh agents.
- Established endpoint communication with the Wazuh manager.
- Installed Sysmon on both operating systems.
- Configured Windows Sysmon event collection.
- Verified Windows and Linux telemetry ingestion.
- Reviewed raw endpoint events within the Wazuh archives index.

---

## Phase 3 — User Account Monitoring and Privilege Escalation Detection

### Objective

Simulate security-sensitive Windows user account activity and investigate the resulting security events using Wazuh.

### 3.1 — Simulating Suspicious User Account Activity

Using an elevated Windows Command Prompt, I performed the following actions to generate security telemetry:

- Enabled the built-in Guest account.
- Reset the Guest account password.
- Created a local user account named `student1`.
- Added `student1` to the local Administrators group.
- Verified administrative group membership.
- Deleted the `student1` account.

These activities simulate behaviors associated with unauthorized account creation, privilege escalation, and persistence.

![Windows User Account Activity Simulation](screenshots/windows-account-creation-test.png)

*Figure 1 — Simulation of Windows user account creation, administrative privilege assignment, and account deletion. Passwords have been redacted for security purposes.*

### 3.2 — Windows User Account Creation (Event ID 4720)

To investigate user account creation, I applied the following filters in the Wazuh dashboard:

- `agent.name: JROSA-Windows`
- `data.win.system.eventID: 4720`

The search returned one matching event, confirming that Wazuh successfully collected the Windows account creation event.

![Windows Account Creation Event](screenshots/windows-agent-creation-eventid.png)

*Figure 2 — Investigation of Windows Security Event ID 4720 in Wazuh.*

**Investigation findings:**

| Field | Value |
|---|---|
| Event ID | 4720 |
| Action | User account created |
| Initiating account | Virtual |
| Target account | student1 |
| Event Record ID | 9833 |
| Logon ID | 0x133B67 |
| Endpoint | DESKTOP-KQ8D7MG |

**Security implications:**

Unauthorized account creation may indicate an attacker attempting to establish persistence or maintain access to a compromised endpoint.

This behavior is associated with MITRE ATT&CK T1136.001 — Create Account: Local Account.

### 3.3 — Administrative Group Modification (Event ID 4732)

To investigate administrative privilege assignment, I searched
the Wazuh dashboard using the following filters:

- `agent.name: JROSA-Windows`
- `data.win.system.eventID: 4732`

The search returned two matching events. I investigated the
event associated with the local Administrators group.

![Administrative Group Modification](screenshots/windows-account-admin-security-alert.png)

**Investigation findings:**

| Field | Value |
|---|---|
| Event ID | 4732 |
| Action | Member added to a security-enabled local group |
| Initiating account | Virtual |
| Target account | student1 (identified through SID correlation) |
| Target group | Administrators |
| Group domain | Builtin |
| Event Record ID | 9838 |
| Logon ID | 0x133B67 |
| Endpoint | DESKTOP-KQ8D7MG |

Although the member account name was not displayed in the event,
I correlated its Security Identifier (SID) with Event IDs 4720
and 4726 to identify the affected account as student1.

**Security implications:**

Unauthorized additions to the local Administrators group
may indicate privilege escalation, unauthorized access,
or an attempt to establish persistence.

In a production environment, I would verify the authorization
of the group modification, investigate the initiating account,
and review subsequent privileged activity.

### 3.4 — Windows User Account Deletion (Event ID 4726)

To investigate account deletion, I applied the following filters in the Wazuh dashboard:

- `agent.name: JROSA-Windows`
- `data.win.system.eventID: 4726`

The search returned one matching event, confirming the deletion of the previously created local user account.

![Windows Account Deletion Event](screenshots/windows-agent-deletion-eventid.png)

*Figure 3 — Investigation of Windows Security Event ID 4726 in Wazuh.*

**Investigation findings:**

| Field | Value |
|---|---|
| Event ID | 4726 |
| Action | User account deleted |
| Initiating account | Virtual |
| Target account | student1 |
| Event Record ID | 9844 |
| Logon ID | 0x133B67 |
| Endpoint | DESKTOP-KQ8D7MG |

**Security implications:**

Unexpected account deletion may indicate unauthorized administrative activity, disruption of legitimate user access, or an attacker removing an account previously used during an intrusion.

### 3.5 — Event Correlation and Analysis

By comparing both Windows security events, I identified:

- The same initiating account (Virtual).
- The same target account (student1).
- Matching target account Security Identifiers (SIDs).
- Matching Logon IDs across both events.
- The same monitored Windows endpoint.
- Account creation followed by account deletion.

These findings allowed me to reconstruct the user account activity and demonstrate security event correlation using Wazuh.

In a production environment, I would verify whether these activities were authorized, investigate associated authentication events, and review administrative group changes for evidence of unauthorized privilege escalation.

### Completed Objectives

- Simulated security-sensitive Windows account activity.
- Verified Windows security event collection in Wazuh.
- Filtered security events using Windows Event IDs.
- Investigated user account creation and deletion.
- Investigated administrative group modifications.
- Identified initiating and target accounts.
- Correlated related security events using SIDs and Logon IDs.
- Evaluated potential security implications.

---

## Phase 4 — Linux SSH Authentication and Session Monitoring

### Objective

Simulate successful and failed SSH authentication attempts,
investigate Linux authentication logs, and correlate session
activity using the Wazuh SIEM platform.

### 4.1 — Successful SSH Authentication

Using PowerShell on the Windows endpoint, I established an SSH
connection to the Ubuntu endpoint using a valid local user account.

![Successful SSH Login](screenshots/ubuntu-successful-ssh-login.png)

*Figure 1 — Successful SSH authentication to the Ubuntu endpoint.*

To investigate the corresponding authentication event,
I searched the Wazuh archives using the following DQL query:

`jrosa AND accepted`

The search returned one matching event, confirming successful
password-based SSH authentication.

![Wazuh Successful SSH Authentication](screenshots/ubuntu-accepted-ssh-login.png)

*Figure 2 — Investigation of a successful SSH authentication event in Wazuh.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent name | JROSA-Linux |
| Agent ID | 002 |
| Destination user | jrosa |
| Source IP | 192.168.62.130 |
| Destination IP | 192.168.62.129 |
| Source port | 50338 |
| Authentication method | Password |
| Decoder | sshd |
| Result | Authentication accepted |
| Log timestamp (UTC) | Nov 30, 2026, 21:01:18 |

**Security implications:**

Monitoring successful SSH authentication helps security analysts
identify remote access activity and establish normal user behavior.

Unexpected successful authentication from unfamiliar source IP
addresses or during unusual hours may indicate unauthorized access
or compromised credentials.

### 4.2 — Failed SSH Authentication

To simulate unauthorized authentication activity, I attempted
to establish an SSH connection using a nonexistent user account
named `fakeuser`.

The authentication attempts were rejected, resulting in
permission-denied messages.

![Failed SSH Authentication](screenshots/ubuntu-denied-ssh-login.png)

*Figure 3 — Failed SSH authentication using an invalid username.*

To investigate this activity, I searched Wazuh using the
following DQL query:

`fakeuser`

The search returned 13 related log records within a
15-minute search window.

I expanded an event showing that an SSH connection involving
the invalid account was closed before authentication completed.

![Wazuh Failed SSH Authentication Investigation](screenshots/ubuntu-connection-closed-ssh-login.png)

*Figure 4 — Investigation of an invalid SSH user connection in Wazuh.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent name | JROSA-Linux |
| Agent ID | 002 |
| Attempted username | fakeuser |
| Source IP | 192.168.62.129 |
| Source port | 57670 |
| Decoder | sshd |
| Log source | journald |
| Related log records | 13 |
| Result | Connection closed before authentication |

**Security implications:**

Repeated authentication failures involving invalid usernames
may indicate credential guessing, account enumeration,
or attempted brute-force activity.

This controlled simulation represents behavior associated
with MITRE ATT&CK T1110 — Brute Force.

In a production environment, I would investigate the
frequency of authentication failures, source IP addresses,
targeted usernames, and any subsequent successful logins.

### 4.3 — SSH Session Monitoring

To investigate the SSH session lifecycle, I established
another successful SSH connection to the Ubuntu endpoint
and terminated the session using the `exit` command.

![SSH Session Login and Logout](screenshots/ubuntu-login-exit-log.png)

*Figure 5 — Establishing and terminating an SSH session.*

I searched Wazuh using the following DQL query:

`jrosa AND session`

The search returned eight related log records within a
30-minute search window.

#### SSH Session Opened

![SSH Session Opened](screenshots/ubuntu-login-session-open.png)

*Figure 6 — PAM login session opened event collected by Wazuh.*

#### SSH Session Closed

![SSH Session Closed](screenshots/ubuntu-login-session-closed.png)

*Figure 7 — PAM login session closed event collected by Wazuh.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent name | JROSA-Linux |
| User account | jrosa |
| Hostname | ubuntu |
| Decoder | pam |
| Program | sshd |
| Process ID (PID) | 3186 |
| Log source | journald |
| Session opened (UTC) | 21:19:35 |
| Session closed (UTC) | 21:19:41 |
| Approximate session duration | 6 seconds |

By comparing the session-opened and session-closed events,
I identified the same username, endpoint, SSH process ID,
and corresponding timestamps.

This allowed me to reconstruct the SSH session lifecycle
and determine its approximate duration.

### 4.4 — Security Analysis and Event Correlation

The investigation demonstrated the ability to distinguish
successful authentication, failed authentication, and
SSH session activity using Linux security telemetry.

| Activity | Observation |
|---|---|
| Successful SSH login | Valid credentials accepted |
| Failed SSH login | Invalid username and denied authentication |
| Invalid user connection | Connection closed before authentication |
| Session opened | PAM login session established |
| Session closed | PAM login session terminated |

In a production environment, these events could be correlated
to investigate:

- Unauthorized remote access attempts.
- Repeated authentication failures.
- Potential brute-force attacks.
- Suspicious successful authentication.
- Abnormal SSH session activity.
- Potentially compromised user accounts.

All authentication activity was intentionally generated
within an isolated lab environment for security monitoring
and investigation purposes.

### Completed Objectives

- Established successful SSH connections.
- Simulated failed SSH authentication attempts.
- Investigated Linux authentication logs in Wazuh.
- Analyzed SSH and PAM security events.
- Identified source and destination IP addresses.
- Investigated invalid user authentication activity.
- Correlated SSH session opening and closing events.
- Calculated approximate SSH session duration.
- Evaluated potential security implications.

---

## Phase 5 — Custom SOC Dashboard Creation and Security Monitoring

### Objective

Create a centralized security monitoring dashboard in Wazuh
to visualize authentication failures, Windows account
modifications, and suspicious SSH activity across monitored
Windows and Linux endpoints.

### 5.1 — SOC Dashboard Creation

I created a custom Wazuh dashboard named
`JROSA - Basic SOC Activity Overview` to consolidate
security telemetry into a centralized monitoring interface.

The dashboard contains three security visualizations:

- Failed Windows logon metric
- Windows account changes over time
- Linux failed SSH authentication activity

![Wazuh SOC Dashboard](screenshots/wazuh-soc-dashboard.png)

*Figure 1 — Custom SOC dashboard displaying Windows and Linux
security activity over a 24-hour monitoring period.*

### 5.2 — Dashboard Visualizations

#### Failed Windows Logons

Created a metric visualization to display the total number
of failed Windows logon events within the selected time range.

The dashboard displayed three matching events during the
24-hour monitoring period.

This visualization helps identify unusual authentication
activity and potential credential-based threats.

#### Windows Account Changes Over Time

Created a time-series visualization to monitor Windows
account and security group modifications.

The visualization displayed the following Windows Security
Event IDs:

| Event ID | Description |
|---|---|
| 4738 | User account changed |
| 4724 | Attempt to reset an account password |
| 4722 | User account enabled |
| 4732 | Member added to a security-enabled local group |
| 4733 | Member removed from a security-enabled local group |

This visualization helps security analysts identify
potentially unauthorized account modifications,
administrative privilege changes, and suspicious
identity-related activity.

#### Linux Failed SSH Authentication Activity

Created a data table to display failed SSH authentication
activity collected from the Ubuntu endpoint.

The table includes:

- Agent name
- Event timestamp
- Source username
- Destination username
- Source IP address
- Event count

The dashboard displayed five matching records involving
the invalid username `fakeuser` and the following
source IP addresses:

- 192.168.62.130
- 192.168.62.129

This visualization provides visibility into unauthorized
authentication attempts and potential credential
guessing activity.

### 5.3 — Security Analysis

The centralized dashboard provides visibility into security
activity across multiple operating systems without requiring
individual searches for every event.

In a production SOC environment, similar dashboards could
assist analysts with:

- Monitoring authentication failures.
- Identifying suspicious account modifications.
- Investigating unauthorized administrative changes.
- Identifying potentially suspicious source IP addresses.
- Recognizing unusual authentication patterns.
- Prioritizing security investigations.

### Completed Objectives

- Created a custom security monitoring dashboard in Wazuh.
- Configured metric visualizations.
- Configured time-series visualizations.
- Configured security event data tables.
- Visualized Windows authentication failures.
- Monitored Windows account and group modifications.
- Visualized Linux failed SSH authentication activity.
- Consolidated Windows and Linux security telemetry.

---

## Phase 6 — Cross-Platform File Integrity Monitoring (FIM) and Alert Investigation

### Objective

Configure and validate real-time File Integrity Monitoring
(FIM) across Windows and Linux endpoints to detect potentially
unauthorized modifications and deletions of sensitive files.

### 6.1 — Windows File Integrity Monitoring Configuration

I created a directory on the Windows endpoint to simulate
a location containing sensitive company information.

Monitored directory:

`C:\CompanyData`

A test file named `payroll.txt` was created to represent
sensitive company payroll information.

To enable real-time monitoring, I modified the Wazuh
agent's `ossec.conf` configuration file and added the
following entry within the `syscheck` section:

```xml
<directories realtime="yes">C:\CompanyData</directories>
```

![Windows FIM Configuration](screenshots/windows-modified-ossec-file.png)

*Figure 1 — Configuring real-time file integrity monitoring on Windows.*

The Wazuh agent was restarted to apply the configuration changes.

### 6.2 — Windows File Modification and Deletion

To validate the FIM configuration, I performed the
following actions:

- Modified the contents of `payroll.txt`.
- Deleted `payroll.txt` from the monitored directory.
- Investigated the resulting Wazuh security alerts.

![Windows File Deletion](screenshots/windows-payroll-file-deleted.png)

*Figure 2 — CompanyData directory following deletion of the payroll file.*

I navigated to File Integrity Monitoring > Events
in the Wazuh dashboard and applied the following filters:

- `manager.name: wazuh`
- `rule.groups: syscheck`
- `agent.id: 001`

Index pattern: `wazuh-alerts-*`

![Windows FIM Alerts](screenshots/windows-fim-modified-deleted.png)

*Figure 3 — Wazuh alerts confirming Windows file modification and deletion.*

**Investigation findings:**

| Field | Modification Alert | Deletion Alert |
|---|---|---|
| Agent | JROSA-Windows | JROSA-Windows |
| Agent ID | 001 | 001 |
| File | payroll.txt | payroll.txt |
| Event | Modified | Deleted |
| Rule ID | 550 | 553 |
| Rule level | 7 | 7 |
| Description | Integrity checksum changed | File deleted |
| Timestamp | 18:25:17 | 18:26:25 |

Wazuh successfully detected both changes to the monitored
file, validating the Windows FIM configuration.

### 6.3 — Linux File Integrity Monitoring Configuration

I replicated the file integrity monitoring configuration
on the Ubuntu endpoint to validate cross-platform
security monitoring.

Using elevated privileges, I created a directory and
test file containing simulated payroll information.

```bash
sudo su -
mkdir /opt/company-data
echo "payroll data" > /opt/company-data/test.txt
```

I then modified the Wazuh agent configuration file:

```bash
nano /var/ossec/etc/ossec.conf
```

![Linux FIM Setup Commands](screenshots/ubuntu-commands-run.png)

*Figure 4 — Creating the Linux test directory and configuring the Wazuh agent.*

Within the `syscheck` section, I added the following
configuration:

```xml
<directories realtime="yes">/opt/company-data</directories>
```

![Linux Real-Time FIM Configuration](screenshots/ubuntu-fim-realtime-enabled.png)

*Figure 5 — Enabling real-time file integrity monitoring on Ubuntu.*

I restarted the Wazuh agent to apply the configuration:

```bash
systemctl restart wazuh-agent.service
```

### 6.4 — Linux File Modification Investigation

To generate a file integrity alert, I modified the
contents of the monitored test file:

```bash
nano /opt/company-data/test.txt
```

I navigated to File Integrity Monitoring > Events
and applied the following filters:

- `manager.name: wazuh`
- `rule.groups: syscheck`
- `agent.id: 002`

Index pattern: `wazuh-alerts-*`

![Linux File Modification Alert](screenshots/ubuntu-fim-test-changed.png)

*Figure 6 — Wazuh detecting an integrity checksum change on Ubuntu.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent | JROSA-Linux |
| Agent ID | 002 |
| File path | /opt/company-data/test.txt |
| Event | Modified |
| Rule ID | 550 |
| Rule level | 7 |
| Description | Integrity checksum changed |
| Timestamp | 18:35:36 |

The generated alert confirmed that Wazuh successfully
detected a modification to the monitored Linux file.

### 6.5 — Linux File Deletion Investigation

To validate file deletion detection, I removed the
monitored test file using the following command:

```bash
rm /opt/company-data/test.txt
```

![Linux File Deletion Command](screenshots/ubuntu-fim-deletion-command.png)

*Figure 7 — Deleting the monitored file from the Ubuntu endpoint.*

Wazuh subsequently generated a file deletion alert.

![Linux File Deletion Alert](screenshots/ubuntu-fim-deletion.png)

*Figure 8 — Wazuh detecting the deletion of the monitored Linux file.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent | JROSA-Linux |
| Agent ID | 002 |
| File path | /opt/company-data/test.txt |
| Event | Deleted |
| Rule ID | 553 |
| Rule level | 7 |
| Description | File deleted |
| Timestamp | 18:37:40 |

### 6.6 — Cross-Platform Alert Analysis

The investigation confirmed that Wazuh successfully
detected file modifications and deletions across both
monitored operating systems.

| Detection Capability | Windows | Linux |
|---|---|---|
| Real-time FIM configuration | Successful | Successful |
| File modification detection | Successful | Successful |
| File deletion detection | Successful | Successful |
| Security alert generation | Successful | Successful |
| Rule ID identification | Successful | Successful |
| Alert severity identification | Successful | Successful |

Four file integrity alerts were verified across
the two endpoints.

**Wazuh rules observed:**

| Rule ID | Level | Description |
|---|---|---|
| 550 | 7 | Integrity checksum changed |
| 553 | 7 | File deleted |

### 6.7 — Security Implications

File Integrity Monitoring provides visibility into
potentially unauthorized changes to sensitive files
and critical system resources.

Unexpected file modifications or deletions may indicate:

- Unauthorized data modification.
- Insider threats.
- Data tampering.
- Accidental deletion of sensitive information.
- Malicious destruction of business-critical files.
- Potential compromise of system integrity.

In a production SOC environment, I would investigate
whether the changes were authorized, identify the
responsible user or process using additional telemetry,
review related endpoint activity, and assess the
potential business impact before determining an
appropriate response.

### Completed Objectives

- Configured real-time File Integrity Monitoring on Windows.
- Configured real-time File Integrity Monitoring on Linux.
- Modified Wazuh agent configuration files.
- Simulated sensitive file modifications and deletions.
- Verified cross-platform file integrity alert generation.
- Investigated Wazuh rule IDs and severity levels.
- Analyzed file integrity checksum changes.
- Compared Windows and Linux detection capabilities.
- Evaluated potential security implications.

---


---

## Phase 7 — Custom Detection Rule Development

### Objective

Develop and validate a custom Wazuh detection rule to identify
potentially unauthorized enablement of the built-in Windows
Guest account.

### 7.1 — Windows Guest Account Enablement Detection

Windows Security Event ID 4722 is generated when a user account
is enabled.

Although Wazuh already monitors general account enablement,
I developed a dedicated detection rule to identify activity
involving the built-in Guest account and generate a
higher-severity alert.

### 7.2 — Custom Rule Configuration

I configured custom rule 100002 in the Wazuh manager's
`local_rules.xml` configuration file.

Configuration file location:

`/var/ossec/etc/rules/local_rules.xml`

The rule matches Windows Event ID 4722 and a target Security
Identifier (SID) ending in `-501`, which represents the relative
identifier (RID) of the built-in Guest account.

SID-based detection is designed to identify the Guest account
even if its username has been changed.

**Corrected custom rule configuration:**

```xml
<group name="windows,windows_security,account_changed,adduser,">

  <rule id="100002" level="10">
    <if_sid>60109</if_sid>

    <field name="win.system.eventID">^4722$</field>

    <field name="win.eventdata.targetSid" type="pcre2">-501$</field>

    <description>Windows: Guest account enabled on $(win.system.computer) by $(win.eventdata.subjectUserName).</description>

    <mitre>
      <id>T1098</id>
    </mitre>

    <group>account_changed,guest_account_enabled,persistence,</group>
  </rule>

</group>
```

**Detection configuration:**

| Field | Value |
|---|---|
| Custom rule ID | 100002 |
| Parent rule ID | 60109 |
| Windows Event ID | 4722 |
| Configured rule level | 10 |
| Log source | Windows Security Event Logs |
| Target account | Built-in Guest |
| Detection field | win.eventdata.targetSid |
| Matching pattern | `-501$` |
| Regex engine | PCRE2 |
| MITRE ATT&CK | T1098 — Account Manipulation |

### 7.3 — Account Enablement Simulation

To validate the custom detection rule, I enabled the
built-in Guest account on the monitored Windows endpoint
to simulate a potentially unauthorized account change.

Wazuh successfully collected the resulting Windows
Security events.

However, during initial testing, the default Wazuh
rules detected the activity while the custom rule
failed to trigger.

**Initial investigation findings:**

| Event ID | Rule ID | Description |
|---|---|---|
| 4722 | 60109 | User account enabled or created |
| 4738 | 60110 | User account changed |

These results confirmed that Windows security telemetry
was successfully collected and processed by Wazuh.

### 7.4 — Detection Troubleshooting

I reviewed the custom detection rule and identified an
incorrect field comparison.

The rule was comparing the target username against
a SID-based regular expression.

![Initial Custom Rule Configuration](screenshots/windows-wazuh-custom-rule-monitor-guest-account.png)

*Figure 1 — Initial custom Wazuh rule configuration
showing the field mismatch before correction.*

**Incorrect configuration:**

```xml
<field name="win.eventdata.targetUserName" type="pcre2">-501$</field>
```

**Corrected configuration:**

```xml
<field name="win.eventdata.targetSid" type="pcre2">-501$</field>
```

The corrected configuration evaluates the target account's
Security Identifier instead of its username.

After correcting the detection logic, I repeated the
account enablement simulation to validate the custom rule.

### 7.5 — Successful Custom Detection Validation

Wazuh successfully triggered custom rule 100002 following
the Guest account enablement activity.

![Successful Custom Wazuh Alert](screenshots/windows-wazuh-alerts-rule-100002.png)

*Figure 2 — Successful custom detection of Windows
Guest account enablement.*

**Investigation findings:**

| Field | Value |
|---|---|
| Agent | JROSA-Windows |
| Event ID | 4722 |
| Custom rule ID | 100002 |
| Configured rule level | 10 |
| Endpoint | DESKTOP-KQ8D7MG |
| Initiating account | Virtual |
| Event date | December 4, 2026 |
| Timestamp | 15:32:54.861 |
| Detection result | Successful |

**Generated alert description:**

> Windows: Guest account enabled on DESKTOP-KQ8D7MG by Virtual.

The generated alert dynamically identified the affected
endpoint and the account responsible for enabling
the Guest account.

This confirmed that the custom detection rule was
successfully configured and operational within the
lab environment.

### 7.6 — Security Implications

Unauthorized Guest account enablement may indicate:

- Unauthorized account manipulation.
- Unauthorized security configuration changes.
- Attempts to establish persistence.
- Potential insider threats.
- Attempts to gain unauthorized system access.

This detection is mapped to MITRE ATT&CK
T1098 — Account Manipulation.

In a production SOC environment, I would investigate
whether the account enablement was authorized,
identify the initiating account, review related
authentication events, and determine whether the
Guest account should be disabled.

The alert itself does not establish malicious intent
and requires further investigation.

### 7.7 — Detection Limitations

The custom rule detects events associated with enabling
the built-in Guest account.

It does not identify Guest accounts that were already
enabled before monitoring began.

Additional validation could include:

- Testing detection against a renamed Guest account.
- Enabling a regular user account to verify that the
  custom rule does not generate an unrelated alert.
- Implementing security configuration assessment
  checks to identify already-enabled Guest accounts.

### Completed Objectives

- Developed a custom Wazuh XML detection rule.
- Implemented parent-child rule matching.
- Configured SID-based account detection.
- Implemented PCRE2 regular expression matching.
- Simulated Windows Guest account enablement.
- Investigated default Wazuh security alerts.
- Troubleshot and corrected custom detection logic.
- Successfully validated custom rule 100002.
- Verified dynamic alert descriptions.
- Mapped the detection to MITRE ATT&CK T1098.
- Evaluated security implications and detection limitations.

---

---

## Phase 8 — Automated Threat Detection and Active Response

### Objective

Develop and validate automated threat detection and
incident response capabilities using Wazuh to identify
repeated SSH authentication failures and automatically
block suspicious source IP addresses.

### 8.1 — Custom SSH Brute-Force Detection Rule

I developed a custom Wazuh detection rule to identify
multiple SSH authentication failures originating from
the same source IP address.

The rule was added to the Wazuh manager's custom
rules configuration file:

`/var/ossec/etc/rules/local_rules.xml`

**Custom rule configuration:**

```xml
<group name="local,syslog,sshd,authentication_failed,">

  <rule id="100101" level="10" frequency="3" timeframe="120">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>Multiple SSH login failures observed from the same source IP</description>
    <mitre>
      <id>T1110</id>
    </mitre>
    <group>authentication_failed,ssh_bruteforce,credential_access,</group>
  </rule>

</group>
```

**Detection configuration:**

| Field | Value |
|---|---|
| Custom rule ID | 100101 |
| Correlation rule ID | 5760 |
| Rule level | 10 |
| Configured frequency | 3 |
| Timeframe | 120 seconds |
| Correlation condition | Same source IP address |
| MITRE ATT&CK | T1110 — Brute Force |
| Tactic | Credential Access |

The rule correlates repeated authentication failures
to identify potentially suspicious SSH activity.

### 8.2 — Wazuh Active Response Configuration

To extend the detection capability beyond alert
generation, I configured Wazuh Active Response
to automatically block the source IP address
associated with custom rule 100101.

I modified the Wazuh manager configuration file:

`/var/ossec/etc/ossec.conf`

**Firewall command definition:**

```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>
```

**Active Response configuration:**

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100101</rules_id>
</active-response>
```

The `local` execution location allows the response
to run on the monitored endpoint that generated
the security alert.

### 8.3 — Configuration Troubleshooting

During configuration, the Wazuh manager failed
to restart, resulting in the Wazuh API becoming
unavailable.

The dashboard displayed an internal server error
and reported that the API connection was offline.

To identify the root cause, I validated the Wazuh
configuration using the following command:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

The validation identified an invalid Active Response
command within the `ossec.conf` configuration file.

The issue was caused by an extra character preceding
the `firewall-drop` command.

**Incorrect configuration:**

```xml
<command>>firewall-drop</command>
```

**Corrected configuration:**

```xml
<command>firewall-drop</command>
```

After correcting the configuration, I was able
to proceed with Active Response testing.

This troubleshooting process demonstrated the
importance of validating configuration changes
before restarting critical security services.

### 8.4 — Active Response Verification

To verify that the firewall response was registered
with the Wazuh manager, I executed the following command:

```bash
sudo /var/ossec/bin/agent_control -L
```

The output confirmed that the `firewall-drop`
Active Response command was available.

![Active Response Verification](screenshots/linux-active-response-check.png)

*Figure 1 — Verification of the registered firewall-drop
Active Response command on the Wazuh manager.*

### 8.5 — SSH Brute-Force Attack Simulation

To validate the detection and automated response,
I initiated an SSH connection from the Windows
endpoint to the monitored Ubuntu endpoint.

```powershell
ssh jrosa@192.168.62.129
```

I intentionally entered incorrect passwords to
generate repeated SSH authentication failures.

Simultaneously, I monitored network connectivity
to the Ubuntu endpoint using a continuous ping.

```powershell
ping 192.168.62.129 -t
```

Before triggering the detection, the Ubuntu
endpoint successfully responded to ICMP requests.

Following the failed authentication attempts,
the ping requests began timing out.

![SSH Authentication Failure and Connectivity Test](screenshots/linux-ping-test-failed-authentication-timed-out.png)

*Figure 2 — Failed SSH authentication attempts followed
by loss of network connectivity to the Ubuntu endpoint.*

**Simulation details:**

| Field | Value |
|---|---|
| Source endpoint | Windows |
| Source IP | 192.168.62.130 |
| Destination endpoint | Ubuntu |
| Destination IP | 192.168.62.129 |
| Target account | jrosa |
| Authentication method | Password |
| Authentication result | Failed |
| Connectivity before response | Successful |
| Connectivity after response | Timed out |

### 8.6 — Detection and Active Response Alert Investigation

I investigated the resulting security alerts within
the Wazuh dashboard.

The custom detection rule successfully identified
multiple SSH authentication failures originating
from the same source IP address.

Wazuh subsequently executed the `firewall-drop`
Active Response command.

![Wazuh Active Response Alerts](screenshots/linux-active-response-wazuh.png)

*Figure 3 — Wazuh detecting repeated SSH authentication
failures and automatically blocking the source IP address.*

**Observed security alerts:**

| Timestamp | Description |
|---|---|
| 17:46:17.975 | Multiple SSH login failures observed from the same source IP |
| 17:46:17.977 | syslog: User missed the password more than one time |
| 17:46:19.801 | Host Blocked by firewall-drop Active Response |

**Investigation findings:**

| Field | Value |
|---|---|
| Event date | December 4, 2026 |
| Triggering custom rule ID | 100101 |
| Configured rule level | 10 |
| Response command | firewall-drop |
| Blocked source IP | 192.168.62.130 |
| Approximate response interval | 1.826 seconds |
| Detection result | Successful |
| Automated containment | Successful |

The recorded timestamps indicate that approximately
1.826 seconds elapsed between the custom detection
alert and the Active Response confirmation alert.

This demonstrated automated containment following
the detection of suspicious authentication activity.

### 8.7 — Firewall Rule Verification and Manual Recovery

To confirm that Wazuh successfully modified the
Ubuntu endpoint's firewall, I inspected the
iptables configuration.

```bash
sudo iptables -L -n --line-numbers
```

The firewall contained DROP rules targeting the
Windows endpoint's source IP address:

`192.168.62.130`

The blocking rules were present in both the
INPUT and FORWARD chains.

**Observed firewall configuration:**

| Chain | Action | Source IP |
|---|---|---|
| INPUT | DROP | 192.168.62.130 |
| FORWARD | DROP | 192.168.62.130 |

After validating the automated response, I manually
removed the blocking rules to allow communication
from the Windows endpoint again.

**Commands executed:**

```bash
sudo iptables -D INPUT 1
sudo iptables -D FORWARD 1
```

I then reviewed the firewall configuration again:

```bash
sudo iptables -L -n --line-numbers
```

The resulting output confirmed that both DROP
rules had been successfully removed.

![Firewall Verification and Recovery](screenshots/linux-restoring-connectivity-on-ubuntu.png)

*Figure 4 — Verification and manual removal of
firewall rules created by Wazuh Active Response.*

The rule numbers were verified before deletion
to avoid removing unrelated firewall rules.

### 8.8 — Incident Response Analysis

This simulation demonstrated multiple stages
of the incident response process.

| Stage | Implementation | Result |
|---|---|---|
| Detection | Custom Wazuh rule 100101 | Successful |
| Analysis | SSH authentication alert investigation | Successful |
| Containment | Automated source IP blocking | Successful |
| Verification | ICMP testing and iptables inspection | Successful |
| Recovery | Manual firewall rule removal | Successful |
| Documentation | Evidence and investigation findings | Completed |

The integration of custom detection rules and
Active Response demonstrated how a SIEM platform
can automatically initiate defensive actions
following the identification of suspicious activity.

### 8.9 — Security Implications and Limitations

Automated IP blocking can help mitigate:

- SSH brute-force attempts.
- Repeated unauthorized authentication attempts.
- Credential guessing activity.
- Suspicious remote access attempts.

This detection is associated with MITRE ATT&CK
T1110 — Brute Force.

However, automated blocking must be implemented
carefully to avoid disrupting legitimate users
and business operations.

Repeated authentication failures do not necessarily
indicate malicious activity. Legitimate users may
also enter incorrect credentials multiple times.

In a production SOC environment, I would consider:

- Trusted IP address allowlisting.
- Temporary blocking periods.
- False-positive analysis.
- Authentication failure thresholds.
- Business impact assessment.
- Firewall rule rollback procedures.
- Monitoring and investigating subsequent activity.

### 8.10 — Automatic Active Response Recovery

Following the initial Active Response validation, I enhanced
the configuration to support automatic firewall rule removal
after a specified timeout.

The Active Response configuration was updated to include
a 60-second timeout:

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100101</rules_id>
  <timeout>60</timeout>
</active-response>
```

This configuration allows Wazuh to automatically reverse
the firewall blocking action after the configured timeout.

The enhanced configuration was subsequently tested and
validated during the Phase 9 incident investigation.

**Validation results:**

| Verification | Result |
|---|---|
| Configured timeout | 60 seconds |
| Observed containment duration | Approximately 61 seconds |
| Automated IP blocking | Successful |
| Firewall rule verification | Successful |
| Automatic response reversal | Successful |
| Network connectivity restoration | Successful |
| Manual intervention required | No |

The investigation verified automated containment and
recovery using:

- Wazuh Active Response logs (active-responses.log).
- Linux firewall inspection using iptables.
- Windows PowerShell Test-NetConnection.
- Correlation of response execution and reversal timestamps.

This improvement demonstrated that Wazuh could automatically
detect suspicious authentication activity, contain the source
IP address, and restore network connectivity without requiring
manual firewall rule removal.

### Completed Objectives

- Developed a custom SSH brute-force detection rule.
- Implemented frequency-based event correlation.
- Correlated authentication failures by source IP.
- Configured Wazuh Active Response.
- Troubleshot Wazuh manager configuration errors.
- Verified registered Active Response commands.
- Simulated repeated SSH authentication failures.
- Successfully triggered automated IP blocking.
- Investigated detection and response alerts.
- Verified firewall modifications using iptables.
- Validated network connectivity disruption.
- Manually removed automated firewall rules.
- Evaluated incident response effectiveness.
- Mapped suspicious activity to MITRE ATT&CK T1110.
- Documented automated containment and recovery procedures.
- Configured timed Active Response containment.
- Validated automatic firewall rule removal.
- Investigated Active Response execution and reversal logs.
- Verified network recovery using PowerShell connectivity testing.
- Demonstrated automated containment and recovery without manual intervention.

---

---

## Phase 9 — Incident Investigation and Response

### Objective

Conduct an end-to-end security incident investigation across
Windows and Linux endpoints using Wazuh SIEM, applying security
event analysis, detection engineering, event correlation,
containment, remediation, and recovery verification.

### 9.1 — Investigation Overview

On December 7, 2026, I conducted a comprehensive security
incident investigation within the controlled SOC home lab
environment.

The investigation combined the security monitoring and
response capabilities implemented throughout the previous
phases of the project.

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Investigation Date | December 7, 2026 |
| Detection Platform | Wazuh SIEM |
| Monitored Endpoints | Windows and Linux |
| Maximum Recorded Alert Level | 12 |
| Simulated Threat Severity | High |
| Actual Incident Impact | Low |
| Classification | Authorized Security Simulation |
| Final Status | Closed — True Positive (Simulation) |

### 9.2 — Investigation Scope

The investigation focused on five primary security activities:

| Investigation | Focus |
|---|---|
| Windows Guest Account | Account modification and remediation |
| Windows Account Lifecycle | Account creation, modification, and deletion |
| Linux SSH Authentication | Failed and successful authentication activity |
| Automated Active Response | Source IP blocking and automatic recovery |
| File Integrity Monitoring | File creation, modification, deletion, and hash verification |

### 9.3 — Investigation Methodology

Throughout the investigation, I performed the following:

- Reviewed Wazuh security alerts and raw archived events.
- Filtered security telemetry using event IDs, rule IDs,
  usernames, timestamps, and endpoint identifiers.
- Correlated Windows account activity using Security
  Identifiers (SIDs) and Logon IDs.
- Investigated Linux SSH authentication and PAM session events.
- Analyzed custom detection rules and alert severity levels.
- Reconstructed a consolidated chronological incident timeline.
- Verified automated containment through firewall inspection.
- Confirmed automatic response reversal and network recovery.
- Independently verified file integrity changes using SHA-256 hashes.
- Mapped applicable security activity to MITRE ATT&CK techniques.
- Evaluated investigation findings and evidence limitations.

### 9.4 — Investigation Results

| Investigation Metric | Result |
|---|---|
| Monitored Endpoints | 2 |
| Maximum Recorded Alert Level | 12 |
| Initial Failed SSH Authentication Attempts | 6 |
| Configured Active Response Timeout | 60 seconds |
| Observed Containment Duration | Approximately 61 seconds |
| Automated Threat Containment | Successful |
| Automatic Response Reversal | Successful |
| Network Recovery Verification | Successful |
| File Integrity Verification | Successful |
| Actual System Compromise | None identified |
| Investigation Status | Completed |

### 9.5 — MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1098 | Account Manipulation |
| T1136.001 | Create Account: Local Account |
| T1110.001 | Brute Force: Password Guessing |
| T1078 | Valid Accounts |
| T1021.004 | Remote Services: SSH |
| T1565.001 | Stored Data Manipulation |
| T1070.004 | File Deletion |
| T1485 | Data Destruction |

These mappings describe potential adversarial behaviors
represented by the simulated activities. They do not establish
that an actual malicious attack or system compromise occurred.

### 9.6 — Containment, Remediation, and Recovery

The investigation demonstrated both manual and automated
incident response capabilities.

Response and recovery activities included:

- Disabling the Windows Guest account.
- Removing the temporary SOC-Test local user account.
- Automatically blocking the source IP address associated
  with repeated SSH authentication failures.
- Verifying firewall rule implementation using iptables.
- Confirming automatic firewall rule removal after the
  configured timeout.
- Verifying restored SSH connectivity using PowerShell.
- Removing temporary files used during FIM testing.

No additional emergency containment was required within
the scope of the authorized security simulation.

### 9.7 — Incident Investigation Report

A formal incident investigation and response report was
developed to document the complete investigation.

The report includes:

- Executive summary
- Incident information and investigation scope
- Endpoint information and lab architecture
- Windows security event investigation
- Linux SSH authentication investigation
- Automated Active Response investigation
- File Integrity Monitoring investigation
- Consolidated incident timeline
- Incident assessment
- Containment, remediation, and recovery
- Security recommendations
- Lessons learned
- Final incident disposition

**[View Full INC-001 Incident Investigation and Response Report (PDF)](reports/INC-001-Incident-Investigation-and-Response-Report.pdf)**

### 9.8 — Investigation Limitations

The investigation distinguished verified security events
from findings that could not be independently confirmed.

Although Guest account modification and disablement were
documented, a specific Guest account enablement event
could not be independently verified during INC-001.

The successful Guest account enablement detection documented
in Phase 7 represents a separate validation exercise.

These limitations were documented to maintain the accuracy
and integrity of the investigation findings.

### Completed Objectives

- Conducted an end-to-end security incident investigation.
- Investigated Windows and Linux security telemetry.
- Correlated security events using multiple event attributes.
- Investigated Windows account lifecycle activity.
- Analyzed failed and successful SSH authentication.
- Investigated custom detection rules and security alerts.
- Verified automated threat containment.
- Validated automatic Active Response reversal.
- Confirmed network connectivity recovery.
- Investigated file creation, modification, and deletion.
- Verified file integrity changes using SHA-256 hashes.
- Reconstructed a consolidated incident timeline.
- Mapped simulated activity to MITRE ATT&CK techniques.
- Evaluated incident severity and potential security impact.
- Documented investigation findings and evidence limitations.
- Developed security recommendations.
- Produced a formal incident investigation and response report.
- Completed and closed incident INC-001.

---

## Project Progress

### Phase 1 — Wazuh Infrastructure Deployment
- [x] Configure virtual machine resources
- [x] Install and configure Ubuntu Server
- [x] Install and configure Wazuh Manager
- [x] Install and configure Wazuh Indexer
- [x] Install and configure Wazuh Dashboard
- [x] Verify Wazuh services
- [x] Investigate listening network ports
- [x] Verify Wazuh dashboard accessibility

### Phase 2 — Endpoint Deployment and Telemetry Collection
- [x] Deploy Windows Wazuh agent
- [x] Deploy Linux Wazuh agent
- [x] Verify endpoint connectivity
- [x] Install Sysmon on Windows
- [x] Install Sysmon on Linux
- [x] Configure security log collection
- [x] Verify centralized telemetry ingestion
- [x] Investigate raw endpoint security events

### Phase 3 — User Account Monitoring and Privilege Escalation
- [x] Simulate Windows user account activity
- [x] Investigate user account creation (Event ID 4720)
- [x] Investigate user account deletion (Event ID 4726)
- [x] Investigate administrative group modifications (Event ID 4732)
- [x] Identify initiating and target accounts
- [x] Correlate security events using SIDs and Logon IDs
- [x] Investigate administrative privilege assignment
- [x] Evaluate unauthorized account activity

### Phase 4 — Linux SSH Authentication and Session Monitoring
- [x] Simulate successful SSH authentication
- [x] Simulate failed SSH authentication
- [x] Investigate Linux authentication logs
- [x] Analyze SSH and PAM security events
- [x] Identify source and destination IP addresses
- [x] Investigate invalid user authentication attempts
- [x] Correlate SSH session opening and closing events
- [x] Calculate SSH session duration

### Phase 5 — Custom SOC Dashboard and Security Monitoring
- [x] Create a centralized SOC monitoring dashboard
- [x] Configure security metric visualizations
- [x] Configure time-series visualizations
- [x] Configure security event data tables
- [x] Visualize failed Windows logon activity
- [x] Monitor Windows account and group modifications
- [x] Visualize failed Linux SSH authentication
- [x] Consolidate cross-platform security telemetry

### Phase 6 — Cross-Platform File Integrity Monitoring
- [x] Configure real-time Windows File Integrity Monitoring
- [x] Configure real-time Linux File Integrity Monitoring
- [x] Simulate sensitive file modifications
- [x] Simulate sensitive file deletions
- [x] Validate Windows file integrity alerts
- [x] Validate Linux file integrity alerts
- [x] Investigate integrity checksum changes
- [x] Analyze Wazuh rule IDs and severity levels
- [x] Compare cross-platform detection capabilities

### Phase 7 — Custom Detection Rule Development
- [x] Develop custom Wazuh XML detection rules
- [x] Implement parent-child rule matching
- [x] Detect Windows Guest account enablement
- [x] Implement SID-based account detection
- [x] Implement PCRE2 regular expression matching
- [x] Configure custom alert severity levels
- [x] Configure dynamic alert descriptions
- [x] Troubleshoot custom detection rules
- [x] Validate custom rule 100002
- [x] Map detections to MITRE ATT&CK techniques

### Phase 8 — Automated Threat Detection and Active Response
- [x] Develop a custom SSH brute-force detection rule
- [x] Implement frequency-based event correlation
- [x] Implement source IP-based event correlation
- [x] Validate custom rule 100101
- [x] Configure Wazuh Active Response
- [x] Configure the firewall-drop response command
- [x] Verify registered Active Response commands
- [x] Simulate repeated SSH authentication failures
- [x] Validate automated source IP blocking
- [x] Investigate Active Response security alerts
- [x] Verify Linux firewall modifications using iptables
- [x] Validate automated threat containment
- [x] Verify network connectivity disruption
- [x] Perform manual firewall rule rollback
- [x] Troubleshoot Wazuh configuration errors
- [x] Troubleshoot Wazuh Manager service failures
- [x] Investigate Wazuh API connectivity failures
- [x] Document incident containment and recovery procedures
- [x] Configure timed Active Response containment
- [x] Validate automatic IP unblocking
- [x] Investigate Active Response execution and reversal logs
- [x] Verify network connectivity following automatic recovery
- [x] Validate automated containment and recovery without manual intervention

### Phase 9 — Incident Investigation and Response
- [x] Conduct an end-to-end security incident investigation
- [x] Investigate Windows Guest account activity
- [x] Investigate Windows account creation and deletion
- [x] Correlate account activity using SIDs and timestamps
- [x] Investigate failed and successful SSH authentication
- [x] Analyze Wazuh detection rules and alert severity levels
- [x] Investigate automated threat containment
- [x] Verify automatic Active Response reversal
- [x] Confirm network connectivity restoration
- [x] Investigate file creation, modification, and deletion
- [x] Independently verify SHA-256 file integrity hashes
- [x] Reconstruct a consolidated incident timeline
- [x] Map simulated activities to MITRE ATT&CK techniques
- [x] Assess incident severity and potential security impact
- [x] Document investigation findings and evidence limitations
- [x] Document containment, remediation, and recovery
- [x] Develop security recommendations
- [x] Write a formal incident investigation and response report
- [x] Complete and close incident INC-001
- [x] Publish incident investigation report on GitHub

**Project Status:** Completed

**Completed Phases:** 9 of 9

All planned core infrastructure, monitoring, detection,
investigation, and incident response objectives have been
completed within the controlled SOC lab environment.

### Potential Future Enhancements

All nine core project phases have been completed.
The following enhancements represent opportunities
for continued learning and expansion of the SOC lab:

- Implement trusted IP address allowlisting.
- Perform additional false-positive detection testing.
- Investigate Linux account discovery and data staging.
- Develop detections for suspicious PowerShell execution.
- Expand custom detection rules and MITRE ATT&CK coverage.
- Develop additional incident investigation scenarios.
- Explore threat intelligence integration.
- Expand automated incident response capabilities.
- Improve evidence collection and investigation workflows.

## Documentation

- Lab Setup
- Agent Deployment
- Threat Detection
- Incident Investigation
- Detection Rules

## Skills Demonstrated

### Security Operations
- SIEM deployment and configuration
- Endpoint security monitoring
- Security telemetry analysis
- Centralized log collection and ingestion
- Windows Security Event Log analysis
- Linux authentication log analysis
- Security event filtering and investigation
- Security event correlation
- Failed authentication investigation
- SSH session lifecycle analysis
- MITRE ATT&CK technique mapping
- Security event analysis and interpretation
- File Integrity Monitoring (FIM)
- Cross-Platform file modification and deletion detection
- SOC dashboard creation and visualization
- Security alert severity analysis

### Detection Engineering
- Custom SIEM detection rule development
- Wazuh XML ruleset configuration
- Parent-child rule matching
- PCRE2 regular expression matching
- SID-based account detection
- Custom alert severity and dynamic description configuration
- Detection rule troubleshooting and validation

### Identity and Access Security
- User account activity monitoring
- Account creation and deletion investigation
- Administrative group membership analysis
- Administrative privilege assignment investigation
- Security Identifier (SID) correlation
- Successful and failed authentication monitoring
- PAM (Pluggable Authentication Modules) event analysis

### System Administration
- Windows and Linux administration
- VMware virtualization
- Linux service and package management
- Remote administration using SSH
- Endpoint agent deployment
- Windows command-line administration
- Linux journald log analysis

### Networking
- Network configuration analysis
- TCP and UDP port enumeration
- Service identification
- Endpoint connectivity verification
- Source and destination IP address analysis
- Source port identification
- Remote connection monitoring

### Tools and Technologies
- Wazuh SIEM
- Wazuh Dashboard Query Language (DQL)
- Microsoft Sysinternals Sysmon
- Sysmon for Linux
- PowerShell
- Windows Command Prompt (CMD)
- Bash
- XML configuration management
- OpenSSH
- systemd-journald

### Documentation
- Technical documentation
- GitHub version control
- Infrastructure architecture documentation
- Security event documentation
- Security investigation findings
- Evidence-based event correlation
- Security risk and impact analysis

## Project Conclusion

This project successfully demonstrated the deployment,
configuration, and operation of a cross-platform Security
Operations Center (SOC) home lab using Wazuh SIEM.

Throughout all nine phases, I gained hands-on experience
in endpoint security monitoring, centralized log collection,
security event analysis, detection engineering, incident
investigation, and automated incident response.

The project demonstrated the ability to:

- Deploy and maintain centralized SIEM infrastructure.
- Monitor Windows and Linux endpoints.
- Investigate and correlate security events.
- Develop, troubleshoot, and validate custom detection rules.
- Configure cross-platform File Integrity Monitoring.
- Implement automated threat containment and recovery.
- Conduct and document an end-to-end security incident investigation.

The project concluded with INC-001, a comprehensive incident
investigation involving Windows account activity, Linux SSH
authentication, automated Active Response, and file integrity
verification.

This investigation reinforced the importance of validating
security alerts, correlating supporting evidence, assessing
potential security impact, and verifying the effectiveness
of response actions.

Completing this project strengthened my technical,
analytical, troubleshooting, and documentation skills
while providing practical experience relevant to the
responsibilities of a SOC analyst.

**Final Project Status:** Completed

**Completed Phases:** 9 of 9

## Disclaimer

All security simulations are conducted on authorized virtual machines within a controlled lab environment for educational purposes.

## Project References

This home lab is based on the MyDFIR Wazuh SOC Lab series. I implemented the lab in my own virtual environment and documented my configuration, security testing, and investigation findings.

- [MyDFIR - Build a SOC Lab with Wazuh: Deploy the Server (Part 1)](https://www.youtube.com/watch?v=fKWrY-Wbq2A)
- [MyDFIR - Build a SOC Lab with Wazuh: Connect Agents + Sysmon (Part 2)](https://www.youtube.com/watch?v=QXzg8UU-4l0)
- [MyDFIR - Build a SOC Lab with Wazuh: Generate + Read Telemetry (Part 3)](https://www.youtube.com/watch?v=e7453Rhj1_o)
- [MyDFIR - Build a SOC Lab with Wazuh: Build Your SOC Dashboard (Part 4)](https://www.youtube.com/watch?v=wkfW_qu6kDw)
- [MyDFIR - Build a SOC Lab with Wazuh: File Integrity Monitor + Rules (Part 5)](https://www.youtube.com/watch?v=jLJHIEmvXVY)
- [MyDFIR - Build a SOC Lab with Wazuh: Active Response (Part 6)](https://www.youtube.com/watch?v=jspmnZVVKO4)
- [MyDFIR - Build a SOC Lab with Wazuh: The Investigation (Part 7)](https://www.youtube.com/watch?v=EyYd1JIjTqs)

- [Wazuh Official Documentation](https://documentation.wazuh.com/)
