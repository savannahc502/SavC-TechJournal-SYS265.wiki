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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6ea7b2c3-43db-4673-a91a-66fea6bd314a)

***
SSH and Sudo Login Deliverable: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b681ba77-1f07-4840-ab6b-f7a8c2379a27)

***
# Installing Ansible

On controller01-savannah: 
```
sudo apt install ansible sshpass python3-paramiko 
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7f4e1e55-a1f6-428e-a4ce-bc2c5dfb882a)

***
# Passwordless Login
* Create the directory and file /etc/sudoers.d/sys265 on all Linux systems.
* Add the following line to those files. That will allow the deployer sudo user to elevate without a password, which is essential for ansible deployments: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a1c17a30-67e7-4d20-acd2-10a40b7c113c)

***
As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.
* On controller01-savannah, `ssh-keygen` to generate the key 
* Copy the key to the other two boxes with `ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname`
  - Make sure the user name is the same deployer one! 
* `eval $(ssh-agent)` will start the ssh agent
* `ssh-add -t 14400` will increase the time needed before authenticating again (4 hours in this case)  

Demonstrating passwordless login: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/1ca2049f-d47e-4b4b-bbf0-0da8fa9a5546)

***
# First Ansible Run
Setup the following directory hierarchy and inventory file on controller-yourname. The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS. Run the first ansible ping.

From controller01-savannah as deployer user:
```
mkdir -p ansible/roles
cd ansible/
echo ansible01-savannah >> inventory.txt
echo ansible02-savannah >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/3f87a85e-730a-49c4-9d35-e8d1276a2ed2)

***
Try a few ad-hoc operating system commands similar to the use of `id` below:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/cb260f95-99f7-4bd9-b9c1-bbfe90d4d939)

Examples Deliverable: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/05c8b97f-d9c6-4926-bd7a-86d5248ef583)

***
# Categorizing Hosts by Type in Ansible

Update your inventory to categorize your ansible2 host by type. Then test ping against just the
hosts under the [webmin] tag: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6fa76fa4-446f-49b0-838e-fa3d5c48b6be)

***
# webmin playbook installation

[Ansible galaxy](https://galaxy.ansible.com/ui/) is similar to Docker Hub and contains a rich set of Ansible scripts. We are going to use a relatively simple script that installs an administration tool on our Centos server.
* The playbook we used was `ansible-galaxy install semuadmin.webmin -p roles/` 
  - Sometimes an error that the playbook no longer exists. 

Configure the inventory so that ansible2 is in the webmin group. Create a playbook called webmin.yml within the roles directory that has the displayed content. Recall that there are 2 OS families in play for ansible here: Redhat and Rocky (syntax hint). Don't use tabs, use two spaces for indentation.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/80393932-0236-48fc-99aa-1fc3637bf50d)
* [webmin.yml](https://github.com/savannahc502/SavC-TechJournal-SYS265/blob/main/SYS265/ansible/webmin.yml)

***
Syntax Issue: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b1913d21-0ac7-4a8a-a289-a5e16427fb89)
* I needed to deploy Webmin to only Ansible02 using the anisble playbook found on galaxy and controlling the dep[lpoyment with my own webmin.yml playbook. Ansible02 is running Rocky Linux. Rocky and CentOS are nearly identical and part of the redhat family. However, the file seen above from the galaxy downloaded needs to specify rocky so no errors are thrown in playbook deployment. 

***
Executing the Playbook: 
* This may take a momement
* From the Ansible directory, run `ansible-playbook -i inventory.txt roles/webmin.yml`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/639f4a45-36fb-444b-af9d-3a4d698e7839)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/8c804a62-6af4-4137-8742-2081ea03156a)

***
Testing Webmin Login: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c8db248a-0346-4853-a3c9-eacfca4a7fa7)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/46fad038-c235-406b-90e9-4911a1d72538)

***
# Picking my own Ansible Galaxy Role for ansible01-savannah

Source:
* https://galaxy.ansible.com/ui/standalone/roles/mrlesmithjr/opennms/
* https://github.com/mrlesmithjr/ansible-opennms

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/ecc4a955-e449-4eb7-baf2-0808f3417905)
* `ansible-galaxy role install mrlesmithjr.opennms`
* Moved the directory since it kept download to .ansible instead of the ansible directory 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/72cb3c5c-9841-4ff1-856e-d87d14a6d38b)
* Next, create the yml file (I used an example provided by the playbook creator)
  - I changed the hosts specification to opennms, and I added the handlers section
* MAKE SURE TO SPECIFY only the hosts you want to use! This is easily done with groups. In the above picture, I specified the OpenNMS group. Below is the inventory file that specifies this: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9eb4c064-dc51-4351-8c0d-83b6dd4c1748)

***
Test Run: 
* From the Ansible directory, run `ansible-playbook -i inventory.txt roles/opennms.yml`
  - This must be done so that the inventory file is found and read. This is why the opennms.yml file has a directory specification. 
