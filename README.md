# wazuh-siem-home-lab.
Building and troubleshooting a Wazuh SIEM environment using Ubuntu Server

# Wazuh SIEM Home Lab

## Project Overview

This project documents the deployment and configuration of a Wazuh Security Information and Event Management (SIEM) home lab using Ubuntu Server.

The objective is to build a working security monitoring environment, understand SIEM architecture, troubleshoot installation issues, and gain hands-on experience with Linux administration and cybersecurity tools.

## Project Objectives

- Deploy an Ubuntu Server virtual machine.
- Configure remote SSH access through Windows PowerShell.
- Install and configure Wazuh.
- Deploy the Wazuh Manager, Indexer, and Dashboard.
- Troubleshoot Linux services and installation errors.
- Access and explore the Wazuh web dashboard.
- Document the installation process and lessons learned.

## Environment

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Virtual Machine OS | Ubuntu Server |
| Remote Access | OpenSSH |
| Administration | Windows PowerShell |
| SIEM Platform | Wazuh |
| Wazuh Version | 4.14.11 (Manager package) |

## Phase 1: Ubuntu VM Setup

Created an Ubuntu Server virtual machine to host the Wazuh SIEM environment.

During initial configuration, insufficient virtual disk space was allocated.

Initial resource observations:

- RAM: 3.8 GiB
- Virtual Disk: 9.8 GB
- Available Disk Space: 4.3 GB
- Swap: 0 GB

The original storage allocation was insufficient for the intended all-in-one Wazuh deployment.

**Lesson Learned:** Plan virtual machine resources before installing security monitoring platforms. Storage requirements should account for the operating system, Wazuh components, indexed security events, and future log growth.

## Phase 2: SSH Configuration

Established a remote SSH connection from Windows PowerShell to the Ubuntu virtual machine.

SSH was used to administer Ubuntu remotely instead of interacting directly with the VM console.

Connection format:

```bash
ssh username@VM-IP-ADDRESS
```

Successfully accessed the Ubuntu terminal and began configuring the Wazuh environment.

## Phase 3: Storage Expansion

Identified insufficient storage as a limitation during the initial Wazuh setup.

Expanded the virtual machine's storage allocation.

The exact hypervisor settings and Ubuntu partition/filesystem expansion commands will be documented separately once verified.

**Lesson Learned:** Expanding a virtual disk in virtualization software and expanding the partition/filesystem inside Ubuntu are separate operations. Both must be verified.

## Phase 4: Initial Wazuh Installation

Downloaded and executed the Wazuh installation script.

Initial installation resulted in the Wazuh Manager being installed and running.

Package verification:

```bash
dpkg -l | grep wazuh
```

Installed package observed:

```text
wazuh-manager 4.14.11-1
```

## Phase 5: Troubleshooting

Investigated missing Wazuh dashboard login credentials.

Searched the Ubuntu filesystem for the installation credentials archive:

```bash
sudo find / -name "wazuh-install-files.tar" 2>/dev/null
```

The archive was not found.

Checked Wazuh services:

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager
```

Observed results:

- Wazuh Manager: Running
- Wazuh Indexer: Not installed
- Wazuh Dashboard: Not installed

This identified an incomplete all-in-one deployment.

## Current Project Status

The Wazuh Manager is installed and running. The Indexer and Dashboard still need to be deployed.

Next objectives:

1. Verify expanded disk capacity and available RAM.
2. Verify the Ubuntu partition and filesystem recognize the expanded storage.
3. Determine the appropriate installation path for the existing Manager installation.
4. Deploy the remaining Wazuh components.
5. Retrieve the generated administrator credentials.
6. Access the Wazuh Dashboard.
7. Begin monitoring security events.

## Skills Demonstrated

- Linux administration
- Ubuntu Server
- SSH configuration
- Windows PowerShell
- Virtual machine administration
- Disk space troubleshooting
- Linux service management
- SIEM deployment
- Wazuh security monitoring
- Technical documentation

## Project Status

**In Progress**

This repository documents the deployment process, troubleshooting steps, configuration changes, and lessons learned while building a Wazuh SIEM home lab.
