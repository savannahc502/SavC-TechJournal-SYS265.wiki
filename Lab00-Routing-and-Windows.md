PreLab: 
* Take snapshots 
* Connect Network Adapters 
  - All should be LAN, Network layer [Firewall](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration) needs both LAN and WAN

Infrastructure Goal: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b3977317-1067-4c18-ae84-5e569f8a5a87)

***
# Lab Notes 

## Firewall Configuration: 
* em0, WAN, network adapter 1
  - WAN IP is 10.0.17.113/24
  - WAN's upstream gateway is 10.0.17.2
* em1, LAN, network adapter 2
  - LAN IP is 10.0.5.2/24
  - No up GW
* Upon bootup, the firewall will take a second to time out on the configurations. This is because it is trying to reach a dhcp that does not exist. 

Firewall Interface Configuration: 
* Detailed Instructions [Here](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration)
* Follow choice 2 to set interface IPs manually
* Check connectivity with ping in the shell (8)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d5fa214c-9f71-4cba-9e11-f87434a13776)

Web Interface PfSense Configuration:
* Utilize wks01-savannah to continue firewall configuration 

***
## wks01-savannah configuration: 
* Change the PC name to wks01-savannah
* Add a local admin user [(documentation)](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration)
  - lusrmgr.msc (Account System Settings) > Users > Add New User (savannah.ciak-loc) > Password Never Expires
  - disable champuser 
  - DONT BE SILLY LIKE ME REMEMBER TO ADD savannah.ciak-loc TO THE ADMIN GROUP FIRST (thankful for snapshots). 
* Static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface)

***
## Continued PfSense Configuration
* Navigate to https://10.0.5.2 and login using admin/pfsense
* Follow the FW wizard and make the following changes:
  * hostname: fw01-savannah
  * Domain: savannah.local
  * Primary DNS Server 8.8.8.8
  * Uncheck block RFC1918 Private Networks (Step 4)
  * If you change the password, take steps to remember it
  * EST timezone

***
## AD/DNS Configuration
* [Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29)
* On boot, change admin password when prompted and use default settings
* [Configuring the File Server with CLI and AD's Server Manager](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Lab-07%3A-Server-Core-and-File-Services#configuring-the-file-server-with-cli-and-ads-server-manager)
  - `sconfig`
    - Network Settings
      - IP:  10.0.5.5
      - Netmask: 255.255.255.0
      - Gateway: 10.0.5.2
      - Preferred DNS: 10.0.5.2
      - Computer Name: ad01-savannah
      - Manual Windows Update

**NEW CHANGE: AD Configuration via CLI, no GUI**

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/ece71e93-9de0-4764-b8c4-1cb87cf7b869)
* `powershell` invokes powershell in a cmd cli 
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName savannah.local`
  - When complete, you should be the **_domain_** controller, not the local admin of ad01-savannah (savannah\Administrator)

***
## Windows 2019 Server w/ GUI
* MGMT01 > mgmt01-savannah
  - Job: remotely manage any server core systems

Configurations: 
* `sconfig` from command prompt, make updates manual
* 10.0.5.10/24 (255.255.255.0)
* DNS 10.0.5.5 (ad01-savannah)
* join to savannah.local
  - TROUBLESHOOT: 
    - Issue with joining domain, make sure to specify savannah\administrator 
    - Can check this with `whoami` on the AD

Reboot, log in to the **domain** (not the local host) as savannah\administrator
* server manager > manage > add roles and features > features (select the same from below) 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/71361c6d-9b07-4752-ac43-92bb04929257)
* After installation is complete, add ad01 to the list of managed servers.
  - [Previous documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-7%3A-Server-Core-and-File-Services#configuring-the-file-server-with-cli-and-ads-server-manager)
    - Right click on All Servers > Add Servers > type "ad" and click "find now" > select the file server hostname > After completion the all servers category should appear

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f623ecb5-e69e-4605-9ef6-8f88aeb8954b)

***
## Active Directory Users on mgmt01-savannah

Active Directory Users and Computers:
* savannah.ciak (normal user)
* savannah.ciak-adm (named domain admin)
  - Add -adm account to the Domain Admins group

***

NEW CHANGE: DNS MANAGER is now on the ad01-savannah, not the current mgmt01-savannah
* To access the DNS Manager GUI on ad01-savannah via mgmt01-savannah, do the following: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9fcab111-be36-42a6-baf9-2a6531800ac6)

* Create a Reverse Lookup Zone for the 10.0.5 network
* Create an A record and PTR record for fw01-yourname (10.0.5.2)
* Manually add the PTR records for ad01 (10.0.5.5) and mgmt01 (10.0.5.10)
* Might as well add records for wks01-savannah right now too (10.0.5.100)

Test savannah.ciak-adm login on mgmt01-savannah

Do the necessary tasks to add wks01-savannah to the domain
- Either network and sharing center or cmd commands to join domain
  - Control Panel > System and Security > System > Change Settings > Change (for name or domain) > Click Domain > Write "savannah.local"
- change DNS lookup to ad01-savannah at 10.0.5.5 
- Check PTR and A records
- Check connectivity with pings of IPs and Hostnames 

*** 

# New Commands
* `Get-ADComputer -Filter *`: Lists the computers in the active directory
* `Get-ADUser -filter 'Name -like "sav*"' -Properties MemberOf`: Lists the users
* `Gen -DnsClientServerAddress`
* `Get-DnsServerResourceRecord -ZoneName savannah.local -ComputerName ad01-savannah -RRType A`
* `Get-DnsServerResourceRecord -ZoneName 5.0.10.in-addr.arpa -ComputerName ad01-savannah -RRType PTR`

***
# Further Research

## Containerization 

Containers allow software and applications to be packaged and used on different machines but do not contain the dependent OS. Instead, the container draws from the kernel of the OS of the machine they are running on (often giving the adjective "lightweight" to containers". This means that a container is similar to a Virtual Machine since the processes are contained, except that it can "run consistently on any infrastructure" and is not dependent on its own OS. Containers are therefore portable, speedy, and isolated, and make for great testing grounds. Examples of container companies include Docker and Kubernetes. 

Source: https://www.ibm.com/topics/containerization

## DevOps 

DevOps combines "development" and "operations." IT teams that employ DevOps adopt the philosophy that collaborative development will lead to increased efficiency and automation of a company's operations. DevOps will often employ continuous deployment and integration, trying to automate repetitive tasks. An example would be deploying virtual machines each semester for individual students to use on their campus's LAN: creating a script with your DevOps team to automate this process can speed up deployment and reduce errors. DevOps teams will also spend their time researching ways to automate real-time monitoring, like alerts for failed login attempts. 

Source: https://www.techtarget.com/searchitoperations/definition/DevOps

## Windows Server Core

At the start of this lab, I was unfamiliar with the term "Windows Server Core." However, the term is aptly named and semi-self-explanatory. 
* CLI-only version of the typical Windows Server with a desktop view
* This is for efficiency's sake, as it is assumed that a majority of the time, the capabilities of the system will be accessed remotely (via SSH, PowerShell, RSAT, PuTTy). 
  - Less need for memory since there would be less RAM and GUI dependency 

Source: https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core