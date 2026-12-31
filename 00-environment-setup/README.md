
# 00 - Lab Environment Setup

## Overview

This module covers the preparation and configuration
of a virtualized enterprise IT infrastructure
environment using Oracle VirtualBox and Windows Server.

## Objectives

- Configure a virtualized lab environment.
- Install Windows Server.
- Configure virtual network adapters.
- Establish network connectivity.
- Prepare the server for Active Directory deployment.

## Technologies Used

- Oracle VirtualBox
- Windows Server
- PowerShell
- MobaXterm
- Remote Desktop Protocol (RDP)

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server |
| Domain | bootcamp.local |
| Network Adapter 1 | To be documented |
| Network Adapter 2 | To be documented |

## Implementation

### Step 1 - VirtualBox Installation
#### Software	Download
- Oracle VirtualBox	Download
- Windows Server 2022	Microsoft Evaluation Center
- Windows 11	Microsoft ISO Download
- MobaXterm Download
  
### Step 2 - Virtual Machine Creation

A dedicated virtual machine named **DC01** was
created using Oracle VirtualBox to serve as the
intended domain controller for the enterprise
Active Directory lab.

#### 2.1 - Virtual Machine and ISO Configuration

Configured the virtual machine with the following
parameters:

- Virtual Machine Name: DC01
- Operating System: Microsoft Windows
- Version: Windows Server 2022 (64-bit)
- Installation Media: Windows Server 2022 Evaluation ISO
- Installation Method: Manual Installation

![DC01 Name and ISO Configuration](https://github.com/nemeaduh/Active-Directory/blob/main/00-environment-setup/screenshots/01-dc01-name-iso.png)

*Figure 1: DC01 virtual machine creation and ISO selection.*

#### 2.2 - Memory and Processor Allocation

Allocated 8000 MB of RAM and 2 virtual CPUs to
support Windows Server and the planned Active
Directory Domain Services deployment.

![Memory and CPU Configuration](https://github.com/nemeaduh/Active-Directory/blob/main/00-environment-setup/screenshots/02-dc-ram-cpu.png)

*Figure 2: Memory and processor allocation.*

#### 2.3 - Virtual Hard Disk Configuration

Created a dynamically allocated virtual hard disk
with a maximum capacity of 60 GB using the
VirtualBox Disk Image (VDI) format.

![Virtual Hard Disk Configuration](https://github.com/nemeaduh/Active-Directory/blob/main/00-environment-setup/screenshots/03-dc01-virtualHD.png)

*Figure 3: Virtual hard disk provisioning.*

#### 2.4 - Virtual Machine Configuration Validation

Reviewed the virtual machine configuration to
verify that the required compute, storage,
installation media and initial network settings
were correctly provisioned.

| Component | Configuration |
|---|---|
| Virtual Machine | DC01 |
| Operating System | Windows Server 2022 (64-bit) |
| Memory | 8000 MB |
| Processor | 2 vCPUs |
| Virtual Hard Disk | 60 GB |
| Disk Format | VDI |
| Initial Network Adapter | NAT |
| Hypervisor | Oracle VirtualBox |

![DC01 Configuration Summary](https://github.com/nemeaduh/Active-Directory/blob/main/00-environment-setup/screenshots/04-full-dc-detail.png)

*Figure 4: Final DC01 virtual machine configuration.*

#### Implementation Outcome

The DC01 virtual machine was successfully
provisioned with the required compute and storage
resources and prepared for Windows Server 2022
installation and subsequent Active Directory
Domain Services configuration.



### Step 3 - Windows Server Installation

### Step 4 - Network Adapter Configuration

### Step 5 - Network Connectivity Verification

### Step 6 - Remote Server Administration

## Troubleshooting

Document issues encountered during the environment
setup, their root causes and resolutions.

## Validation and Results

Document the successful configuration and
connectivity tests performed.

## Skills Demonstrated

- Virtualization
- Windows Server Administration
- Network Configuration
- Technical Troubleshooting
- Remote Administration

---

[Return to Main Project](../README.md)
