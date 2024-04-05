# The First Attempts of the Project

## Preliminary OpenAFS Links: 
* https://bobcares.com/blog/openafs-with-ubuntu-installation-howto/ 
* https://www.openafs.org/
* https://wiki.linux.njit.edu/index.php/Installing_an_OpenAFS_Client_on_Ubuntu 
* https://github.com/openafs-contrib/ansible-openafs 
* https://docs.openafs.org/index.html 
* https://wiki.openafs.org/ 

### First attempts in running [OpenAFS with Ubuntu](https://bobcares.com/blog/openafs-with-ubuntu-installation-howto/)

```
sudo apt update

sudo apt upgrade 

sudo systemctl reboot 

sudo apt-get install openafs-dbserver openafs-fileserver openafs-client
```

![image](https://github.com/JNicholls2026/SYS-265-Puppet-Automation-with-OpenAFS/assets/113251856/9aa16e4a-0a00-4c34-a87a-17a08b1ab5a2)

We realized early on that this would not work for us, as we didn’t want to include Kerberos, which is a protocol for authenticating service requests between hosts in an untrusted network, which is too much work when trying to balance two more services. There are also issues with Kerberos regarding configuration, clock skew (when the same clock signal arrives at different components at different times from delay), any network issues, or password changes. 
***

## Preliminary Puppet Notes: 
* https://www.puppet.com/docs/puppet/7/install_puppet.html 
* https://www.puppet.com/docs/puppet/7/file_serving
* https://forge.puppet.com/modules/vholer/openafs/readme 
* https://github.com/ncsa/puppet-openafs > Puppet Module to install and configure OpenAFS  
* [Puppet Overview](https://www.puppet.com/docs/puppet/8/puppet_overview.html_gl=1*sy5ohg*_ga*MTAxMjM2MjI5MS4xNzExOTAzNjE0*_ga_7PSYLBBJPT*MTcxMTkwMzYxMy4xLjEuMTcxMTkwMzYzMC40My4wLjA.)

### Ideas for defining a Puppet manifest for installing OpenAFS to manage configurations 
```
# Install OpenAFS package
package { 'openafs-client':
  ensure => installed,
}

# Manage afs.conf configuration file
file { '/etc/openafs/afs.conf':
  ensure  => present,
  content => template('module/afs.conf.erb'),
  notify  => Service['openafs-client'],
}

# Start the OpenAFS client service
service { 'openafs-client':
  ensure => running,
  enable => true,
  require => Package['openafs-client'],
}
```

Documentation was sparse on the subject, and thus we decided to scrap it when we moved onto MooseFS. 

***

# Errors Found During the MooseFS Project

## Curl Link Error
* MooseFS: [MooseFS: Build and Installation Guide – Burnham Forensics](https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/) 
* Had to change the link that we were curling from since we got an error stating “file contains no section headers.” Got a new link to Curl from the CentOS section of [Download current version of MooseFS](https://moosefs.com/download/) 
* Additionally, must edit the /etc/hosts file to list mfsmaster as a service on our controller machine (learned this from web and app security class)

## Chunk Server Errors in GUI
This error was found on the MooseFS website using 10.0.5.200 in the Disk section, instead of showing the two registered Chunk Servers 
```
Traceback (most recent call last):
  File "/usr/share/mfscgi/mfs.cgi", line 4623, in 
    conn = MFSConn(hostip,port)
  File "/usr/share/mfscgi/mfs.cgi", line 1427, in __init__
    self.connect()
  File "/usr/share/mfscgi/mfs.cgi", line 1450, in connect
    self.socket.connect((self.host,self.port))
  File "/usr/lib64/python2.7/socket.py", line 224, in meth
    return getattr(self._sock,name)(*args)
error: [Errno 113] No route to host
```

### Attempted Resources to Troubleshoot
* https://github.com/moosefs/moosefs/issues/93 (HDD list not showing in cgi server web interface) 
* https://moosefs.com/Content/Downloads/moosefs-3-0-users-manual.pdf  (User Manual)
* https://www.linuxtrainingacademy.com/ports/ (Important Ports)

### Resolution:
Configure the firewall set-up before mounting the chunk servers to the controller/master server. Stick with the steps and do not skip ahead or else the Controller will be confused and unable to locate the chunk servers. 