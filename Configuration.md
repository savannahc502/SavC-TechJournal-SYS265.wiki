# MooseFS | Build and Install and Test

***Introduction and Disclaimers***

Below are the six CentOS 7 VM Servers that will be used for the project. Include snapshots and that they are all configured to the correct LAN. 
* One Controller Server - web01 (10.0.5.200)
* One Metalogger Server - nmon01 (10.0.5.11) 
* Two Chunk Servers - chunk01 & chunk02 (10.0.5.8 & 10.0.5.9)  
  - Two HDDs on each, one HDD each is not configured, about 16GB each. 
* One Test Client Server - nmon02 (10.0.5.13)
* One Confirmation Client Server - ansible01 (10.0.5.91)

> Minimum for this build would be four servers (controller, metalogger, chunk servers x2). Clients can vary, and this project uses two client servers. 

> This build assumes you have a working network (DNS, gateway, etc) beforehand. 

> This project is meant for academic purposes only. Use in production is not recommended. 

***Team's Domain Name and Other Important IPs***
* Gateway - 10.0.5.2
* DNS - 10.0.5.5
* Domain Name - savannah.local 

***
# Part I | MooseFS Configurations

## Setup CentOS7 Controller

```
# Installing MooseFS Controller 

curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

yum install moosefs-master moosefs-cgi moosefs-cgiserv moosefs-cli

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

systemctl enable moosefs-master
systemctl start moosefs-master
systemctl enable moosefs-cgiserv
systemctl start moosefs-cgiserv

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload

# Should be able to access the MooseFS GUI via 10.0.5.200:9425 in a web browser
```

***
## Setup CentOS7 Metalogger

```
curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

yum install moosefs-metalogger

cd /etc/mfs
vi mfsmetalogger.cfg 
# change name of MASTER_HOST to DNS name web01-savannah
# remove the hastag next to MASTER_HOST 

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload

systemctl enable moosefs-metalogger
systemctl start moosefs-metalogger
```

***
## Two CentOS servers with two HDDs as the two chunk servers
* chunk01 (10.0.5.8) and chunk02 (10.0.5.9) ([documentation](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Lab-11%3A-Linux-Lab) for Linux Domain Join if wanted)

```
curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

yum install moosefs-chunkserver

cd /etc/mfs
vi mfschunkserver.cfg
# change name of MASTER_HOST to DNS name web01-savannah

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

parted -l
parted --align optimal /dev/sdb

(parted) mklabel gpt
(parted) mkpart mfschunks1 0% 100%
(parted) q

yum install xfsprogs
mkfs.xfs /dev/sdb1

sudo vi /etc/fstab
	# Add this line: /dev/sdb1/   /mnt/mfschunks1   xfs   defaults   0   0

mkdir /mnt/mfschunks1
mount /mnt/mfschunks1

chown mfs:mfs /mnt/mfschunks1
chmod 770 /mnt/mfschunks1

sudo vi /etc/mfs/mfshdd.cfg
# Add this line: /mnt/mfschunks1

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload

systemctl enable moosefs-chunkserver
systemctl start moosefs-chunkserver
```

***
![image](https://github.com/JNicholls2026/SYS-265-Puppet-Automation-with-OpenAFS/assets/113251856/91aab098-462b-43c3-a3db-54886e069a1c)
* Enter https://10.0.5.200:9425 in a web browser to access MooseFS 
* Check Disks and make sure that both configured chunks are there 
* Check servers and make sure all three servers are present (both chunks and the metalogger) 

***
## Setup Linux Box Client
nmon02-savannah at 10.0.5.13 

```
curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

yum install fuse fuse-devel
yum install moosefs-client

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload

vi /etc/mfs/mfsmount.cfg
# mfsmaster line equal to the web01-savannah IP address of 10.0.5.200

mkdir -p /mnt/mfs
mfsmount /mnt/mfs -H moosefs-master

# Repeat for ALL other desired Linux Clients
```

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113251856/f4a064ec-4983-46ee-9b61-81bf4636ee15)

