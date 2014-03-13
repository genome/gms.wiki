##Introduction
This tutorial is part of a Beginner's Guide series that will walk a new user through the process of installing and running a small demonstration data set for review/evaluation purposes. The simplest path to installing the sGMS is on a fresh Ubuntu (Precise) box. Minimum system requirements and additional installation options are also available on the [Install](https://github.com/genome/gms/wiki/Install) page. 

##Installing Ubuntu
First, obtain an installation image for Ubuntu 12.04.4 LTS (PRECISE) from:
http://releases.ubuntu.com/precise/

* For 64-bit processor (recommended) use:
http://releases.ubuntu.com/precise/ubuntu-12.04.4-desktop-amd64.iso
* For 32-bit processor use:
http://releases.ubuntu.com/precise/ubuntu-12.04.4-desktop-i386.iso

You will need to burn this image to a disk or copy to a usb device. You may need to configure your computer BIOS to allow booting from disk/usb.

A good graphical guide for installing ubuntu exists here:
https://help.ubuntu.com/community/GraphicalInstall

A graphical guide for setting up your own partitions (as we will be doing) can be found here:
http://askubuntu.com/questions/343268/how-to-use-manual-partitioning-during-installation

###Pre-installation options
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

##Installing the Genome Model System (GMS)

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

After make finishes successfully, reboot or send reboot signal (if working remotely):

```sudo reboot```

###Initial Sanity Checks
The following checks can be made after logging into the GMS:

```bash
lsid                      # You should see the openlava cluster identification
lsload                    # You should see a report of available resources
bjobs                     # You should not have any unfinished jobs yet
bsub 'sleep 60'           # You should be able to submit a job to openlava (run bjobs again to see it)
bhosts                    # You should see one host
bqueues                   # You should see four queues
genome disk group list    # You should see four disk groups
genome disk volume list   # You should see at least one volume for your local drive
genome sys gateway list   # You should see two gateways, one for your new home system and one for the test data "GMS1"
```

###Your New System

Each GMS has a unique ID:

```bash
cat /etc/genome/sysid
echo $GENOME_SYS_ID
```

The entire installation lives in a directory with the ID embedded:

```bash
echo $GENOME_HOME # /opt/gms/$GENOME_SYS_ID
```

The initial system has one node, and that node has only its local disk on which to perform analysis.  
To expand the system to multiple nodes, add disks, or use network-attached storage, see the documentation on
System Expansion (**DOCUMENT AND LINK FROM HERE**).


###Usage
To install the full set of example human cancer data, including reference sequences and annotation data sets:

```bash
# download
wget https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/GMS1/export/18177dd5eca44514a47f367d9804e17a-2014.3.12.dat
    
# import
genome model import metadata 18177dd5eca44514a47f367d9804e17a-2014.3.12.dat
  
# list the data you just imported
genome taxon list
genome individual list
genome sample list
genome library list
genome instrument-data list solexa
    
# list the pre-defined models (no results yet ... you will launch these and generate results)
genome model list
    
# list the processing profiles associated with those models
genome processing-profile list reference-alignment
genome processing-profile list somatic-variation
genome processing-profile list rna-seq
genome processing-profile list differential-expression    
genome processing-profile list clin-seq
```

You now have metadata about reads from GMS1 in your system, but no access to the real underlying 
files (e.g., raw reads in bam files). To download a copy of this data:

```bash
genome sys gateway attach GMS1 --protocol ftp --rsync
```

The above will mount a local copy of the GMS1 data on your system at /opt/gms/GMS1.
**WARNING**: This data set is ~385 GB.

--------
| [[Home]] | [[Install]] | [[Documentation]] | [[Tutorials]] | [[FAQ]] |
|----------------------------|----------------------------|----------------------------|----------------------------|----------------------------|