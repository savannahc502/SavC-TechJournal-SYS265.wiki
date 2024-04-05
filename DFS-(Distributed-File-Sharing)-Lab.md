# Lab Introduction
Distributed File Sharing increases reliability, redundancy, and flexibility when it comes to sharing files across a network. In this lab, I will be testing Windows OS DFS file services using two Server Core 2019 VMs managed by my existing mgmt01-savannah machine and joined to my existing savannah.local domain. 

***
# Lab Setup 
Network adapter and snapshot reminder 

[Previous Documentation on Server Core 2019 Configurations](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Lab-07%3A-Server-Core-and-File-Services#configuring-the-file-server-with-cli-and-ads-server-manager)
* `sconfig` from command prompt, make updates manual

Two New Machines, Windows Server Core 2019: 
* dfs01-savannah 10.0.5.20
* dfs02-savannah 10.0.5.21

Using the previous documentation above and the `sconfig` from the command prompt, change the IP address, netmask (255.255.255.0), gateway (10.0.5.2), DNS server (10.0.5.5), and hostname. Do not join to the domain until the hostnames are changed (savannah.local with domain admin savannah\Administrator). 
* Joining the domain in this case should automatically add the corresponding forward and reverse lookup zones to the DNS server (accessible through mgmt01-savannah's server manager). Double check this. 


Also a good idea to add a local administrator too each dfs server using `sconfig`
* `net user savannah-loc password /add` can be used from the CLI to create a new user with a password. 
* Note that this poses a security risk since the password will be in plain text in the command history, so it is a good idea to change the password afterwards. 

After testing connectivity and DNS name resolution, add both servers to the Server Manager in mgmto1-savannah
* Server Manager > All Servers > Manage > Add Servers

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/6576d908-679c-4100-9da8-6861c1b17cb9)

***
# Installing File Server Role
Install the file server role on both dfs01-savannah and dfs02-savannah

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/5ea4ff93-5f62-4d4d-a971-71a879bb9208)

Now, using Server Manager on mgmt01-savannah, enter computer management on dfs01-savannah. 

***
## Troubleshooting
![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b3023e8c-18af-4e06-a4e6-3d90bb0f7661)
* Unfortunately, I received this error.
* [Walkthrough](https://www.wintips.org/fix-computer-cannot-be-connected-you-must-enable-com-network-access-in-windows-firewall/#method-2) found to resolve this issue 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9871a215-850f-4750-8b46-61ad0118e09a)
* Enable this 
* On server manager and the dfs boxes, CMD as Administrator run `gpupdate /force`

***
Now, using Server Manager on mgmt01-savannah, enter computer management on dfs01-savannah. Create a new Share named ‘dfs1’ with a folder path of C:\dfs1 which allows Domain Admins full access & others read-only access. ***Take note of the share paths for later***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/311ee660-bd92-4ff8-894d-a0f4b0f27b8f)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/1af5d5a8-8ff6-4fb0-8756-f8f0a5b1551d)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7a2915e2-d86f-4c53-8e69-eca49163a801)

***Repeat this file share creation for dfs02-savannah***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/da1138b7-8869-48ca-8483-f1fecc3aab65)

***
# Testing New File Shares 
With the two separate file shares just created on df01-savannah and dfs02-savannah, the workstation should be able to access these. I will be testing this with my domain administrator account on wks01-savannah and creating a test file in each. 
* Share path one: \\dfs01-savannah.savannah.local\dfs1
  - \\dfs01-savannah\dfs1 will also work
* Share path two: \\dfs02-savannah.savannah.local\dfs2
  - \\dfs02-savannah\dfs2 will also work

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/2333e759-fb65-4d32-96b7-3a1fc7cdf607)

***
# Install DFS

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/fa237163-faca-4169-b9fa-a0d7579c045a)
* Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/856d1198-003b-45eb-8d57-1d803e7ad33b)
* Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/55e71302-adae-492e-acd2-cb4265cca22c)
* Add DFS Replication server role to both DFS1 and DFS2.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c1201995-2499-4dac-a0b4-bbec52acdc5d)
* Open the DFS Management Console under file & storage services on MGMT01.

