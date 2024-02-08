# Lab Scope
This lab requires the completion of the [SNMP Setup](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab%3A-SNMP-Setup-for-Network-Management) Lab since OpenNMS collects data from the SNMP protocol. 

The goal of this project was to monitor a CentOS-7 VM and 2019 Windows Server VM through another CentOS machine configured with an open-source Network Monitoring software. My group decided to implement OpenNMS. OpenNMS is an incredibly powerful and versatile open-source network monitoring system that provides an extensive range of monitoring capabilities. We found the source linked on [Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_network_monitoring_systems). [OpenNMS Horizon](https://www.opennms.com/horizon/) is the community open-source version that we used in this document.

This project required self-guidance and extensive research as only the constraints and deliverables of the assignment were provided (instructions for implementation were absent). 

Co-Contributors: Ainsley Smith and Lily Pouliot 
***
# Pre-Requisites 
* Make sure that all VMs are happy and there are no errors
* AD is working and DNS names are resolving
* SNMP Services are installed on and happy 
  * If needed, add SNMP service in nmon01 along with SNMP Tools
  * Test with SNMP traps sent from nmon01 to the VMs you want to monitor
* Banished any negative thoughts before starting the lab (they will come back, don’t worry)
* Firewall restrictions for ICMPv4 are not blocking inbound traffic on Windows VMs
  * Can troubleshoot this with pings (ICMP packets) and Wireshark traffic analysis 

***
# Installation and Configuration
Run the following commands on your CentOS/7 server to install PostgreSQL12. 
* PostgreSQL must be installed because CentOS/7 does not come with a modern-enough version of PostgreSQL that is compatible with OpenNMS

```
sudo yum -y install https://download.postgresql.org/pub/repos/yum/reporpms/EL-7-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo yum -y install postgresql12-server postgresql12
sudo /usr/pgsql-12/bin/postgresql-12-setup initdb
sudo systemctl enable --now postgresql-12
sudo -i -u postgres createuser -P opennms
```
* There will be a prompt to create a password for the user “opennms,” make sure to keep note of this. 

***
```
sudo -i -u postgres createdb -O opennms opennms
sudo -i -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'silly';"
```
* Here you are creating a password for the postgres user, which is a sudo user for this SQL. This example choose _silly_. 

***
```
sudo vi /var/lib/pgsql/12/data/pg_hba.conf
```
* Here you are calling upon the text editor vi to change a configuration file that is essential to PostgresSQL12. Make sure to change the appropriate lines as pictured below in the Local Network section.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/cd714adf-4b0a-460d-8af4-de08aefbf487)

***
```
sudo systemctl reload postgresql-12
``` 
***
Now we are going to install OpenNMS and its dependencies (some commands require sudo even if it is not specified, depending on if you’re acting as root or a privileged user): 

```
yum -y install https://yum.opennms.org/repofiles/opennms-repo-stable-rhel7.noarch.rpm
rpm --import https://yum.opennms.org/OPENNMS-GPG-KEY
yum -y install opennms
sudo yum -y install epel-release
sudo yum -y install R-core
sudo yum -y install yum-utils
sudo yum-config-manager --disable opennms-repo-stable-*
sudo -u opennms vi /opt/opennms/etc/opennms-datasources.xml
```
* When editing this file, change the corresponding credential passwords/usernames to that which you created earlier. 

***
```
sudo /opt/opennms/bin/runjava -s
sudo /opt/opennms/bin/install -dis
sudo systemctl enable --now opennms
```
***

Now we need to make some Firewall changes: 
```
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --permanent --add-port=8980/tcp
sudo firewall-cmd --permanent --add-port=162/udp
sudo firewall-cmd --permanent --add-port=10162/udp
sudo firewall-cmd --permanent --add-forward-port=port=162:proto=udp:toport=10162
sudo systemctl reload firewalld
```

***
Test Navigating to your OpenNMS browser GUI with: http://SERVER_IP:8980/opennms
* The default username/password will be admin/admin
* The resulting dashboard should be similar to the one below
![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a86c597b-d266-4194-85ab-9f9a43e52aa3)

