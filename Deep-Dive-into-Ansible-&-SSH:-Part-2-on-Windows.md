Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. Copying from this or any of my wikis is discouraged because you risk committing plagiarism and copyright issues.

[Part 1 of the Lab](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Deep-Dive-into-Ansible-&-SSH:-Part-1-on-Linux)
***

# Windows Automation
In Systems Administration 1, we explored the basics of Linux automation with Ansible. We will now see how Windows Administration can be achieved using the same framework.

***
## Preparing MGMT01 for Ansible
Make sure OpenSSH is running on mgmt01 > in my case it was not installed according to the services application, so I followed the next steps outlined in the lab. Run the following code in the administrative PowerShell: 

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```
* This did not work, and I received the following error: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9cb3b4f5-fd55-4200-9641-28aec27ff4ce)

### Troubleshooting OpenSSH Installation 

Resources Consulted: 
* https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell
* https://woshub.com/connect-to-windows-via-ssh/
  - https://github.com/PowerShell/Win32-OpenSSH/releases/
* https://youtu.be/bIFPfrxkCDg?si=2m4edsyDMfN7EyLv
* https://www.saotn.org/install-openssh-in-windows-server/
