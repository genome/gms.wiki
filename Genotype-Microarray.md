# Genotype Microarray [in progress]

* [Overview](##Overview)
     * [Inputs](##Inputs)
          * Instrument Data
          * dbSNP Build
     * [Data Products](## Data Products)
     * Build Processes
          * Create Original Genotype Files
          * Create Filtered Genotype TSV File
          * Create Copy Number TSV File
          * Create Gold SNP File
          * Create Gold SNP BED File
     * Tutorials
          * Defining a new Genotype Microarray model
          * Determining which Processing Profile to use
     * Known Issues

## Overview

The Genotype Microarray pipeline is a set of pre-processing steps performed on genotype files to prepare them for use in later analyses.  It uses a dbSNP build to map the entries in the genotype file to their positions in a reference sequence and subsequently produce other derivative files that are used by QC models.

## Inputs

### instrument data

This is a single Instrument Data record containing the Genotype data.

### dbSNP Build

This is an Imported Variation List build containing a VCF; imported from dbSNP.

## Data Products

This build produces a single directory of files, for example:

1. x.copynumber 
1. x.genotype 
1. x.original 
1. x.original.vcf 
1. build.xml 
1. formatted_genotype_file_path.genotype 
1. formatted_genotype_file_path.genotype.gold2geno@ 
1. gold_snp.v2.bed 
1. logs/ 
1. reports/

The "logs" and "reports" directories as well as the build.xml file are standard products of running a Build in the GMS.  The remaining files are described below in the steps in which they are generated.


