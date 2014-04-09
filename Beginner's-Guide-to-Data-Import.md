The document describes how to import instrument data into GMS using the downsampled TST1 dataset (TST1ds) as an example.  You can follow these steps to import TST1ds yourself.  The commands have also been scripted so that you may simply run the shell script to import the TST1ds data set.

In order to import an instrument data file, there must exist a record in GMS of the library which was sequenced, the sample from which the library was derived, and the individual from which the sample was collected.  So, in order to import a set of instrument data files, an individual, one or more samples, and one or more libraries must first exist or be created in GMS.

In this guide, you'll walk through the steps required to setup the individual, sample, and library records.  Then you'll walk through how to import the instrument data itself.

To make use of the instrument data, genome models must be defined which use the instrument data, and builds must be executed for those models.  A description of how to do that is outside the scope of this guide.

##Before You Begin

This guide assumes that you have already installed GMS by following the installation [instructions](https://github.com/genome/gms/wiki/Install) at least up through the `./setup/prime-system.pl` step.

The steps in this guide have been scripted.  The script is located in the gms directory under `./setup/tst1ds/tst1ds_import.sh`.

## Manually Importing Data

### Setup the Individual

```shell
genome individual create                                                        \
    --name="H_NJ-HCC1395ds"                                                     \
    --upn='HCC1395ds'                                                           \
    --common-name="TST1ds"                                                      \
    --gender=female                                                             \
    --taxon="name=human"
```
The value of the `--name` argument is arbitrary, but it should be something representative of the individual because you'll reference this name later when adding samples for this individual to GMS.



### Setup the Samples

```shell
genome sample create                                                            \
  --name='H_NJ-HCC1395-HCC1395_BL_RNAds'                                        \
  --source="name=H_NJ-HCC1395ds"                                                \
  --common-name='normal'                                                        \
  --tissue-desc='b lymphoblast'                                                 \
  --extraction-type='rna'                                                       \
  --extraction-label='HCC1395 BL_RNA'                                           \
  --cell-type='primary'
```

The `--source` parameter references the individual created in the previous step.  Notice how the value of the `--source` parameter here matches the `--name` parameter given to `genome individual create`.

The argument to the `--extraction-type` parameter can be either `rna` or `genomic dna`.

Repeat the `genome sample create` command for each sample in your dataset.  The TST1ds dataset has four samples.



### Setup the Libraries

```shell
genome library create                                                           \
  --name="Pooled_RNA_2891006726-mR1-cD1-lg1-lib1ds"                             \
  --sample="H_NJ-HCC1395-HCC1395_BL_RNAds"                                      \
  --protocol='Illumina Library Construction'                                    \
  --original-insert-size='364'                                                  \
  --library-insert-size='483'                                                   \
  --transcript-strand='unstranded'
```

The `genome library create` command creates a record of a library in GMS.  The library links to the sample from which it was created, so it is important that the argument to `--sample` here matches the argument to `--name` given above, to indicate which sample record in GMS this library record should link to.

The `--transcript-strand` parameter is specified because the extraction-type of this library's sample is rna.  The `--transcript-strand` parameter accepts one of three values as its argument.  Possible values are 'unstranded', 'firststrand', or 'secondstrand'.  This parameter should not be used for samples with extraction type `genomic dna`.

If your library is a capture library, create it just as you would a library for genomic dna.  When you import the instrument data, you will have the opportunity to specify a capture set during import.

### Import the Instrument Data

```shell
genome instrument-data import basic                                             \
    --import-source-name='GMS'                                                  \
    --instrument-data-properties='read_length=100,clusters=170049877'           \
    --source-files="gerald_C2DBEACXX_3.bam"          \
    --library="Pooled_RNA_2891006726-mR1-cD1-lg1-lib1ds"
```

The `genome instrument-data import basic` command imports sequence reads.  In this example, our data source is a bam file in the current directory and we're importing as sequence produced from the library we created in the previous step.

---------
| [[Home]] | [[Install]] | [[Documentation]] | [[Tutorials]] | [[FAQ]] |
|----------------------------|----------------------------|----------------------------|----------------------------|----------------------------|