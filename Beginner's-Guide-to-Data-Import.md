_This document is a work in progress._

Before GMS can analyze a genome, information about the genome must first be imported into GMS.  Once GMS has been setup, there are a few steps necessary to represent the data inside GMS before analysis can begin. Typically when analyzing data for a new genome, you'll need to create an individual for the genome.  For each sample which is to be part of the analysis, the sample must be created within GMS, instrument data must be imported, one or more models setup, and the instrument data must be associated with the model.  After these steps have been followed, builds may be started for the models to produce analysis results.

We'll look at each of these steps in detail below.  First we'll outline some prerequisites to importing data for analysis.

* [Prerequisites](#wiki-prerequisites)
* [Data Expected to Exist in the Database](#wiki-data-expected-to-exist-in-the-database)

_(Comment: I think these two sections -- named above -- should be moved to another document which is referenced from this document.  This document should probably focus on the steps outlined here...)_

This process happens in a series of steps:

1.  [Create a GMS Entity Representing an Individual](#wiki-create-a-gms-entity-representing-an-individual)
2.  [Create database entities for each sample](#wiki-)
  1.  [Create a database entity for the sample itself](#wiki-)
  2.  Import instrument data and define reference alignment model
    1.  Import instrument data
    2.  Define reference alignment model
    3.  Add instrument data to model
    4.  Build reference alignment model
3.  Define higher-level models which span multiple samples by referring to lower-level models created for individual samples.


### Prerequisites
1.  GMS must be installed.
2.  Reference sequences and annotation databases must be imported in the GMS database:
  *  `genome model import metadata 18177dd5eca44514a47f367d9804e17a-2014.1.16.dat`
3.  Data volume containing actual reference sequences and annotation database must be attached:
  * `genome sys gateway attach GMS1`
  * or `genome sys gateway attach GMS1 --protocol ftp --rsync`

If all of these prerequisites have been followed, then some basic data will exist in your GMS.  

### Data Expected to Exist in the Database
Common types of analysis require common, shared data.  To import and analyze your own data, you do not need to setup all of the necessary GMS entities yourself.  To make using GMS as simple as possible, some common data has been setup for you during the initial setup of GMS.

Before importing your dataset, you can check to verify that the prerequisite entities do exist in your GMS.  After verifying the prerequisite entities do exist, you can be sure that the commands you'll use to create new GMS individual, sample, and model entities will be able to link to the prerequisite entities.

If you have followed all of the prerequisite steps, these GMS entities exist in your GMS:

__Required Processing Profiles__
*  'Nov 2011 Default Reference Alignment'
*  'October 2012 Default Ovation V2 RNA-seq'
*  'cuffcompare/cuffdiff 2.0.2 protein_coding only'
*  'Oct 2012 Default Somatic Variation Exome'
*  'Oct 2012 Default Somatic Variation WGS'
*  'November 2011 Clinical Sequencing'

You can see for yourself whether these processing profiles exist in your database by running the following commands:
```
genome processing-profile list reference-alignment --show name
genome processing-profile list rna-seq --show name
genome processing-profile list differential-expression --show name
genome processing-profile list somatic-variation --show name
genome processing-profile list clin-seq --show name
```
If all of the required processing profiles exist, then each command will display the name of one processing profile -- except for somatic-variation, for which there is a WGS and an exome processing profile. The processing profile names should match the ones listed above.


__Required Genome Models__
*  'NCBI-human.ensembl'
*  'GRCh37-lite'
*  'dbsnp-GRCh37-lite-build37'

You can see whether these models exist in your database by running this command:
```
genome model list "name in ['NCBI-human.ensembl','GRCh37-lite','dbsnp-GRCh37-lite-build37']"
```

__Required Annotation Databases__
*  'cosmic/61.1'
*  'tgi/cancer-annotation/human/build37-20130401.1'
*  'tgi/misc-annotation/human/build37-20130113.1'

You can see whether these annotation datbases exist in your database by running this command:
```
genome db list --show id
```
This command may show other databases as well, but the 3 databases named above should appear in the output of the lister command.





__Required Taxons__
*  'human'

```
genome taxon list
```

### Create a GMS Entity Representing an Individual
Before importing data for a new genome to analyze, the individual to which the genome belongs must be named in GMS.  New individuals can be added to GMS using the `genome individual create` command:
```shell
genome individual create                                                        \
    --name="H_NJ-HCC1395"                                                       \
    --upn='HCC1395'                                                             \
    --common-name="TST1"                                                        \
    --gender=female                                                             \
    --taxon="name=human"
```
The value of the `--name` argument is arbitrary, but it should be something representative of the individual because you'll reference this name later when adding samples for this individual to GMS.