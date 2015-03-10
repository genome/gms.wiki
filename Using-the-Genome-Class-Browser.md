####Introduction

The GMS system is large with a complex object oriented code base.  The GMS Class Browser provides a graphical user interface to interact with it.  Some of the useful features:

- A visual representation of class dependencies
- The properties of each class and how those properties are inherited
- Public and private methods available for each class
- How each Genome class relates to PostGres schema and table definitions
- For example: You might use it to quickly learn the properties you can put after `genome model list --show`

####Tutorial

To launch the class browser from the source code directory (git repo or snapshot):
```bash
cd /opt/gms/73W2T82/sw/genome/lib/perl/Genome
ur sys class-browser --namespace-name Genome --port 8081
```

Paste the resulting URL in your web browser: http://localhost.localdomain:8081/

You see the pretty GUI below.
[[Images/ClassBrowser1.png]]