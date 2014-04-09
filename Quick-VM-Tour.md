The simplest way to get a quick sense of what the GMS is all about might be to try loading a virtual machine where the GMS has already been installed and configured.  

### Step 1. Install VirtualBox
The virtual machine was created with [VirtualBox](https://www.virtualbox.org/).  Download and install VirtualBox for your system here:<br>
[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

### Step 2. Download a Pre-configured GMS VirtualMachine Image

The pre-configured virtual machine image contains the GMS installation, a fully functional Ubuntu 12.04 Precise operating system, annotation databases, reference genome sequences, example data and much more.  The pre-configured virtual machines are available here:<br>
[https://xfer.genome.wustl.edu/gxfer1/project/gms/vms/](https://xfer.genome.wustl.edu/gxfer1/project/gms/vms/)

The image files are large (~48 Gb) and will take some time to download. You should therefore use a download agent that will allow the download to resume if it is interrupted.  For example, at a terminal you could use `wget`.
```
wget https://xfer.genome.wustl.edu/gxfer1/project/gms/vms/GMS_VM_V1.zip
```