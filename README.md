# Wazuh SIEM Home Lab

Building and documenting a Wazuh SIEM home lab on Ubuntu Server, from initial virtual machine setup through a completed installation.

## Project Overview

This project documents the deployment of a Wazuh Security Information and Event Management (SIEM) home lab using Ubuntu Server. It focuses on virtual machine resource allocation, Linux administration, installation troubleshooting, and documenting the lessons learned throughout the deployment.

## Project Objectives

- Deploy an Ubuntu Server virtual machine.
- Establish remote SSH access from Windows PowerShell.
- Deploy the Wazuh Manager, Indexer, and Dashboard.
- Document resource limitations and installation errors.
- Access and explore the Wazuh web dashboard.
- Begin monitoring security events.

## Environment

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Virtual Machine OS | Ubuntu Server |
| Remote Access | OpenSSH |
| Administration | Windows PowerShell |
| SIEM Platform | Wazuh |
| Latest installer version | 5.0.0 |
| VM RAM shown during troubleshooting | 6.5 GB |
| VM processors shown | 8 |
| Virtual disk shown | 50 GB |
| Network mode shown | NAT |

## Phase 1: Ubuntu VM Setup

Created an Ubuntu Server virtual machine to host the Wazuh SIEM environment.

The initial configuration had limited resources, particularly storage capacity.

### Initial resource observations

- RAM: 3.8 GiB
- Virtual disk: 9.8 GB
- Available disk space: 4.3 GB
- Swap: 0 GB

The original storage allocation was insufficient for the intended all-in-one Wazuh deployment.

**Lesson learned:** Plan for the operating system, SIEM components, indexed security events, and future log growth before allocating VM resources.

## Phase 2: SSH Configuration

Established a remote SSH connection from Windows PowerShell to the Ubuntu virtual machine.

SSH allowed me to administer the Ubuntu server remotely instead of working directly from the VM console.

## Phase 3: Storage Expansion

Identified insufficient storage as a limitation during the initial Wazuh setup and expanded the virtual machine's storage allocation.

The later VM settings showed a 50 GB virtual disk. The exact usable filesystem capacity inside Ubuntu has not yet been documented.

**Lesson learned:** Virtual disk capacity and usable filesystem capacity are separate measurements. Increasing the virtual disk size does not necessarily mean the operating system can use all the additional space.

## Phase 4: Initial Wazuh Installation

The initial installation resulted in an incomplete deployment.

| Component | Initial observation |
|---|---|
| Wazuh Manager | Running |
| Wazuh Indexer | Not installed |
| Wazuh Dashboard | Not installed |

The initial Manager package version was 4.14.11-1.

I also investigated missing dashboard credentials. At that point, the installation was incomplete and the expected credentials archive was not found.

## Phase 5: Resource Allocation Troubleshooting

Revisited the VM configuration after encountering installation problems.

The VM settings later showed:

- RAM: 6.5 GB
- Processors: 8
- Virtual disk: 50 GB
- Network adapter: NAT
<img width="305" height="360" alt="image" src="https://github.com/user-attachments/assets/f139e81e-94c1-41d8-a1a3-da906482b29e" />

During the Wazuh 5.0.0 installation, the installer reported that the host did not meet its recommended minimum of 8 GB of RAM and 4 CPU cores for the components on the host.

The installer continued despite the warning.

The final RAM allocation and the memory recognized by Ubuntu still need to be documented.

**Lesson learned:** Allocating more storage alone does not resolve a RAM warning. CPU, memory, and storage requirements must be considered independently.

## Phase 6: Completed Installation

The subsequent Wazuh 5.0.0 installation reached the installer's completion summary.

The summary reported:

- Installation finished.
- A web interface address was provided.
- An administrator account was generated.
- Credential storage locations were reported.

The installer provided a dashboard endpoint on HTTPS port 443. Administrator credentials and private connection details are intentionally excluded from this repository.

### Verification status

| Milestone | Status |
|---|---|
| Ubuntu VM deployed | Completed |
| Remote SSH access | Completed |
| Virtual disk expanded | Completed |
| Initial installation troubleshooting | Completed |
| Wazuh 5.0.0 installer completion | Reported successful |
| Final RAM allocation documented | Pending |
| Dashboard login confirmed | Pending documentation |
| Security event monitoring demonstrated | Pending |

## Skills Demonstrated

- Linux administration
- Ubuntu Server
- SSH configuration
- Windows PowerShell
- Virtual machine administration
- Resource allocation
- Disk space troubleshooting
- SIEM deployment
- Technical documentation

## Project Status

**Installation completed according to the installer; post-installation verification remains in progress.**

This repository documents the deployment process, resource limitations, installation history, and lessons learned throughout the Wazuh SIEM home lab.
