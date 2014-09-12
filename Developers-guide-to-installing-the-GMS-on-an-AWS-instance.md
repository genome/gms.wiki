This tutorial will walk you through the install of the Genome Modelling System(GMS) on a Community Amazon Machine Image(AMI) of Ubuntu 12.04.

Open up the AWS website.
[[Images/aws_tutorial/0.png]]

Login to the AWS console by clicking on the yellow button that says "Sign in to the AWS console."
[[Images/aws_tutorial/1.png]]

Click "EC2 - Virtual Servers in the Cloud."
[[Images/aws_tutorial/2.png]]

Click the blue "Launch Instance" button.
[[Images/aws_tutorial/3.png]]

This brings you to a screen where you can choose the AMI you like. Click the "Community AMIs" link on the left.
[[Images/aws_tutorial/4.png]]

This brings you to the Community AMI screen.
[[Images/aws_tutorial/5.png]]

Find the following AMI in the 'Community AMIs': "ubuntu/images/hvm-ssd/ubuntu-precise-12.04-amd64-server-20140606" aka "ami-3daad70d" and hit search.
[[Images/aws_tutorial/6.png]]

This should pull up the right AMI, click the AMI.
[[Images/aws_tutorial/7.png]]

The next step is to choose an instance type that meets our resource needs. For the installation of the GMS choose EC2 instance type: m3.2xlarge (8 cpus, 30 Gb ram, 80 Gb ssd storage)

Configure the instance details, the default options are fine.
[[Images/aws_tutorial/9.png]]

The default options for storage work fine.
[[Images/aws_tutorial/10.png]]

Create necessary tags for the instance, this helps track usage metrics later.
[[Images/aws_tutorial/11.png]]

Create a new security group.
[[Images/aws_tutorial/12.png]]

Review the details of the instance to be launched.
[[Images/aws_tutorial/13.png]]

If it is your first time creating this instance create a new 'key pair' in the AWS console. Save the 'private key file' somewhere handy with some name: e.g. sgms-key.pem. If you've created this instance before you can use an existing key for authentication and hit launch instance.
[[Images/aws_tutorial/15.png]]

This pulls up the status of the launching instance.
[[Images/aws_tutorial/16.png]]

Once the instance has been successfully launched the instance state changes to 'running'. The public IP address of the instance is also shown on this screen.
[[Images/aws_tutorial/17.png]]

Now we are all set to login to the instance using the terminal. To login you will need the security key and the ip address. Login looks something like
```
ssh -i sgms-key.pem  ubuntu@54.18.75.65
```
[[Images/aws_tutorial/18.png]]
If you see an error and fail to login, most likely you forgot the `ubuntu@` part of the login command or failed to change the permission on your key file.
[[Images/aws_tutorial/19.png]]

You are now logged in to the AMI instance.
[[Images/aws_tutorial/20.png]]

Set a password for the ubuntu user by: 
```
sudo passwd ubuntu
```
[[Images/aws_tutorial/21.png]]

Run `df -h` to see the disk usage, by default the ~80 GB we requested is allocated on /dev/xvdb
[[Images/aws_tutorial/23.png]]

setup opt where all data will go: 
```
sudo umount /mnt; cd /; sudo mount /dev/xvdb /opt;
```
Make this mount persistant by replacing the existing /dev/xvdb entry in '/etc/fstab' with: 
```
/dev/xvdb /opt  auto  defaults,nobootwait,comment=cloudconfig 0 2
```
[[Images/aws_tutorial/24.png]]

Update debian repos by running,
```
sudo apt-get update
```
[[Images/aws_tutorial/25.png]]

Wait for update to complete.


[[Images/aws_tutorial/26.png]]

Install git, ssh, make: 
```
sudo apt-get install git ssh make
```
[[Images/aws_tutorial/27.png]]

Hit 'Y' to continue.
[[Images/aws_tutorial/28.png]]

Wait for it to install.
[[Images/aws_tutorial/30.png]]

Set ownership of the working space: 
```
sudo chown -R ubuntu:ubuntu /opt
```
[[Images/aws_tutorial/31.png]]

Move to local storage mount: 
```
cd /opt; mkdir src; cd src
```
[[Images/aws_tutorial/32.png]]

Get sGMS installation repo from github: 
```
git clone https://github.com/genome/gms.git
```
[[Images/aws_tutorial/33.png]]

Run make to start the install of the GMS: 
```
cd /opt/src/gms
make
```
[[Images/aws_tutorial/34.png]]

Enter the password that you just set for this user.
[[Images/aws_tutorial/35.png]]

Wait for the install to complete, it takes ~1 hour with good network speeds(~10 Mbps).
[[Images/aws_tutorial/36.png]]

Logout and log back in once the install is complete. 
[[Images/aws_tutorial/37.png]]

To get this far you need an EC2 instance with 5 Gb for the OS and an additional 10Gb for the sGMS install (in this example the entire sGMS lives on a separate mount). Complete sanity checks and database priming at: https://github.com/genome/gms/wiki/Install . 

'cd' into the source directory 
```
cd /opt/src/gms
```
[[Images/aws_tutorial/38.png]]


Now prime the system with basic database entries, reference sequences, test data, etc.  To do this you will need at least XXGb of storage on the EC2 instance.

```
./setup/prime-system.pl --data=hcc1395_1tenth_percent --sync=rsync --low_resources --memory=32gb
```
[[Images/aws_tutorial/39.png]]

Testing of the GMS on Amazon AWS EC2 and development of this documentation was generously supported by [Amazon AWS Education grants](http://aws.amazon.com/grants/).