***
# Testing SNMP Traps with OpenNMS
To test connectivity with SNMP Traps and OpenNMS: 
* SSH into nmon01-yourname and run: 
  * snmptrap -v 2c -c (community string) 10.0.5.11 ‘’st 1.3.6.1.4.1.2021.991.17 .1.3.6.1.2.1.1.6.0 s "Milky Way"
    * Assumes you already have done the SNMP networking lab
* “Your configuration works as expected when you see an SNMP trap event in the web UI.
   * Log in to the web UI.
   * Click Status → Events → All events.
   * Verify you received a uei.opennms.org/generic/traps/EnterpriseDefault event from your test host” (OpenNMS). 

***
# Configuring the Nodes in OpenNMS
Now we have to configure the nodes on OpenNMS so that our computers are being monitored. You can do this by individually adding each node on your network or providing an IP address range. In our demonstration, we added the nodes individually. 
* First, we need to set up our provision. Go to this symbol to configure the OpenNMS settings: ![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/9ff77aa5-c219-48c2-9062-88103e60d6a6)
* Click on “Provision Requistions.” On the Requistions page, click on “Add Requisition.” Name your requisition yourname.local (this is for consistency sake). 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/7f105a94-11e6-4e1b-93c0-b8165cac07df)

Now you can add nodes by going to the search bar and typing “Quick Add Node” Fill out the information for one of your machines that you would like to monitor. The page you are editing should look like the image below. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/3971c014-57e5-4615-8b4b-eab6bc3bc56f)


In our use case, we added two machines to our nodes list: mgmt01-savannah (Windows) and web01-savannah (Linux). If you go back to Info > Nodes, you should see a list of your nodes similar to below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/60814326-7563-4b18-99be-a1a86d4d8c0f)

***
# Testing OpenNMS Alerts: Hosts Go Down
OpenNMS, by default, will detect when one of the nodes that it is monitoring goes down. It determines this based on power levels from SNMP data and/or the inability of the OpenNMS server to ping (ICMP) the nodes. However, OpenNMS will need to be configured to send notifications to your dashboard. 
* Go to this symbol to configure the OpenNMS settings: ![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f168e54c-4a53-43ca-96f7-84465adf123b)
* Under Event Management, turn on Notification Status, as pictured below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/a5583c20-3b14-44c2-ab2b-894df04db704)
* Click on update 
* Then, go to Configure Notifications in the same section of settings > Configure Event Notifications. 
  * Make sure High Threshold and nodeDown are turned on. 

***
Now, you are ready to test your notifications. Turn off your test machines (in our case, web01-savannah and mgmt01-savannah). Your notifications should appear within a few minutes. Attempt reloading the page if you do not see a notification. Make sure the notification bell on your dashboard is green. If all works well, you should have similar results to below. Otherwise, you may have to troubleshoot further. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/b729f748-eefe-4426-b077-55ac6326ec24)

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/63397ebc-da24-46c5-ac23-fdc1bc132570)

***
# Testing OpenNMS Alerts: Hard Drive Threshold
OpenNMS Horizon has historically had issues with monitoring hard drive thresholds. However, with the recent update, the issues have seemingly been resolved. 
* Go to this symbol to configure the OpenNMS settings: ![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f168e54c-4a53-43ca-96f7-84465adf123b)
  * Event Management > Performance Measurement > Configure Thresholds
    * This is where the thresholds for notifications live on OpenNMS, drawn from different paths of SNMP Data. The hard drive data lives in storage. 
* Click on Edit for hrstorage

OpenNMS will have a threshold monitoring disk space for above 90% in two consecutive intervals. For testing purposes, you can click on Create New Expression-based Threshold and imitate the default threshold with your own specifications. 

In the picture below, the default threshold is highlighted. The red box is the custom threshold we made for when the disk usage is above 2% at any given time. 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/ea3fce01-c9ea-4b4c-9a12-a134d6ce24f7)

***
If all goes well, when your disk space threshold is reached, you will receive a similar notification to the one below: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/68138eb1-988a-4154-adf7-95d21d1a7b05)
***

