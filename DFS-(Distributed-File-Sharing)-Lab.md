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

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b3023e8c-18af-4e06-a4e6-3d90bb0f7661)
* Unfortuenly, I recevied this error
