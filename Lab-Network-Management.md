This lab requires completion of [Lab00 Routing and Windows](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab00-Routing-and-Windows).
***

# SNMP Overview
What is SNMP (Simple Network Management Protocol? 
* SNMP is a network management set of protocols that can proactively monitor a system. The SNMP admin can set up automatic notifications of the network (like failed login attempts, thresholds of CPU utilization, etc). 
  - Systems can be queried about their general health: CPU Utilization, Disk Utilization and Status, Temperature, Memory, etc
  - SNMP is a method of network management. There is also proprietary agents, log-centric systems, and homegrown systems. 
    - Zabbix, used on DevOps, is an example. 

More SNMP Details: 
* SNMP uses ports 161/UDP to listen, using a Client/Server pull method
  - Uses 162/UDP to respond to events that it has laid "traps" for
* SNMP utilizes a `community string`, which is basically a password, sent in clear text & defaulted to “public”, is used to access Read-Only resources.
* Three Components: Managed Device, SNMP Service/Agent (Runs on the Device), Network Management System
  * The server that contains data collected by SNMP is called the Management Information Base (MIB)
  * Contains a Hierarchical List of Object Identifiers (OIDs)

***
# Network Management SNMP Lab Procedure

## Web01 Configuration
web01-savannah Setup: 
* Normal steps (network adapter, IP address, hostname, local admin user savannah.ciak-loc
* Skipping the addition to the domain and AD right now
* Test the functionality
* 10.0.5.200/24 

Utlize nmtui to do this
* [Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux)

# Configure fw01's SNMP Service 
Using the pfSense GUI in WKS01's web browser, I can enable SNMP services on fw01-savannah. 
* Navigate to 10.0.5.2 in the web browser and log in 
* Three bars top right corner, drop-down the services tab, select SNMP
* Select "Enable the SNMP Daemon and its controls" (pictured below). 
  - System Location: Lakeside 
  - System Contact: Savannah
  - Read Community String: SYS265
  - LAN for bind interface

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c7582619-e0df-45a6-99ac-88359cc2b73d)
* Restart the SNMP Service 
  - Red restart arrow 

***
## Configure Nmon01

Requirements for nmon01-savannah: 10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed nmon01-savannah, records, sudo named user, disable root SSH, and manage with sudo account via PuTTY or Powershell/SSH from mgmt01 
* [Disable Root SSH Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Securing-SSH-Lab)
* Utlize nmtui to do this [Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-3%3A-Linux)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a53767c2-f051-4f74-99eb-0dab43ef66a8)
* This is me testing some commands while ssh'd into nmon01-savannah as the privileged user savannah via mgmt01-savannah's powershell. 

## Install and test SNMP Client on nmon01-savannah

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/2c0f6c99-db4b-41ce-bc4d-5dcc8e0adb03)
* `sudo yum install net-snmp-utils`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9ed4d320-6df4-4875-9f13-c3a06b9e962d)
* testing that everything is all set (as it appears) so far
* `snmpwalk -Os -c SYS265 -v2c fw01-savannah system`

***
## Install SNMPD (a SNMP Server) on web01

TROUBLESHOOT: Despite lab instructions saying web01-savannah does not need to be in the AD, it actually does to be able to SSH into it. So I went ahead and made the A and PTR records 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c3cbb3b4-01ba-4cd1-87f8-5e8246e02ab1)
* SSH into web01-savannah
* Run `sudo yum install net-snmp-utils net-snmp`