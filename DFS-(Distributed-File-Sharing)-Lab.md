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

Using the previous documentation above and the `sconfig` from the command prompt, change the IP address, netmask (255.255.255.0), gateway (10.0.5.2), DNS server (10.0.5.5), and hostname. Do not join to the domain until the hostnames are changed (savannah.local with domain admin savannah\Administrator). Additionally, add the corresponding forward and reverse lookup zones to the DNS server (accessible through mgmt01-savannah's server manager). 
* Also a good idea to add a local administrator too each dfs server using `sconfig`

After testing connectivity and DNS name resolution, add both servers to the Server Manager in mgmto1-savannah
* Server Manager > All Servers > Manage > Add Servers

***
# Installing File Server Role 


