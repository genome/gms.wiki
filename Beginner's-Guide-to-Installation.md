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

A good graphical guide for installing ubuntu exist here:
https://help.ubuntu.com/community/GraphicalInstall

A graphical guide for setting up your own partitions (as we will be doing) can be found here:
http://askubuntu.com/questions/343268/how-to-use-manual-partitioning-during-installation

###Pre-installation options:
You will be given the following options by the Ubuntu installer

1. Download updates while installing - this is optional
2. Install third-party software - this is optional
3. Installation type - choose "Something else" (see "Setting up partitions")

###Setting up partitions
If installing for first time, create 'New Partition Table'. Otherwise change/edit/format as needed.
A recommended set up might be configured as follows:
* sda - three partitions:
    * sda1 - use as EFI boot (200MB)
    * sda2 - use as swap (64GB)
    * sda3 - use as ext4; set mount point to "/"; choose this partition to install ubuntu; format
* sdb - single partition: sdb1 ext4 /tmp [format]
* sdc - single partition: sdc1 ext4 /opt/gms [do not format if reinstalling to avoid re-download of data]
* sda = Device for boot loader installation

Set name, computer name, username, and password. 
Do not encrypt home folder.

Installed git, ssh, make, etc:
sudo apt-get install git ssh make vim byobu



In order to clone and be able to commit to GMS repo:
Login to github.com, go to profile, SSH keys, Add SSH key.
Follow instructions at: https://help.github.com/articles/generating-ssh-keys

Clone git repo:
git clone git@github.com:genome/gms.git

Install system:
byobu
cd gms
make

If planning to run the small test datasets and physical resources are limited (e.g., only 8 cpus and 64gb ram:
1) Set 'WF_LOW_RESOURCES=1' and GENOME_USER_EMAIL in /etc/genome.conf
2) Set MXJ value for 'default' host to a larger number (e.g., to 48) instead of '!' in /opt/openlava-2.2/etc/lsb.hosts
3) Set $job->resource->mem_request (e.g. to total_mem/48) in /Workflow/Dispatcher/Lsf.pm

After make finishes successfully, and you have made the changes above, reboot or send reboot signal (if working remotely):
sudo reboot
