# Lab Introduction
Goal: Setup a Docker Server with Ubuntu 20.04 Cloud Server (10.0.5.12)

PreLab: 
* LAN Network Adapter
* Snapshot
* Champuser login

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7a5f53c3-49a7-4db5-8558-93ec017e1d03)

***
# netplan Configuration: Ubuntu 20.04 Cloud Server
Configure /etc/netplan/00-installer-config.yaml
```
sudo passwd champuser
cd /etc/netplan
sudo vi 00-installer-config.yaml
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/195196fa-7d83-4cc4-ba09-45107ff6f198)

```
sudo netplan apply
ip addr
ip route show
```
* Set and confirm new settings 

Resource: https://gal.vin/posts/2023/ubuntu-static-ip/

***
# Hostname Configuration: Ubuntu 20.04 Cloud Server

```
cd ~
cd /etc/netplan
sudo vi /etc/hostname
```
* ubuntu should be the only phrase in the file, change it to docker01-savannah 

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

Resource: https://phoenixnap.com/kb/ubuntu-20-04-change-hostname

***
# Named Sudo User: Ubuntu 20.04 Cloud Server

```
sudo adduser savannah
sudo usermod -aG adm savannah 
sudo adduser savannah sudo 
id savannah
su - savannah
```

***
# Disable the SSH root login: Ubuntu 20.04 Cloud Server

```
sudo vi /etc/ssh/sshd_config
```
* PermitRootLogin yes replace the word Yes with the word No
* Save and then reset the service: `service ssh restart` and `service ssh start`

***
# Adding docker VM to the DNS

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/97117b70-bd35-4c39-a3bc-4fc604a8d07b)

***
# Test Connectivity Deliverable 