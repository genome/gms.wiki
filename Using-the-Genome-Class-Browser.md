####Introduction

The GMS Class Browser provides a graphical user interface to interact with.  Some of the useful features:

- A visual representation of class dependencies
- The properties of each class and how those properties are inherited
- example :  The properties I can put after $genome model list --show

####Tutorial

To launch the class browser from the source code directory (git repo or snapshot):
```bash
cd /opt/gms/73W2T82/sw/genome/lib/perl/Genome
ur sys class-browser --namespace-name Genome --port 8081
```

Paste the resulting URL in your web browser: http://localhost.localdomain:8081/

You see the pretty GUI below.