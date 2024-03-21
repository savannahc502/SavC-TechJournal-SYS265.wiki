# Lab Overview
AD (Active Directory) Group Policy & SW (Software) Deployment 
* Lab Objectives: 
  - Setup a GPO (Group Policy Object)
  - Deploy Application

Active Directory Group Policies is a form of access control that impacts both users and computer objects. During the boot of a computer, the policies are read and applied. Upon user login, specific user policies are applied. 
* Computer policies determine system behavior and settings that apply to all users who log into the device
* User policies are specific to each account 

I explored GPOs in several previous SYS-255 assignments, specifically: 
* [SYS 255 ADDS and Group Policy Assignment](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-ADDS-and-Group-Policy-Assignment)
* [Week 5: ADDS and Group Policy](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-5%3A-ADDS-and-Group-Policy)

GPOs are applied first locally (node location) and then domain wise (GPOs, OU GPOs).
* The Organizational Unit (OU) of a Windows AD allows the domain controller to structure policies in a hierarchical way that is easier to visualize and manage. It is a tool for the administrative organization of computer policies, group user policies, and permissions for all users and devices in the domain.


This lab expands on previous SYS-255 knowledge by introducing the creation of GPOs and OUs via PowerShell Commands and deploying software utilizing Group Policies. 

***
# AD GPO Lab Procedure 

## Prepare an OU, user & workstation

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7e9f0717-28f9-4beb-bc71-47905b50aade) Set the AD stage to deploy a software package with the "Test OU" folder. Additionally, move the savannah.ciak user and wks01-savannah to that new OU: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/309b8a0a-cd41-480a-a0c3-a758384a1be9)
* Straightforward creation of a new OU (no policies created yet) 
> For easier deletion, uncheck the "protection from accidental deletion" choice when creating the new OU folder

***
We will now utilize this new OU to test out PowerShell commands for creating OU, moving users and computers from one folder to another, and deleting an OU. The commands had to be researched and were not provided in the lab. 
* In this test, I will use PowerShell on AD01 via MGMT01 to create a Software Deploy OU, move wks01-savannah and savannah.ciak into the OU, and then delete the Test OU. 
> To open PowerShell on a managed server, right-click on the server name in server manager and choose the PowerShell option. 

```
New-ADOrganizationalUnit -Name 'Insert OU Name' -ProtectedFromAccidentalDeletion $FALSE
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/470f7011-7e42-4148-ba1b-90ef119fea12)

***

### Scripting Practice: 

[ou_add_delete.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS265/blob/main/SYS265/mgmt01/ou_add_delete.ps1)
* This PowerShell script allows the user to move a computer or user objects to another OU, add an OU, or delete an OU

***

### Resources for PowerShell Commands: 
* [Stack Overflow AD OU Deletion](https://stackoverflow.com/questions/23446858/in-powershell-remove-adorganizationalunit-access-is-denied-how-do-i-get-ac)
* [Microsoft Official Documentation for AD PowerShell Commands](https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps)
  - Super helpful! 

***
## Deploying Software via GPO