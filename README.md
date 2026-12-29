Wazuh SIEM Home Lab
Building and documenting a Wazuh SIEM home lab on Ubuntu Server, from initial virtual machine setup through a completed installation.

Project Overview
This project documents the deployment of a Wazuh Security Information and Event Management (SIEM) home lab using Ubuntu Server. It focuses on virtual machine resource allocation, Linux administration, installation troubleshooting, and documenting the lessons learned throughout the deployment.

Project Objectives
Deploy an Ubuntu Server virtual machine.
Establish remote SSH access from Windows PowerShell.
Deploy the Wazuh Manager, Indexer, and Dashboard.
Document resource limitations and installation errors.
Access and explore the Wazuh web dashboard.
Configure and verify raw event indexing.
Begin monitoring security events.
Environment
Component	Configuration
Host OS	Windows
Virtual Machine OS	Ubuntu Server
Remote Access	OpenSSH
Administration	Windows PowerShell
SIEM Platform	Wazuh
Latest installer version	5.0.0
VM RAM shown during troubleshooting	6.5 GB
VM processors shown	8
Virtual disk shown	50 GB
Network mode shown	NAT
Phase 1: Ubuntu VM Setup
Created an Ubuntu Server virtual machine to host the Wazuh SIEM environment.

The initial configuration had limited resources, particularly storage capacity.

Initial resource observations
RAM: 3.8 GiB
Virtual disk: 9.8 GB
Available disk space: 4.3 GB
Swap: 0 GB
The original storage allocation was insufficient for the intended all-in-one Wazuh deployment.

Lesson learned: Plan for the operating system, SIEM components, indexed security events, and future log growth before allocating VM resources.

Phase 2: SSH Configuration
Established a remote SSH connection from Windows PowerShell to the Ubuntu virtual machine.

SSH allowed me to administer the Ubuntu server remotely instead of working directly from the VM console.

Phase 3: Storage Expansion
Identified insufficient storage as a limitation during the initial Wazuh setup and expanded the virtual machine's storage allocation.

The later VM settings showed a 50 GB virtual disk. The exact usable filesystem capacity inside Ubuntu has not yet been documented.

Lesson learned: Virtual disk capacity and usable filesystem capacity are separate measurements. Increasing the virtual disk size does not necessarily mean the operating system can use all the additional space.

Phase 4: Initial Wazuh Installation
The initial installation resulted in an incomplete deployment.

Component	Initial observation
Wazuh Manager	Running
Wazuh Indexer	Not installed
Wazuh Dashboard	Not installed
The initial Manager package version was 4.14.11-1.

I also investigated missing dashboard credentials. At that point, the installation was incomplete and the expected credentials archive was not found.

Phase 5: Resource Allocation Troubleshooting
Revisited the VM configuration after encountering installation problems.

The VMware virtual machine settings shown below document the later configuration used during troubleshooting.



Figure 1: Wazuh-Server virtual machine hardware configuration in VMware.

The VM settings showed:

RAM: 6.5 GB
Processors: 8
Virtual disk: 50 GB
Network adapter: NAT
During the Wazuh 5.0.0 installation, the installer reported that the host did not meet its recommended minimum of 8 GB of RAM and 4 CPU cores for the components on the host.

The installer continued despite the warning.

The final RAM allocation and the memory recognized by Ubuntu still need to be documented.

Lesson learned: Allocating more storage alone does not resolve a RAM warning. CPU, memory, and storage requirements must be considered independently. The VM settings screenshot records the hypervisor configuration; the memory recognized by Ubuntu should be verified separately from inside the guest operating system.

Phase 6: Completed Installation
The subsequent Wazuh 5.0.0 installation reached the installer's completion summary.

The summary reported:

Installation finished.
A web interface address was provided.
An administrator account was generated.
Credential storage locations were reported.
The installer provided a dashboard endpoint on HTTPS port 443. Administrator credentials and private connection details are intentionally excluded from this repository.

