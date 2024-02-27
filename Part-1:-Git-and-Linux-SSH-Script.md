Git and Github are used to store code and scripts. You can pull code from Github onto a computer using git, and you can also push changes to code made on a computer. This lab practices using Git across Windows and Linux VMs and ends in a script that sets up a passwordless SSH login.

For Part 2 of the Lab: https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Part-2%3A-Git-and-Linux-SSH-Script

***
# Starting up Git
Install git on docker01: 
```
sudo apt install git 
```

***
## Git for Pulling GitHub Repositories
Git is a powerful tool for pulling code from GitHub repositories. 
```
sudo git clone https://github.com/savannahc502/SavC-TechJournal-SYS265
``` 
* This will copy the repository to the current working directory

***
## Personal Access Key

Git no longer uses passwords for cloning and pushing github changes. Instead, try setting up a personal access key. 

```
git remote -v
```
* This will show the current URL. We want to change this to include our GitHub's username (savannahc502) and a personal access token. 
  - Go to the settings of your user in GitHub
  - Go to Developer Settings
  - Personal Access tokens (classic) 
  - Create a token with the needed permissions
  - Save the token securely 

Now, edit the URL with this command: 
```
git remote set-url origin https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```

***
# Git: Add, commit and push

While in the repository you just pulled, create some file placeholders:

```
touch docker-compose.yml
touch telegraf.conf
touch influxdb.yml
touch chronograf.yml
echo "docker01 configuration" >> README.md
git add .
```

***
The `git status` command run inside the github directory will show the pending changes: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/80067847-8dbc-4116-9287-907b20ef63d4)

***
Time to push the changes: 

```
git config user.email ___
git config user.name savannahc502
git commit -m "added a README.md file" 
git push
```

Results: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/01ffc442-0452-42d3-979a-b8615041e700)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a4df09b3-13c6-454e-9726-7e0e1eba1592)

***
# Git clone
Once pushed, you can always recover files deleted locally by doing a git checkout. Delete the README.md file from the local repo on docker01: 


![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/90457155-e6eb-43b9-ac2b-3185a4faf08e)

***
# Git on Windows

Install the 64-bit version of Git on mgmt01 using defaults: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/97ad03fa-647f-448f-ab44-45724a69c107)

***
# Clone your repo on mgmt01

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/441601f3-53fe-49cc-adb2-cf30e3b8438d)

```
cd ~/Desktop/SavC-TechJournal-SYS265/SYS265
mkdir mgmt01
cd mgmt01
hostname
echo hostname >> README.md
git add .
git commit -m "added a readme"
git push
```
* Windows GIT assumes a username and email 

Result: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b0237919-7007-4c2f-bc80-e21c326eb08c)

***
Oops ... the intent was to put the actual hostname in the README file. Figure out the correct use of echo to make that happen: 

```
echo $(hostname) >> README.md
```
* Add, commit, and push again 

Result: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/38c103f6-2394-40ef-899d-4999170e3f55)

***
# Git pull
Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/24d1802b-2148-4e91-b861-266c672f2a86)

```
git status
git pull
```

***