***
## Testing MooseFS on Linux Box Client

```
cd /mnt/mfs #Mounted directory
echo "test" > test1
# In theory, this file should be viewable on all other MooseFS clients that have permitted access to viewing this mounted file.
```

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113251856/012ef6e2-6d75-4291-a480-3902d415d391)

***
# Part II | Plex Configurations
***

## Installing Plex on nmon02
* [Installation Resources](https://support.plex.tv/articles/200288586-installation/)
* [Plex Distributions](https://www.plex.tv/media-server-downloads/?cat=computer&plat=windows)

The link for installation can be found when hovering over the correct installation distribution, which as been linked above.

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113251856/52771f44-bfd8-4463-ae08-41186af223f0)

```
# Installing Plex on a CentOS 7 Machine 
sudo yum install epel-release

sudo rpm -Uvh [https://downloads.plex.tv/plex-media-server-new/1.40.1.8227-c0dd5a73e/redhat/plexmediaserver-1.40.1.8227-c0dd5a73e.x86_64.rpm](https://downloads.plex.tv/plex-media-server-new/1.40.1.8227-c0dd5a73e/redhat/plexmediaserver-1.40.1.8227-c0dd5a73e.x86_64.rpm?_gl=1*p96dw0*_ga*MzE2NzcxMjMwLjE3MTIxNzYzNDg.*_ga_G6FQWNSENB*MTcxMjE3NjM0Ny4xLjEuMTcxMjE3NjM4Mi4yNS4wLjA)

sudo yum install dnf
sudo dnf install plexmediaserver-1.40.1.8227-c0dd5a73e.x86_64
sudo systemctl status plexmediaserver

firewall-cmd --zone=public --add-port=32400/tcp --permanent
firewall-cmd --reload

	# Access the Plex web interface by navigating to http://10.0.5.13:32400/web in a web browser.
```

Once navigating to the web browser, this is what should be seen

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113251856/94ff1c00-f5b5-4309-8643-6a0b60a2b68c)

***

## Mounting Plex Files on nmon01 to MooseFS

Go to the dashboard and select the “Add Library” option, select the type, and name the library 

Next screen, select the “Browse for Media Folder) and select the specific mounting for MooseFS (our case /mnt/mfs), then “Add Library” 

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113251856/33a629a0-3d1c-4498-bb5f-368719ad4800)
* Click Next and then Done
* Plex will automatically begin scanning the directory for media files 

### Testing Plex Access to the Mounted Directory 
Download an mp4 file into the mounted directory (/mnt/mfs) 
* For our project, we downloaded an [mp4 file](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/raw/main/Pelican%E2%80%99t%20eat%20a%20Capybara.mp4) to this GitHub repository and then downloaded it on the nmon02-savannah machine using `wget` command 

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113316987/5f7ce1c7-3002-4a5a-812c-6681853959e0)
* Should be accessible in the Library now!!! 

***
## Testing Accessibility on other MooseFS Clients 
Testing if ansible01-savannah 10.0.5.91 can view /mnt/mfs and the mp4 file: 

```
curl "https://repository.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://repository.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

yum install fuse fuse-devel
yum install moosefs-client

vi /etc/hosts
# Add this line: 10.0.5.200 mfsmaster

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --zone=public --add-port=9422/tcp --permanent
firewall-cmd --reload

vi /etc/mfs/mfsmount.cfg
# mfsmaster line equal to the web01-savannah IP address of 10.0.5.200

mkdir -p /mnt/mfs
mfsmount /mnt/mfs -H moosefs-master

# Repeat for ALL other desired Linux Clients
```

Now ansible01-savannah should have access to that mp4 file: 

![image](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/assets/113316987/64289690-6b2f-4b07-9998-a108231fba94)
