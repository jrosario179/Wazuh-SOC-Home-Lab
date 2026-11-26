# Wazuh-SOC-Home-Lab
Hands-on SOC lab demonstrating SIEM monitoring, threat detection, log analysis and incident response using Wazuh.

## Project Overview

The objective of this project is to build a Security 
Operations Center (SOC) home lab using Wazuh to gain 
hands-on experience in security monitoring, threat 
detection, log analysis, and incident response.

## Project Objectives

- Deploy and configure a Wazuh SIEM environment.
- Monitor Windows and Linux endpoints.
- Collect and analyze security logs.
- Simulate suspicious activity in a controlled environment.
- Investigate security alerts.
- Document incident response procedures.
- Map applicable detections to MITRE ATT&CK.

## Technologies Used

- Ubuntu Server
- VMWare Workstation
- Windows 10
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Filebeat
- SSH
- Linux CLI
- Github


## Lab Architecture

This SOC home lab is based on the MyDFIR Wazuh SOC Lab series and is hosted locally using VMware Workstation.

Ubuntu Server hosts the centralized Wazuh infrastructure. A Windows 10 virtual machine is planned as a monitored endpoint using the Wazuh Agent and Sysmon.

```mermaid
flowchart TD
    subgraph Host["Windows Host PC"]
        P[PowerShell - SSH]
        B[Web Browser]

        subgraph VMware["VMware Workstation"]
            subgraph Windows["Windows 10 VM - Planned"]
                S[Sysmon]
                A[Wazuh Agent]
                S -->|Event Logs| A
            end

            subgraph Ubuntu["Ubuntu Server VM"]
                M[Wazuh Manager]
                F[Filebeat]
                I[Wazuh Indexer]
                D[Wazuh Dashboard]
                M --> F
                F --> I
                D <-->|Queries| I
                D <-->|API| M
            end
            A -->|Security Events| M
        end

        P -->|SSH| Ubuntu
        B -->|HTTPS| D
    end
```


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

## Project Progress

- [x] Configure virtual machines
- [x] Install Wazuh server
- [ ] Deploy Windows agent
- [ ] Deploy Linux agent
- [ ] Configure log collection
- [ ] Simulate failed login attempts
- [ ] Configure file integrity monitoring
- [ ] Investigate security alerts
- [ ] Write incident reports
- [ ] Create custom detection rules

## Documentation

- Lab Setup
- Agent Deployment
- Threat Detection
- Incident Investigation
- Detection Rules

## Skills Demonstrated

This section will be updated as each lab exercise
is successfully completed.

## Disclaimer


## Project References

This home lab is based on the MyDFIR Wazuh SOC Lab series. I implemented the lab in my own virtual environment and documented my configuration, security testing, and investigation findings.

- [MyDFIR - Build a SOC Lab with Wazuh: Deploy the Server (Part 1)](https://www.youtube.com/watch?v=fKWrY-Wbq2A)
- [MyDFIR - Build a SOC Lab with Wazuh: Connect Agents + Sysmon (Part 2)](https://www.youtube.com/watch?v=QXzg8UU-4l0)

- [Wazuh Official Documentation](https://documentation.wazuh.com/)



All security simulations are conducted on authorized
virtual machines within a controlled lab environment
for educational purposes.
