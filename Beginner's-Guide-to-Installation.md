##Introduction
This tutorial is part of a Beginner's Guide series that will walk a new user through the process of installing and running a small demonstration data set for review/evaluation purposes. The simplest path to installing the sGMS is on a fresh Ubuntu (Precise) box. Minimum system requirements and additional installation options can be found here: https://github.com/genome/gms/wiki/Install. 

##Installing Ubuntu
First, obtain an installation image for Ubuntu 12.04.3 LTS (PRECISE) from:
http://releases.ubuntu.com/precise/

* For 64-bit processor (recommended) use:
http://releases.ubuntu.com/precise/ubuntu-12.04.3-desktop-amd64.iso
* For 32-bit processor use:
http://releases.ubuntu.com/precise/ubuntu-12.04.3-desktop-i386.iso

You will need to burn this image to a disk or copy to a usb device. You may need to configure your computer BIOS to allow booting from disk/usb.

A good graphical guide for installing ubuntu exists here:
https://help.ubuntu.com/community/GraphicalInstall

A graphical guide for setting up your own partitions (as we will be doing) can be found here:
http://askubuntu.com/questions/343268/how-to-use-manual-partitioning-during-installation

###Pre-installation options:
You will be given the following options by the Ubuntu installer:

1. Download updates while installing - this is optional
2. Install third-party software - this is optional
3. Installation type - choose "Something else" (see "Setting up partitions")

###Setting up partitions
If installing for first time, choose 'New Partition Table'. Otherwise change/edit/format as needed.
A recommended set up might be configured as follows:
* sda - three partitions:
    * sda1 - use as EFI boot (200MB)
    * sda2 - use as swap (64000MB)
    * sda3 - use as ext4; set mount point to "/"; choose this partition to install ubuntu; choose format option
* sdb - single partition: 
    * sdb1 - use as ext4; set mount point to "/tmp"; choose format option
* sdc - single partition:
    * sdc1 - use as ext4; set mount point to "/opt/gms"; choose format option UNLESS you are reinstalling GMS and do not wish to re-download
* Device for boot loader installation - choose sda

###Additional installation options

1. Set name, computer name, username, and password as desired (take note of your password!)
2. Do not encrypt home folder.

###First Ubuntu login
If the installation above succeeds you will be prompted to eject the installation media and reboot your system. You should end up at an Ubuntu linux login screen. Login using the username and password you chose above.

Before installing the GMS we will install a few missing/recommended packages
* git - The source code management system that we will use to download the GMS installer code
* make - The make utility will be used for the actual installation of all necessary packages for GMS
* ssh - Installing ssh will allow you to access this computer remotely (optional)
* vim - A useful text editor (optional)
* byobu - A useful utility to allow remote connection to terminal sessions (optional)

All of the above can be installed with the following single command (enter password if prompted)

```sudo apt-get install git ssh make vim byobu```

###Downloading the GMS installer
First, we will download the GMS installer. For non-development users do the following:

```git clone https://github.com/genome/gms.git```

If you wish to be able to commit to the GMS installer repo you will need to be given proper permissions and do the following:
* Login to github.com, go to 'profile' -> 'SSH keys' -> 'Add SSH key'.
* Follow instructions at: https://help.github.com/articles/generating-ssh-keys
* Clone the git repo as follows:

```git clone git@github.com:genome/gms.git```

###Installing the GMS
First, start a byobu session. This will allow you to reattach to this session later if necessary. Then enter the new gms git repo and run the Makefile to install.
```
byobu
cd gms
make
```

If you are planning to run the small test datasets and physical resources are limited (e.g., only 8 cpus and 64gb ram:

1. Set 'WF_LOW_RESOURCES=1' and GENOME_USER_EMAIL in /etc/genome.conf
2. Set MXJ value for 'default' host to a larger number (e.g., to 48) instead of '!' in /opt/openlava-2.2/etc/lsb.hosts
3. Set $job->resource->mem_request (e.g. to total_mem/48) in /Workflow/Dispatcher/Lsf.pm

After make finishes successfully, and you have made the changes above, reboot or send reboot signal (if working remotely):

```sudo reboot```