# Works Referenced, MLA Format

Works Referenced
Anonymous. “Compare Opennms VS Zabbix 2024.” Capterra, www.capterra.com/network-monitoring-software/compare/176635-135902/OpenNMS-vs-Zabbix-Monitoring-Solution. Accessed 2 Feb. 2024. 

Anonymous. “Configuring Opennms Thresholds and Notifications in the Web UI.” YouTube, YouTube, 15 Aug. 2009, www.youtube.com/watch?v=pN2Qs7Ow9eY.

Anonymous. “Juniper Networks.” Using HOST Resources SNMP MIB Objects to Poll NSM Appliance for Monitoring Its Resources, 24 June 2014, supportportal.juniper.net/s/article/Using-HOST-Resources-SNMP-MIB-objects-to-poll-NSM-appliance-for-monitoring-its-resources?language=en_US. 

Anonymous. “OpenNMS.” Alarm Notes, 2022, docs.opennms.com/horizon/30/operation/alarms/alarm-notes.html#ga-alarm-notes-ui.

Anonymous. “OpenNMS.” Configuration Tester, 2022, docs.opennms.com/horizon/30/operation/admin/config-tester.html.

Anonymous. “OpenNMS.” Configure Alarms, 2022, docs.opennms.com/horizon/30/operation/alarms/configuring-alarms.html.

Anonymous. “OpenNMS.” Create a Threshold Group, 2022, docs.opennms.com/meridian/2023/operation/deep-dive/thresholds/thresh-group.html.

Anonymous. “OpenNMS.” Diskusagemonitor, 2022, docs.opennms.com/horizon/30/reference/service-assurance/monitors/DiskUsageMonitor.html.

Anonymous. “OpenNMS.” Google Search, Google, www.google.com/search?q=OpenNMS%2Bhow%2Bto%2Btest%2Bif%2Bit%2Bis%2Bworking&sca_esv=4794ee3134a61051&ei=zNi6ZdqIDIfaptQPxqGywAg&ved=0ahUKEwjansf05IiEAxUHrYkEHcaQDIgQ4dUDCBA&uact=5&oq=OpenNMS%2Bhow%2Bto%2Btest%2Bif%2Bit%2Bis%2Bworking&gs_lp=Egxnd3Mtd2l6LXNlcnAiJE9wZW5OTVMgaG93IHRvIHRlc3QgaWYgaXQgaXMgd29ya2luZzIIEAAYgAQYogQyCBAAGIAEGKIEMggQABiJBRiiBEiYD1DmA1iYDHABeAGQAQCYAWugAdUCqgEDMy4xuAEDyAEA-AEBwgIKEAAYRxjWBBiwA-IDBBgAIEGIBgGQBgg&sclient=gws-wiz-serp. Accessed 2 Feb. 2024. 

Anonymous. “OpenNMS.” Hardware Inventory, 2022, docs.opennms.com/horizon/30/reference/provisioning/adapters/hardware-inventory.html.

Anonymous. “OpenNMS.” Nodes, 2022, docs.opennms.com/horizon/30/development/rest/nodes.html#nodes-rest.

Anonymous. “OpenNMS.” Step 5: Set up A Threshold, 2022, docs.opennms.com/meridian/2023/operation/quick-start/thresholding.html.

Anonymous. “OpenNMS.” Why Doesn’t This Work?, 2022, portal.opennms.com/docs/opennms-cloud/cloud/troubleshooting.html.

Anonymous. “Understand Network Monitoring: Opennms Group.” The OpenNMS Group, Inc., 17 Oct. 2023, www.opennms.com/solutions/network-monitoring/#:~:text=Benefits%20of%20Using%20OpenNMS%20for%20Network%20Monitoring&text=Customizability%3A%20OpenNMS%20is%20highly%20customizable,detect%20and%20resolve%20issues%20proactively.

Anandk. “Best Way or Ways to Test Opennms Alerts?” OpenNMS Community, 19 Mar. 2020, opennms.discourse.group/t/best-way-or-ways-to-test-opennms-alerts/1106.