***
# Configure DFS Namespace

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/702cf3f9-9be8-4b0b-ac18-606c62a80864)

Create a new DFS Namespace on mgmt01-savannah, making it a namespace server. Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace.
* Right Click "Namespace" > New Namesapce... 
* In namespace server, select mgmt01-savannah
* dfsshare as the name in Namespace Name and Settings 
  * Go to edit settings on this page > make sure local path of C:\DFSRoots\dfsshare > change permissions accordingly (in this case all users read and write permissions) 
* Keep domain-based namespace default in Namespace Type 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/4b2d062d-d3f8-4c7a-a548-771c9263d291)

***
# Creating a Folder in a DFS Namespace
To create a new folder in the DFS Namespace savannah.local\dfsshare, right-click on the namespace name and select "New Folder..." 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/feff58c2-1dab-4a03-9aa0-077106cdda93)
* In the folder targets, add the share paths from earlier in the lab (as seen above) 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/8373177b-b53b-4657-a2e5-298b13ab5cf5)
* Say yes to this pop-up so the folders synchronize. This will prompt a pop-up to Replicate Folder for DFS Replication, as shown below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/95de7981-da4c-4ccc-a8e6-853a5461fa81)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c5a159ab-f4b2-4f4c-af28-7fd1440d0477)

***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/ce941ad6-7d1d-48e5-8578-e3632b08a85c)
* ***Pay attention to the primary member section***

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/25ef19a1-f388-4cc5-8ea3-dc64637ca4dc)
* Select "Full Mesh" topology 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/21e6b03f-9eab-4410-98a1-b063cf40eb15)

***
# Checking Access to DFS Namespace Folder 
wks01-savannah should be able to access this new folder and the test file now in three ways: dfs01-savannah's share, dfs01-savannah's share, and via the new SYS265 DFS share:

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/fa1d45e3-5a70-4168-840f-bddeefd3e09d)

💣***Hey, what happened to dfs2.txt on dfs2?!***

## Writing to the share

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a5228815-878d-452a-863c-5a76e6e99cb2)

***
# Breaking Things Time Woot Woot

Disable the network adapter in dfs01-savannah. Then on WKS01, attempt to access the same 3 shares: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/79f8fc5d-e68d-449f-b639-dcc520fb7025)

## Reflection 
After disabling the network adapter on dfs01-savannah, why is dfs01-savannah's local share is down and dfs02-savannah's share & the DFS share are online? 
* The point of setting up two file-share servers was to create distributed file-sharing redundancy. When one file server goes down, the other can still service the network. When we initialized the Folder in the DFS Namespace containing both shares on the two dfs machines, I selected yes to creating a replication group. This means that folders replicate each other's content onto each share when a file is created. So, when dfs01-savannah went down, dfs02-savannah was still able to service the SYS265 share. 

When the dfs share is initially assessed, why is it that only one of your test files appears (dfs2.txt is gone)?
* When we initialized the Folder in the DFS Namespace containing both shares on the two dfs machines, I selected yes to creating a replication group and set the primary member as dfs01-savannah. The description on that configuration page stated "select the server that contains the content you want to replicate to other folder targets. This server is known as the primary member." Since the df2.txt file was on the dfs02-savannah share, it was overridden by the replication of the contents in the df01-savannah share. This allowed for easy syncing, but may not be great in a scenario where one is trying to merge many documents from two different shares into one. 

***
# More Testing 
* With dfs01-savannah still down, add a file to \\dfs2\dfs2 called dfs2-test2.txt
* Re-run the ls test above on both \\dfs2\dfs2 and on \\yourname.local\dfsshare\sys265
* Reconnect dfs01-savannah and do the ls test on \\dfs1\dfs1

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/1567dbf5-7d5f-4696-a0f2-cde68e599638)
