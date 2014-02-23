##Introduction
For demonstration purposes, we provide a set of small (down-sampled) bam files to illustrate running of commands and pipelines in a shorter time frame. Complete running of all pipelines may still take ~10 hours. This tutorial assumes that you are evaluating the system on "consumer hardware" with limited resources. However, we still recommend a system with at least 8 cpus, 64gb of ram, and three hard drives with at least 2TB of space each.

This tutorial assumes that you have completed the GMS installation as detailed in the [[Beginner's Guide to Installation | Beginner's-Guide-to-Installation]].

###Setting up the GMS installation for low resources 

1. Set 'WF_LOW_RESOURCES=1' and GENOME_USER_EMAIL in /etc/genome.conf
2. Set MXJ value for 'default' host to a larger number (e.g., to 48) instead of '!' in /opt/openlava-2.2/etc/lsb.hosts

After you have made these changes, reboot or send reboot signal (if working remotely):

```sudo reboot```