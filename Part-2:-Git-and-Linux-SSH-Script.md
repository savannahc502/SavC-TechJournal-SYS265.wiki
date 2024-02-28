Git and Github are used to store code and scripts. You can pull code from Github onto a computer using git, and you can also push changes to code made on a computer. This lab practices using Git across Windows and Linux VMs and ends in a script that sets up a passwordless SSH login.

For Part 1 of the Lab: https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Part-1:-Git-and-Linux-SSH-Script

***
# Hardening SSH

On Web01: 

```
sudo yum install git
sudo git clone https://USERNAME:TOKEN@github.com/savannahc502/SavC-TechJournal-SYS265
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/607b5396-ec4c-4347-8587-329b09915ea1)
* Setup a new linux directory and subdirectories

Create a shell script placeholder: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f21fdbbe-00e8-4389-a09f-6c5e4d8095c0)
* Add, commit, and push again
* **try using sudo if you're getting permission denied errors**

Result: 
![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/753ead21-0743-4482-8003-3d5d0c28085a)

***
# RSA keypair

Create an RSA Keypair on web01, with no passphrase required. Copy the PUBLIC key to the local repo, see the last two lines. Do not use sudo when generating the key. 

```
cd ~/SavC-TechJournal-SYS265/SYS265/linux/public-keys
ssh-keygen -t rsa -C "sys265"
sudo cp ~/.ssh/id_rsa.pub .
```

Now add, commit and push the web01 modifications.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/21c0115b-40f8-4a1e-98dc-e5d13c244309)

***
# Hardening Script

On docker01, pull to synchronize your repo: 

```
cd SavC-TechJournal-SYS265
git pull
```

***
The following code shows the manual creation of a user that can only login via RSA Private Key. Later, I will need to figure out how to create such a user using a script. In this case, SYS265 is the created user.
Do the folowing on docker: 

```
sudo useradd -m -d /home/sys265 -s /bin/bash sys265
sudo mkdir /home/sys265/.ssh
sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh
sudo chmod 600 /home/sys265/.ssh/authorized_keys
sudo chown -R sys265:sys265 /home/sys265/.ssh
```

Check that the configuration worked by going to docker01 FROM web01: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a1f44540-0fb0-422b-a7cb-b0e09be89621)

*** 
Let's automate creating authorized ssh users with a script. File to be edited: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/4d6d1827-b3cb-4cf4-be7b-b1c5e50bfb06)

[HyperLink to ssh script](https://github.com/savannahc502/SavC-TechJournal-SYS265/blob/main/SYS265/linux/centos7/secure-ssh.sh)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/25eb8477-7811-4ebc-bfd9-34a75e3f2679)

***

Resources for Scripting: 
* https://stackoverflow.com/questions/36070562/disable-ssh-root-login-by-modifying-etc-ssh-sshd-conf-from-within-a-script
* https://www.cyberciti.biz/faq/how-to-check-ubuntu-version-in-linux-command-line/ 


