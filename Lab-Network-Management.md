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