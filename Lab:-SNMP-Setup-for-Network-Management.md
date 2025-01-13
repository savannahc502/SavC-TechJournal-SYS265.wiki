This lab requires completion of [Lab00 Routing and Windows](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab00-Routing-and-Windows).
***

# SNMP Overview
What is SNMP (Simple Network Management Protocol)? 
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
* [Previous Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Lab-03%3A-Linux-and-DHCP)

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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6af1de29-dc72-46a5-acaf-598baa2e3d14)
* I will now be messing with the /etc/snmp/snmpd.conf file, so I made a backup first 


* Wipe the original /etc/snmp/snmpd.conf file and configure the server file with just these lines 
  - com2sec myNetwork 10.0.5.0/24 SYS265 
  - group myROGroup v2c myNetwork
  - view all included .1 80
  - access myROGroup "" any noauth exact all none none

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/60a9a457-d251-4c9d-8195-2ff024e63871)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b3ddc428-8fe9-46d9-992c-e20c8dc6b495)

* Enable and start snmpd service 
  - `sudo systemctl enable snmpd`
  - `sudo systemctl start snmpd`
* Check snmpd status
  - `sudo systemctl status snmpd`
* Allow port 161/udp or the snmp service through the firewall permanently
  - sudo firewall-cmd --add-port=161/udp --permanent
  - sudo firewall-cmd --add-port=162/udp --permanent
  - sudo firewall-cmd --reload

Testing Query of web01-savannah from nmon01-savannah
* Exit web01-savannah and ssh into nmon01-savannah from mgmt01-savannah
* run `nslookup 10.0.5.200`
* run `snmpwalk -Os -c SYS265 -v2c web01-savannah system`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/42033986-6d20-48a4-92e8-80fec55f0194)

***
## Install SNMP Service on AD01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/20e0bd67-7fbf-47f5-8f95-5a6c86e3d57a)
* Server Manager via mgmt01-savannah > all servers > right click on ad01-savannah > add roles and features

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/328e91ad-3cc3-424b-829f-de5ce645d1bf)
* Go through normal process and select "SNMP Service" in the features tab. 

***
## Install SNMP Tools on MGMT01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/db208b8f-c6b1-4a4e-b9c7-69d2d81704b7)
* Follow the same steps as the previous but do this on the mgmt01-savannah server for the SNMP Tools (subset of RSAT features, as pictured above). 

***
## Enable Remote Management on AD01 with Remote PowerShell 
Remote Computer Management via server manager in mgmt01-savannah does not work immediately for my remote AD01 Server due to firewall restrictions on the AD01. 
* To fix this I first need to figure out how to invoke a remote PowerShell session with AD01 from mgmt01.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/13a6b573-4aa8-4c2c-bd60-ee1f34bb2ac7)
* `Enter-PSSession -ComputerName ad01-savannah -Credential savannah\administrator`
  - the admin user on ad01-savannah is savannah\administrator 
  - Resource [Remote PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/running-remote-commands?view=powershell-7.4)
* `Set-NetFirewallRule -Display Group "Remote Event Log Management -Enabled True`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/2eb713d9-7554-4c8e-899d-626c6af0da3e)
Remote Computer Management session again, the error should go away.

***
## SNMP Service Security Properties on AD01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/76690854-2ed8-473d-ae6d-e6ee8512678f)
* Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01-savannah
 * Restart the SNMP Service on ad01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/fe13a20a-2958-4a31-9ea1-050c748e74e0)
* If all is well, this SNMP query to ad01-savannah should work (though the number may vary). 

`PLEASE DO THIS ON MGMT AS WELL -- ANY COMPUTER NEEDS THE SNMP SERVICE CONFIGURED WITH THE COMMUNITY STRING`

***
![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/3e0a455e-02dd-4d5a-96f1-f3d16ca70ee7)
* more testing of SNMP query functionality against ad01-savannah

***
# Further Research 

## Community Strings 
* An SNMP Community String is similar to a password/userID to allow access to a device's statistics collected via the SNMP. 
* Only used by SNMPv1/v2 because SNMPv3 uses a username/password authentication
* There is a security flaw inherent in having a community string be in plaintext since it can easily be captured when monitoring packets 
* This is why it is very important to limit access and utilize the least privilege of admin accounts for SNMP practice, and why SNMPv3 offers more protection (the username/password can be encrypted). 

Resources: 
* https://www.paessler.com/whatisansnmpcommunitystring

## TCP Dump
* The command `tcpdump` in a CLI allows you to "capture and analyze network traffic going through your system." 
* This is useful for troubleshooting network issues and determining security flaws 
  - For example, the ability to see the community string in the lab 
* There are many different functionalities and flags that can be used with `tcpdump` in Linux. 
  - Many Linux distributions come with it already installed along with its dependencies 
* You have to specify the interface you want to capture traffic on. You can list available interfaces with `tcpdump --list-interfaces`
  - This is a similar functionality to wireshrak, which requires the selection of an interface first 
* The `-c` flag can limit how many packets you want to capture 
* The manual page for `tcpdump`: https://www.tcpdump.org/manpages/tcpdump.1.html

Resources: 
* https://opensource.com/article/18/10/introduction-tcpdump
* https://www.tcpdump.org/manpages/tcpdump.1.html

## Object Identifiers (OIDs)
* An Object Identifier (OID) is a function of SNMP (Simple Management Network Protocol) 
* An OID is a string of numbers, with each number representing a different number that SNMP utilizes to "generate relevant information about the data that it receives in this format." 

| OID Number | Name | Description | 
| ---------- | ---- | ----------- | 
| 1 | ISO | "ISO is the body that helped to establish the standard known as OID" |
| 2 | ORG | "Indicates that an organization will be identified next" | 
| 6 | DoD | "United State Department of Defense | 
| 1 | Internet | "This means that the communication method will occur over the internet or a network" | 
| 4 | Private | "This means that the device was created by a nongovernmental organization" | 
| 1 | Enterprise | "The device manufacturer has been designated an enterprise status" | 

OID Formatting: 
* For devices that are non manufactured by the government, the first six numbers are 136141.
* Numbers 7-10 represent the organization
* 11 is the type of device
* 12 is the remote terminal or not
* 13-14 is alarms/points
* 15-17 are ports, port addresses, and port displays
* 18-19 point number and state of the point 

Management Information Base (MIB)
* MIB decodes the OIDs to human readable text 

Resources: 
* https://www.ittsystems.com/snmp-oid-versions-functionality/#wbounce-modal
