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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/097854f0-58ad-492e-995b-6d5735958a5e)

***
# Install Docker-Compose

Follow Step 1: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/efb1257d-69b3-48fb-8029-bff3cf86086f)

***
# Hello SYS265 Docker 
The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/93d101ff-0134-4f1c-ba1f-209a696970e0)

***
![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/241d4fae-8d94-4ace-a2d9-842180982c1e)
* You can list the downloaded images on docker01 with `docker images`

***
# Docker Arch Linux Container
The following commands will:
* Print out the current version of Ubuntu on docker01.
* Print out the current version of docker01's linux kernel.
* Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
* Print out the kernel being used by the Ubuntu container.

```
cat /etc/lsb-release
echo "Current Kernal is: 4(uname -a)" 
docker run -it archlinux /bin/uname -a
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a0a91b93-cddd-4bb8-ab13-dba61526c33f)

***
# Docker Web Application
The following command will pull down the image, application and dependencies associated with a simple python web application.

```
docker run -d -P training/webapp python app.py
docker ps 
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/939609e8-4d37-44a1-892f-4c4f81cd7c47)

***
# Docker Networking

Docker has configured packet forwarding on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (32768/tcp in this case) that shows up in docker ps through your firewalld firewall and reload.

[Helpful resource](https://askubuntu.com/questions/1259860/on-ubuntu-20-04-how-do-you-open-a-port-in-the-firewall)

```
sudo ufw enable
sudo ufw allow 32768
sudo ufw allow OpenSSH
sudo ufw reload
sudo ufw status
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/1cc90e6e-2423-43c9-8d9c-fa99e959be39)


Stop the testapp:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/73b56bba-9079-4f08-8acb-4ccd98f5fc02)

***
# Dockerized Wordpress
Provided Resource: https://github.com/docker/awesome-compose/tree/master/wordpress-mysql 

```
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
```
* We can navigate to the .yaml file and use the command `docker compose up -d`. This will trigger progress bars and a readout of installation (@dpzrz) 

```
docker compose up -d
docker ps
```
* Run that second command to see proper installation 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/ea39a113-960e-41aa-84bb-6b313d4fa6c1)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/0acbcff6-e4a9-4aeb-9107-0569df0bd7cc)