Verification status
Milestone	Status
Ubuntu VM deployed	Completed
Remote SSH access	Completed
Virtual disk expanded	Completed
Initial installation troubleshooting	Completed
Wazuh 5.0.0 installer completion	Reported successful
Final RAM allocation documented	Pending
Dashboard login confirmed	Pending documentation
Raw event indexing setting located	Completed
Raw event indexing successfully saved	Pending troubleshooting
wazuh-events-raw-v5 ingestion verified	Pending
Security event monitoring demonstrated	Pending
Phase 7: Raw Event Indexing (Wazuh 5.0.0)
After confirming that the Wazuh Manager service was running, I began configuring raw event indexing. This is the Wazuh 5.0 approach to retaining incoming events before processing and normalization. It replaces the older Wazuh 4.x archive workflow commonly configured with logall and logall_json in ossec.conf.

Confirming the Wazuh 5.0 directory layout
During troubleshooting, I attempted to access the legacy directory:

ls -la /var/ossec
The system returned No such file or directory. The Wazuh 5.0 Manager installation directory was present instead:

/var/wazuh-manager
The Manager service was confirmed as running with:

sudo systemctl status wazuh-manager
The service output showed Active: active (running) and identified the Wazuh Manager 5.0.0 processes.

Lesson learned: Do not assume that Wazuh 4.x paths and configuration instructions apply to Wazuh 5.0. Confirm the installed version and actual directory layout before editing configuration files. The legacy /var/ossec/etc/ossec.conf instructions from older tutorials should not be copied directly into this Wazuh 5.0 deployment.

Locating the raw event setting in the Dashboard
I navigated to the Wazuh Dashboard's Indexer settings and located Enable raw events. The setting description states that it enables indexing of raw events into the wazuh-events-raw-v5 data stream.

The toggle appeared as On, but the Dashboard displayed an Internal Server Error notification after the attempted change.



Figure 2: Raw event indexing setting in the Wazuh Dashboard. The toggle appeared On, but the Internal Server Error means successful persistence has not yet been confirmed.

What raw event indexing does
Wazuh 5.0 stores this setting through the Indexer Setup API in the .wazuh-settings index. The setting is:

{
  "engine": {
    "index_raw_events": true
  }
}
When enabled and applied by the Manager, raw events are indexed into:

wazuh-events-raw-v5
The Manager applies updated remote settings at its next synchronization cycle (up to approximately two minutes by default). Raw event indexing is disabled by default. Retention is limited, and indexing all incoming events can increase storage consumption.

Troubleshooting in progress
The Dashboard's Internal Server Error has not yet been diagnosed. The following checks are planned; they have not yet been confirmed as successful:

Check whether the Wazuh Indexer service is running:

sudo systemctl status wazuh-indexer --no-pager
Review recent Indexer service logs:

sudo journalctl -u wazuh-indexer -n 60 --no-pager
Check Indexer cluster health (the command prompts for the Indexer administrator password):

curl -k -u admin https://127.0.0.1:9200/_cluster/health?pretty
Check filesystem capacity:

df -h
After resolving the API error, read the .wazuh-settings index to confirm that engine.index_raw_events is actually true, then verify that the wazuh-events-raw-v5 data stream is receiving events.

Current result: Raw event indexing has been located in the Dashboard and the toggle appeared On, but the server returned an error. Successful saving and actual raw-event ingestion remain unverified. No claim is being made that archives are enabled yet.

Wazuh 5.0 documentation
Wazuh Indexer Setup module — updating settings
Wazuh Indexer API reference
Wazuh 5.0 migration guide
Wazuh Dashboard navigation — Indexer Settings
Skills Demonstrated
Linux administration
Ubuntu Server
SSH configuration
Windows PowerShell
Virtual machine administration
Resource allocation
Disk space troubleshooting
SIEM deployment
Wazuh 5.0 raw event indexing troubleshooting
Indexer API and service diagnostics
Technical documentation
Project Status
Wazuh 5.0.0 installation completed according to the installer. Post-installation verification and raw event indexing troubleshooting remain in progress.

This repository documents the deployment process, resource limitations, installation history, and lessons learned throughout the Wazuh SIEM home lab.
