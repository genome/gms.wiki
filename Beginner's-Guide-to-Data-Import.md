_This document is a work in progress._

The document describes how to import instrument data into GMS using the downsampled TST1 dataset (TST1ds) as an example.  You can follow these steps to import TST1ds yourself.  The commands have also been scripted so that you may simply run the shell script to import the TST1ds data set.

In order to import an instrument data file, there must exist a record in GMS of the library which was sequenced, the sample from which the library was derived, and the individual from which the sample was collected.  So, in order to import a set of instrument data files, an individual, one or more samples, and one or more libraries must first exist or be created in GMS.

In this guide, you'll walk through the steps required to setup the individual, sample, and library records.  Then you'll walk through how to import the instrument data itself.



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



### Setup the Sample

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



### Import Sequence Reads for WGS Library

### Import Sequence Reads for Capture Library

### Import Sequence Reads for RNA Seq Library

```shell
genome library create                                                           \
  --name="$LIBRARY_RNA_NORMAL"                                                  \
  --sample="$SAMPLE_RNA_NORMAL"                                                 \
  --protocol='Illumina Library Construction'                                    \
  --original-insert-size='364'                                                  \
  --library-insert-size='483'                                                   \
  --transcript-strand='unstranded'
```
The `--transcript-strand` parameter can take arguments other than `unstranded`, and it should not be used for genomic dna libraries.  See `genome library create --help` for more information.


#### Import instrument data
```shell
genome instrument-data import basic                                             \
    --import-source-name='GMS'                                                  \
    --instrument-data-properties='read_length=100,clusters=170049877'           \
    --source-files="$INSTRUMENT_DATA_DIRECTORY/gerald_C2DBEACXX_3.bam"          \
    --library="$LIBRARY_RNA_NORMAL"
```
Should the `--import-source-name` parameter be specified?  The `--library` parameter should match the name of the library corresponding to the instrument data.  The `--description` used here will be referenced while creating reference alignment models.


#### Create a reference alignment model for this instrument data
```shell
genome model define rna-seq                                                     \
    --model-name="$MODEL_NORMAL_RNASEQ"                                         \
    --subject="$SAMPLE_RNA_NORMAL"                                              \
    --processing-profile="$PROCESSING_PROFILE_RNA_SEQ"                          \
    --annotation-build="model_name=$GENOME_BUILD_ANNOTATION"                    \
    --reference-sequence-build="model_name=$GENOME_BUILD_REFERENCE"             \
    --instrument-data="sample_name=$SAMPLE_RNA_NORMAL"
```


