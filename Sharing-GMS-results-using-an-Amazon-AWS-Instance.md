##Introduction

Suppose you want to share the results of an entire whole genome, exome and/or transcriptome analysis.  This might be released publicly along with a manuscript to allow readers to scrutinize the entire analysis process and explore the results in more detail than is typically possible in a printed article.  Or you might want to release the results to specific collaborators prior to publication or share the results for some other purpose.

The simplest way to release a complete GMS result is to perform the analysis on a cloud computing resource such as Amazon AWS EC2 and then make that instance available.  

The following tutorial describes how to share a complete GMS result including the raw input data, the processing profiles you used, the GMS software code used to run the pipelines, all bioinformatic tools used, the reference genome sequences, gene annotations, builds containing the final results, etc.

This assumes that you have already completed the installation and analysis as described in the <a href="https://github.com/genome/gms/wiki/Beginners-Guide-to-installing-the-GMS-on-an-Amazon-Web-Services-(AWS)-Instance">Beginner's guide to installation on Amazon AWS</a> and completed the analysis you wish to share as described in the <a href="https://github.com/genome/gms/wiki/Beginner's-Guide-to-the-Demonstration-Analysis">Beginner's guide to the demonstration analysis</a>.  As you will see below, in addition to sharing the results on an Amazon AWS instance, you can also share the login credentials which means that you could allow you collaborator to login an perform these analyses as well. 

### Allowing access to the GMS Web Viewer 
When you install the GMS, a custom Genome Web Viewer is automatically installed and configured to allow you to browse entities of the GMS.  These include models, processing profiles, instrument data, subjects, and builds. This service is automatically running on your instance and providing access to it is as simple as configuring the security of your instance and providing a URL.  

In order for outside users to log into the instance you will have to explicitly allow this in the 'Security Group' settings for the instance you wish to share.  To do this, follow these steps.

First log into the AWS EC2 console and view your running instances:
<screen shot 1> 

Next, find the instance you wish to share and determine what Security Group is being applied to it.  You will need to edit this security group to make sure incoming web access is permitted.  You can get to these settings by either clicking the name of the security group in the description section of the instance you wish to share or you can note the name and follow the 'Security Groups' link under 'Network and Security' in list of options in the left sidebar of the console.  If you do that you will see something like this:
<screen shot 2>

In this example I have already created a security group called 'SGMS_HTTP-and-SSH'.  Make sure your security group is selected by clicking on that row in the console.  Next, to allow incoming web access you will need to select the 'Inbound' tab, then 'Edit', then 'Add Rule' and select 'HTTP' from the drop down menu.
<screen shot 3>

Note that when you modify the security group of a running instance you will have to reboot that instance for it to take effect.  You can reboot the instance from within a terminal session by typing `sudo reboot` or from the EC2 console by going back to the 'Instances' page, right clicking the row for your instance and selecting 'Reboot' under 'Actions'.
<screen shot 4>

Once the instance reboots.  Find the 'Public DNS' or 'Public IP' for your instance.  These can be found in the description section for the instance after selecting 'Instances' and clicking on the row for the instance you are sharing.
<screen shot 5> 

Enter either the 'Public DNS' or 'Public IP' in a browser window.  You will land on the home page for the GMS Web Viewer running on your GMS instance.  You can share this link with your collaborators and they should be able to see everything you see.
<screen shot 6>


Note that all of the above security settings can be configured when you first create the EC2 instance.  You can create a 'Key Pair' with sharing in mind and name it in a descriptive way for the project.  You can also create a custom 'Security Group' and configure it for the sharing strategy you would like.

### Note on security and privacy


