* Overview
 * Guides
      * Inputs
      * WGS Model
      * Exome Model
      * Tumor RNASeq Model
      * Normal RNASeq Model
      * Differential Expression Model
      * Cancer Annotation DB
      * Miscellaneous Annotation DB
      * COSMIC Annotation DB
      * Force
* Data Products
* Build Processes
     * Summarize Builds
     * Import SNVs and Indels
     * Get Variant Sources
     * Create Mutation Diagrams
     * Tophat Junctions Absolute
     * Cufflinks Expression Absolute
     * Chimerascan Intersect SV
     * Dump IGV XML
     * Generate Clonality Plots
     * Run CopyNumber View
     * Run Microarray CNV
     * Run Exome CNV
     * Summarize CNVs
     * Summarize SVs
     * Annotate Genes by Category
     * DGIdb Gene Annotation
     * Summarize Tier 1 SNV Support
     * Make Circos Plot
     * Converge SNV Indel Report
* Tutorials
* Known Issues

# Overview

The Clinical Sequencing pipeline ("ClinSeq") is a post-processing and reporting layer that summarizes the analyses that have been performed on a dataset.

# Guides
## Inputs

All of the following inputs are optional. The pipeline will produce reports based on what inputs are available.

## WGS Model

A Somatic Variation model with whole-genome data.

## Exome Model

A Somatic Variation model with exome data.

## Tumor RNASeq Model

An RNA-seq model for the "tumor" data.

## Normal RNASeq Model

An RNA-seq model for the "normal" data.

## Differential Expression Model

A Differential Expression model comparing the Tumor and Normal RNASeq data.

## Cancer Annotation DB

Annotation and gene ID mapping files to help map to Entrez/Ensembl/UCSC IDs.

## Miscellaneous Annotation DB

Contains BreakAnnot data and additional annotation files for Copy Number analysis.

## COSMIC Annotation DB

A local copy of COSMIC, the "Catalogue of Somatic Mutations in Cancer".

## Force

A boolean flag.  If set it will allow analysis of data that appears to not match--that is, to be from different patients or otherwise discrepant sources.

# Data Products
# Build Processes

The ClinSeq pipeline dynamically generates its Workflow based on the supplied inputs.  The following processes are available:

## Summarize Builds

This step produces a textual report summarizing information in the builds which are inputs to the ClinSeq build.

## Import SNVs and Indels

This step takes the SNVs and Indels from the Somatic Variation build inputs and reformats and merges the files for subsequent processing.

## Get Variant Sources
## Create Mutation Diagrams
## Tophat Junctions Absolute
## Cufflinks Expression Absolute
## Chimerascan Intersect SV
## Dump IGV XML
## Generate Clonality Plots
## Run CopyNumber View
## Run Microarray CNV
## Run Exome CNV
## Summarize CNVs
## Summarize SVs
## Annotate Genes by Category
## DGIdb Gene Annotation
## Summarize Tier 1 SNV Support
## Make Circos Plot
## Converge SNV Indel Report
# Tutorials
# Known Issues
