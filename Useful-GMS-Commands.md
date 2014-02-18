## Introduction
In the following sections we will go through many genome model system (GMS) commands that are useful for creating, running, monitoring and exploring analyses.  This tutorial assumes you have already completed GMS installation.  Some commands will be relevant with a fresh install.  some commands will assume that you have also downloaded our test data set.  The test data consists of WGS, exome, and RNA-seq data from HCC1395 and HCC1395/BL cell lines.  Finally, some command will only be relevant after you have successfully generated results from some test builds.   

Many commands have abbreviated versions.  For example, 'genome model build view' can also be executed as 'gmbv'.  This convention is followed throughout the GMS and this document.

To view documentation on any command, simply run the command without options and add '--help' to the end.  For example, 'genome model build view --help'.

### The GMS environment
Some notes on the location of various GMS components.
* /opt/gms/$SYS_ID is the location of all GMS software and results.  Where $SYS_ID is a unique 7 character alphanumeric string, randomly generated at install time.
* /opt/gms/GMS1 is the location of the test data 
* /opt/gms/$SYS_ID/db is the location of certain file based databases used during analysis (e.g. COSMIC)
* /opt/gms/$SYS_ID/fs is where disk allocations for all analysis results are created. Results may be temporarily stored in /tmp but everything will eventually wind up here.
* /opt/gms/$SYS_ID/sw is where all software, git repositories, packages, etc. related to the GMS system are. 

## Example commands

### Monitoring jobs submitted to the openlava queue
```bash
lsid                      # You should see the openlava cluster identification
lsload                    # You should see a report of available resources
bjobs                     # You should not have any unfinished jobs yet
bsub 'sleep 60'           # You should be able to submit a job to openlava (run bjobs again to see it)
bhosts                    # You should see one host
bqueues                   # You should see four queues
```

### working with disk groups and system 'gateways' (mounts)
```bash
genome disk group list
genome disk volume list
genome sys gateway list
```

### Exercises to perform after a fresh install

#### Models and builds
List all models in the system
```
genome model build list
```

List all models with a specific type
```
genome model build list --filter type_name='imported reference sequence'
```

#### Processing profiles

#### Feature lists

#### Instrument data

### Exercises to perform after downloading the test data

### Exercises to perform after completing the analysis builds

### Closing remarks
