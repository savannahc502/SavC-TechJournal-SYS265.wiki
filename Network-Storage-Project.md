# PLEX Media Server with MooseFS
SYS-265, Champlain College Network Storage Project completed by Savannah Ciak, Lily Pouliot, and James Nicholls. 

[Original Page Published on @JNicholls2026 Page](https://github.com/JNicholls2026/SYS-265-PLEX-Media-Server-with-MooseFS/wiki)

***
# Introduction
MooseFS is an open-source, Linux-supported distributed file-sharing system that provides redundancy and file replication. When one file server fails, the other should be able to take over. 

MooseFS environments have four components: 
* Master Controllers: The server(s) that monitors the rest of the nodes in the environment. Has a web GUI. 
* Chunks: The servers that store files and replicate between each other.
* Metalogger: Backups data from the master controller, including logs. 
* Clients: Servers that have a directory mounted to the chunks and can access the files on the chunks

Plex Media Storage is a service with a web GUI that allows a user to access a library of films and TV, and upload their own videos to distribute across their network. 
* We made nmon02-savannah a client of our MooseFS cluster with a mounted directory /mnt/mfs. 
* The nmon02-savannah server was installed with Plex and then accessed on a browser via 10.0.5.13:32400. Then, we attached one of our personal Plex library’s storage to the mounted directory. 

Whenever we upload a file to that Plex library, it would be replicated across the chunk servers and and accessible by any MooseFS client in our cluster that was configured with the mounted directory. 

***
# Project Components

## [[Slide Deck Overview]]
Presentation screenshots from the demonstration video we created. 

## [[Configuration]]
Complete documentation of how we built the MooseFS environment in VCenter and setup Plex Media's Storage to utilize the distributed file sharing system. 

## [[Troubleshooting]]
Problems we ran into during the course of this project. We originally wanted to implement the service Puppet with OpenAFS, but decided to switch courses. We also had to troubleshoot an issue with the MooseFS master controller's ability to detect the disks on the chunk servers. 

## [[Pros and Cons]]
Post-project reflections and conclusion.

## [[Personal Reflection By Savannah]]

My personal thoughts on this project and what I learned. 

## References
* https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/ 
  - Main guide reference for MooseFS installation 
* https://moosefs.com/download/
  - Current moosefs downloads page
* https://github.com/moosefs/moosefs/issues/93
  - Troubleshooting 
* https://moosefs.com/Content/Downloads/moosefs-3-0-users-manual.pdf
  - Official MooseFS User Manual
* https://support.plex.tv/articles/200288586-installation/
  - Plex Installation
* https://www.plex.tv/media-server-downloads/?cat=computer&plat=windows
  - Plex Downloads
