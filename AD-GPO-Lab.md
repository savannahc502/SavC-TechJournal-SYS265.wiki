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

"One popular GPO feature is deploying software across an AD domain. On MGMT01, download the current Putty x64-bit Windows Installer Package. Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and
computers (via GPO) can access & install it shortly." 

***
[SYS-255 Lab with File Share](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-7:-Server-Core-and-File-Services#create-a-new-share-on-fs01-using-server-manager) Important Notes: 
* "An extremely common issue you’ll encounter in MS Window environments are the differences between Local Permissions vs. Share Permissions:"
* "Local Permissions (also called NTFS Permissions): Permissions that are applied only Locally (and not Remotely) on the OS, and affects both Local (i.e. via keyboard) and Remote (i.e. via network) account access." "Share Permissions: Permissions that are applied only Remotely (and not Locally) to the OS, and affects only Remote (i.e. via network shares) account access."
* "If both Shared & Local Permissions are set, then MOST RESTRICTIVE PERMISSION WINS. #LeastPriledgeRules. Decent [summary](https://blog.netwrix.com/2018/05/03/differences-between-share-and-ntfs-permissions/) here."

***
### Creating a Share on MGMT01

First, fix the features on MGMT01: 
* Server Manager > All servers > Right Click MGMT > Add Roles and Features 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/eec8e212-2462-47d9-96c7-9b8221298701)
* Select the roles above and finish the installation 
* This will allow me to select mgmt01-savannah as a share location

***
Server Manager > File and Storage Services > Shares > Right Click > New Share > Choose the SMB Quick Share Option > Choose the MGMT server  

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/278d5c6c-30c4-4fa9-9d43-41ee06ef4466)
* Make note of the file share path! 

***
* Copy the putty install msi file 
* Right click the new share and select "open share" 
* Paste the file into the share! 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/88d814be-cdc1-4566-9fdc-17e06933fced)

***
Demonstrating access to the Software Share on wks01-savannah with a regular named user account:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d3da63f9-ea76-40be-bb56-50ae20d0eac3)

***
### GPO Creation
* First, add the "Group Policy Management" feature on mgmt01-savannah with server manager. 
* With the new feature on mgmt01-savannah, create a new GPO named ‘Deploy SW’ within the Software Deploy OU.
  - Forest > savannah.local > Click on Software Deploy > Create a GPO on this domain > Name it "Deploy SW"

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9d6b7d57-c8d0-48fc-be52-0034b0b5cc49)

***
* Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.
  - Right click on "Deploy SW" > Edit 
  - Click through the drop downs of Computer Configuration > Policies > Software Settings > Right click Software installation > New > Package > Navigate to the file share path > Select the PuTTY msi file

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/1c4f553d-60c3-4aa2-94c1-467ac01dc69e)

*** 
### Event Logs

With the new GPO setting, run `gpupdate /force` on WKS01, and then allow the restart when prompted. Log on WKS01 under your regular named account and the new GPO should have installed Putty.

To prove that the update went through via a GPO SW Deployment, I can examine log events. 
* Event Viewer > Windows logs > System > Filter Current Log. In this filter: Event level = Information, Event Sources = Application Management Group Policy

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/cea91ebb-b45d-4f64-b2e1-82a48b76b8df)
* This search filter yielded three logs for this SW Deploymeny: assignment, install, and completion. Since I wanted to only see the install log, I edited the filter after to include the event ID I found for “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01, which was `302`

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6b08b6a3-59ab-458a-8a14-d905d8efe4df)

*** 
The same log information can be displayed via PowerShell on wks01-savannah using the event ID of `302`: 
```
Get-EventLog -LogName System -InstanceID 302
```

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/d55639ea-3a69-4180-bc7f-0d90cca744cd)
