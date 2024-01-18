PreLab: 
* Take snapshots 
* Connect Network Adapters 
  - All should be LAN, Network layer [Firewall](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration) needs both LAN and WAN

Infrastructure Goal: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b3977317-1067-4c18-ae84-5e569f8a5a87)

***

Firewall Configuration: 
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
wks01-savannah configuration: 
* Change the PC name to wks01-savannah
* Add a local admin user [(documentation)](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-1%3A-Virutal-Firewall-and-Workstation-Configuration)
  - lusrmgr.msc (Account System Settings) > Users > Add New User (savannah.ciak-loc) > Password Never Expires
  - disable champuser 
* Static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface)

***
Continued PfSense Configuration
* Navigate to https://10.0.5.2 and login using admin/pfsense
* Follow the FW wizard and make the following changes:
  * hostname: fw01-savannah
  * Domain: savannah.local
  * Primary DNS Server 8.8.8.8
  * Uncheck block RFC1918 Private Networks (Step 4)
  * If you change the password, take steps to remember it
  * EST timezone

***
AD/DNS Configuration
* [Documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29)
* On boot, change admin password when prompted and use default settings
* [Configuring the File Server with CLI and AD's Server Manager](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-7%3A-Server-Core-and-File-Services#configuring-the-file-server-with-cli-and-ads-server-manager)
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
Windows 2019 Server w/ GUI
* MGMT01 > mgmt01-savannah
  - Job: remotely manage any server core systems

Configurations: 
* `sconfig` to do it manually 
* 10.0.5.10/24 (255.255.255.0)
* DNS 10.0.5.5 (ad01-savannah)
* join to savannah.local
  - TROUBLESHOOT: 
    - Issue with joining domain, make sure to specify savannah\administrator 
    - Can check this with `whoami` on the AD

Reboot, log in to the **domain** (not the local host) as savannah\administrator
* server manager > manage > add roles and features > features (select the same from below) 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/3cdf17ae-7161-4988-bb35-e20576a19fd6)
* After installation is complete, add ad01 to the list of managed servers.
  - [Previous documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-7%3A-Server-Core-and-File-Services#configuring-the-file-server-with-cli-and-ads-server-manager)
    - Right click on All Servers > Add Servers > type "ad" and click "find now" > select the file server hostname > After completion the all servers category should appear

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f623ecb5-e69e-4605-9ef6-8f88aeb8954b)

***
Active Directory Users on mgmt01-savannah