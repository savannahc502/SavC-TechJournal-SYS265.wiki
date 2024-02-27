Git and Github are used to store code and scripts. You can pull code from Github onto a computer using git, and you can also push changes to code made on a computer. This lab practices using Git across Windows and Linux VMs and ends in a script that sets up a passwordless SSH login.

***
# Starting up Git and Pulling a Repository
Install git on docker01: 
```
sudo apt install git 
```

### Git for Pulling GitHub Repositories
Git is a powerful tool for pulling code from GitHub repositories. 
```
sudo git clone https://github.com/savannahc502/SavC-MiniDockerProject.git
``` 
* This will copy the repository to the current working directory

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c7a11f36-d482-43de-b416-108b807ca3a5)

***
# Git: Add, commit and push

While in the repository you just pulled: 

```
echo "docker01 configuration" >> test.txt
git add .
git status
git config user.email ___
git config user.name savannahc502
git commit -m "added a test.txt file" 
git push
```

