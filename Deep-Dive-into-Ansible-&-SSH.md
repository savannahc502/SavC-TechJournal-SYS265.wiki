Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. Copying from this or any of my wikis is discouraged because you risk committing plagiarism and copyright issues.
***

This lab aims to use an ansible system to setup automatic configurations/software deployments throughout the network, building on a previous lab of SYS255. 
* controller (ubuntu) 10.0.5.90
* ansible1 (centos) 10.0.5.91
* ansible2 (rocky) 10.0.5.92 

References: 
* [SYS-255 Automation Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-12%3A-Automation)

***
Networking: 

* Ethernet cord and launch 
  * nmtui 
  * IP Address 
    * `Switch IPv4 Configuration to Manual`
  * 10.0.5.2 Gateway/Firewall
  * 10.0.5.5 DNS
  * Hostname 
  * systemctl restart network
* Add named privileged user 
  * Create the following Linux accounts:
    - On controller, create a named sudo user (your name), & another sudo user named ‘deployer’
    - On ansible1 and ansible2, create a sudo user named ‘deployer’
    - All deployer passwords should be the same
    - Run `usermod -aG wheel username` and `usermod -aG adm/sudo username`
* After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). 
* No need for domain joined

Networking Proof Deliverable: 
