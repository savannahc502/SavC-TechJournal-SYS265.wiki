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
Troubleshooting Steps that did not work: 
* Running different variations of the same command
* Using a GUI to install it via settings 
* Trying to change automatic update settings 

Resources Consulted: 
* https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell
* https://woshub.com/connect-to-windows-via-ssh/
  - https://github.com/PowerShell/Win32-OpenSSH/releases/
* https://youtu.be/bIFPfrxkCDg?si=2m4edsyDMfN7EyLv
  - Windows Update Error 0x80070422 (found the error code after trying to install OpenSSH in GUI) --> Windows Update was turned off, but I didn't want to enable it to automatic 
* https://www.saotn.org/install-openssh-in-windows-server/

> Through my troubleshooting and research, I realized that the method of installing OpenSSH Server provided in the lab (PowerShell's Add-WindowsCapability cmdlet) was outdated and errors on occasion. Not much documentation is available on this issue. 
> > Microsoft has also released a newer method to replace the PowerShell Add-WindowsCapability cmdlet --> .msi Windows Installer installation files. 

After consulting other students in SYS-265, they recommended utilizing this [website](https://www.saotn.org/install-openssh-in-windows-server/#google_vignette) that I found in my research and using an OpenSSH for Windows release from the official PowerShell GitHub page. 
1. Download the latest release from https://github.com/PowerShell/Win32-OpenSSH/releases 
2. `Unblock-File .\Downloads\OpenSSH-Win64.zip`
   - Might have to do this from non-administrator PowerShell 
3. `Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .`
4. `Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'`
5. `&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX`
6. Run the install-sshd.ps1 from the folder: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c6c9f077-dd8e-42bf-9a79-af1c49663165)
* https://lazyadmin.nl/powershell/run-a-powershell-script/


7. Set the startup to automatic
  - `&sc.exe config sshd start= auto`
  - `&sc.exe config ssh-agent start= auto`
8. Start the OpenSSH Authentication Agent and SSH Server services
   - `&sc.exe start sshd`
   - `&sc.exe start ssh-agent`
9. Open port 22/tcp on the firewall or create custom rule 

This worked!!

### Summary of OpenSSH Install
Two Methods of Solving
* Fix Windows Update to automatic enabled (Error 0x80070422) in services 
* OpenSSH script install

Why does this happen? OpenSSHUtils used to be in features, but now it is moved and depreciated. This is because Windows has a "baked in" SSH client, but this built-in Windows SSH client is not fully compatible with non-Windows systems or distributions. This is not great for Ansible playbooks, which is why we need OpenSSH on networks with different operating systems/distributions. 

***
## Set Powershell to be the Default Shell for SSH

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d8602884-2ccc-4444-8c62-3559c389d4b0)

***
## Ansible and Windows

Edit the inventory file to appear as below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7940ba9d-e9f3-4d4d-8481-1ae8c52f6c8f)

***
Successful win_ping: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/2b1f48be-712e-404f-a071-068c89f1d15b)

***
## Preparing Workstation 

* Add wks01 to the inventory under the windows category
* Open port 22/tcp on wks01 
  - `netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22`
  - `netsh advfirewall firewall add rule name="Open Port 22" dir=out action=allow protocol=TCP localport=22`
* Add the following file to the directory that the ansible commands are being run from: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/60bab74b-db6a-4820-b3e2-3f181b803392)


Follow the [installing SSH Service on Windows](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Deep-Dive-into-Ansible-&-SSH:-Part-2-on-Windows#troubleshooting-openssh-installation) steps from above (including the PowerShell default). 
* If running scripts is [disabled](https://www.oreilly.com/library/view/powershelltm-for-sharepoint/9780133392289/ch02lev1sec10.html), run `Set-ExecutionPolicy unrestricted`


***
## Successful win_ping of wks01-savannah and mgmt01-savannah using ansible: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6097d839-1a50-459a-89b4-048d50898ebf)

***
## Software deployment using win_chocolatey

Construct a new playbook within the roles directory called windows_software.yml. This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role. The list of tasks below will use a module called win_chocolatey which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/805eadbe-7901-4688-bbec-147dc0c054c7)

### Troubleshooting Chocolatey 
I kept getting this error, which did not have a lot of solution documentation online except that it [may be an issue with OpenSSH or reloading the system after installation](https://github.com/chocolatey/chocolatey-ansible/issues/34): 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/be27daad-333b-4535-836a-7a25ab1c2ffe)

I then decided to manually install Chocolatey on the two target machines using [this guide](https://chocolatey.org/install), which was funny because the script worked afterwards despite ansible insisting that it had installed chocolatey. 

***
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
* If an error occurs, delete the old chocolatey installation file and run this command again 
* May need to reboot and re-run installation commands: just follow the instructions of the error messages 
* Check that chocolatey is running by typing `choco` in PowerShell

***

Before running the choclately install script again, I added NotePad++ to the specified applications. YAML file can be found on my [GitHub](https://github.com/savannahc502/SavC-TechJournal-SYS265/blob/main/SYS265/ansible/roles/windows_software.yml). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/8a7a3829-8f69-4058-961f-2a47c0811ff2)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c0be9e97-5f7e-4d35-9bde-fea22ef2ffe5)

***
Screenshot from an ssh session to mgmt01 that displays installed packages 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7c315128-319a-4483-8794-745d57f6fc69)


