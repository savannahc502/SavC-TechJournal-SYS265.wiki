Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. Copying from this or any of my wikis is discouraged because you risk committing plagiarism and copyright issues.
***

This lab aims to use an ansible system to setup automatic configurations/software deployments throughout the network, building on a previous lab of SYS255. 
* controller (ubuntu) 10.0.5.90 controller01-savannah
* ansible1 (centos) 10.0.5.91 ansible01-savannah
* ansible2 (rocky) 10.0.5.92 ansible02-savannah

References: 
* [SYS-255 Automation Lab](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-12%3A-Automation)

***
# Networking: 

* Ethernet cord and launch 
  * nmtui or [ubuntu setup](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Docker-Lab%3A-Ubuntu-20.04-Cloud-Server)

***
Ubuntu: 
* Configure /etc/netplan/00-installer-config.yaml
```
sudo passwd champuser
cd /etc/netplan
sudo vi 00-installer-config.yaml
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d071347f-4f56-426b-9351-3dd1c38c1f33)

```
sudo netplan apply
ip addr
ip route show
```

Hostname Configuration: 
```
cd ~
cd /etc/netplan
sudo vi /etc/hostname
```
* ubuntu should be the only phrase in the file, change it to controller01-savannah

```
sudo vi /etc/hosts
```
* update in the same way

For Cloud Ubuntu 20.04 Only: 
```
sudo vi /etc/cloud/cloud.cfg 
```
* Make sure the line preserve_hostname is set to TRUE.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f3fed5ac-e0ae-4c57-96ef-339a12b3a4b6)

```
sudo systemctl reboot
```

***
Nmtui: 
  * IP Address 
    * `Switch IPv4 Configuration to Manual`
  * 10.0.5.2 Gateway/Firewall
  * 10.0.5.5 DNS
  * Hostname 
  * `systemctl restart network`

***
Users: 
* Add named privileged user 
  * Create the following Linux accounts:
    - On controller, create a named sudo user `savannah`, & another sudo user named `deployer`
    - On ansible1 and ansible2, create a sudo user named `deployer`
      - All deployer passwords should be the same
    - Run `usermod -aG wheel username` and `usermod -aG adm/sudo username`
      - For [Ubuntu sudo user documentation ](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Docker-Lab:-Ubuntu-20.04-Cloud-Server#named-sudo-user-ubuntu-2004-cloud-server)
* After all of this is completed, follow the steps in the procedure section of [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns) under "DNS and DNS Record Setup" and create the new host for the Foward Lookup Zone (remember to check off PTR as well). 
* No need for domain joined

***
Disable SSH Root Login: 
```
sudo vi /etc/ssh/sshd_config
```
* PermitRootLogin yes replace the word Yes with the word No
* Save and then reset the service 

***
Networking Proof Deliverable: 