Balog, Starts. “OpenNMS 101 - Module 4-1: Notifications.” YouTube, YouTube, 20 Jan. 2017, www.youtube.com/watch?v=atK-zYYEzd0. 

Dashaffe, Dave, et al. “OpenNMS Is Not Starting.” OpenNMS Community, 23 Mar. 2019, opennms.discourse.group/t/opennms-is-not-starting/295/22. 

L., Alan. “OpenNMS 2024 Pricing, Features, Reviews & Alternatives | Getapp.” OpenNMS Reviews, www.getapp.com/it-management-software/a/opennms/. Accessed 2 Feb. 2024.

Kili, Aaron. “How to Add Hosts in OpenNMS Monitoring Server.” TecMint, 24 June 2019,    www.tecmint.com/add-hosts-in-opennms-monitoring/.

Kili, Aaron. “Install OpenNMS Network Monitoring Tool in CentOS/RHEL 7.” TecMint, 24 June 2019, www.tecmint.com/install-opennms-network-monitoring-in-centos-rhel/.

OpenNMS. “Administrators Guide.” OpenNMS, meridian.opennms.com/docs/2019/latest/guide-admin/. Accessed 2 Feb. 2024.

OpenNMS. “Build from Source.” GitHub, github.com/OpenNMS/opennms/blob/develop/docs/modules/development/pages/build-from-source.adoc. Accessed 2 Feb. 2024.

OpenNMS. “Event Troubleshooting.” OpenNMS, docs.opennms.com/horizon/32/operation/deep-dive/events/event-debugging.html. Accessed 2 Feb. 2024.

OpenNMS. “Getting Started.” OpenNMS, docs.opennms.com/horizon/30/operation/provisioning/getting-started.html. Accessed 2 Feb. 2024.

OpenNMS. “Initalize.Core.Adoc.” GitHub, github.com/OpenNMS/opennms/blob/develop/docs/modules/deployment/pages/core/centos-rhel/initialize-core.adoc. Accessed 2 Feb. 2024.

OpenNMS. “Installation and Configuration.” GitHub, github.com/OpenNMS/opennms/blob/develop/docs/modules/deployment/pages/core/getting-started.adoc. Accessed 2 Feb. 2024.

OpenNMS. “Installation and Configuration.” Installation and Configuration, The OpenNMS Group, Inc, 2022, docs.opennms.com/horizon/30/deployment/core/getting-started.html.

OpenNMS. “Installation Guide.” OpenNMS Horizon, vault.opennms.com/docs/opennms/branches/foundation-2021/guide-install/guide-install.html#gi-set-up-opennms. Accessed 2 Feb. 2024.

OpenNMS. “Postgresql.Adoc.” GitHub, 2022, github.com/OpenNMS/opennms/blob/develop/docs/modules/deployment/pages/core/centos-rhel7/postgresql.adoc.

OpenNMS. “Release Opennms Horizon 32.0.6 (Breakcore) · Opennms/Opennms.” GitHub, 2024, github.com/OpenNMS/opennms/releases/tag/opennms-32.0.6-1.

OpenNMS. “Step 3: Provision Inventory.” OpenNMS, docs.opennms.com/meridian/2023/operation/quick-start/inventory.html. Accessed 2 Feb. 2024.

OpenNMS. “Topics Tagged Troubleshooting.” OpenNMS Community, opennms.discourse.group/tag/troubleshooting. Accessed 2 Feb. 2024.

Shaw, Amit. “The Top 3 Advantages and Disadvantages to Opennms.” iTechCode, 11 Feb. 2018, www.itechcode.com/2018/02/11/top-3-advantages-disadvantages-opennms/. 

Sdcandy, indigo. “Not Getting SNMP Data in Opennms.” OpenNMS Community, 2 June 2020, opennms.discourse.group/t/not-getting-snmp-data-in-opennms/1250/4. 

Trommer, Ronny, et al. “Opennms-Forge/Opennms-Install: Basic Install Script for Default Linux Systems.” GitHub, github.com/opennms-forge/opennms-install. Accessed 2 Feb. 2024. 



