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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f2c0191c-0278-41e7-9b50-66c196534561)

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
  - Troubleshoot w/ @dpzrz 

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
# Adding Docker to the Realm

```
sudo apt-get install realmd
realm discover savannah.local
```
* Install all the required packets listed in this output. In my use case, run the following: 

```
sudo apt-get update
sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
sudo realm join savannah.local
```

***
# Test Connectivity Deliverable 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/4275bbc0-2f13-4a66-852f-64242b040d55)

***
# Installing Docker

Follow Steps 1-3: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
sudo apt install docker-ce
sudo systemctl status docker
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d3b24f5e-c517-4e0c-bfc0-b94284738670)

```
sudo usermod -aG docker savannah
su - savannah
groups
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/0d6412d0-bd80-4758-ab42-6cc08c580424)

***
# Docker Commands Instructions from Digital Ocean

[Step 3 — Using the Docker Command](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04#step-3-using-the-docker-command)

Using docker consists of passing it a chain of options and commands followed by arguments. The syntax takes this form:
```
docker [option] [command] [arguments]
```
* To view all available subcommands, type: `docker`
* To view the options available to a specific command, type: `docker docker-subcommand --help`
* To view system-wide information about Docker, use: `docker info`

*** 
# Confirming Docker is Running 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/53c7d814-a7aa-41fe-b828-3da3eeabec1b)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f5474dd9-21ea-49b2-ae99-a831b3ec78f5)

***
# Docker Hello World: Ubuntu 20.04
