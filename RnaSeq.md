## in progress

# Contents

* Process Flow
* Description
     * Alignment
     * Quality Assurance
     * Abundance Estimation
     * Fusion Predictions
* What is RNA-seq?
* Overview
     * Conceptual
     * Actual
          * Pipeline
          * TopHat2
* Processing Profile
     * Current Default
     * Updates
          * de novo Mode
* How to analyze RNA-seq data?
     * Start an RNA-seq Genome Model
     * Create an RNA-seq only annotation build

* Output Files and Formats
     * GMS Build Data Directory
          * Alignments
          * Alignment Stats
               * alignment_stats.txt
          * Metrics
          * Junctions
               * summary
          * BAM QC
               * _fastqc
                    * Icons
                     * Images
          * Logs
          * De Novo (optional)
          * Reference Guided (optional)
          * Reference Only
          * Expression
          * Results
               * digital_expression_result
                    * underlying_results
                         * per-instrument data result
          * Fusions
               * filtered_chimeras.bedpe
               * Genome_Model_RnaSeq_DetectFusionsResult_Chimerascan_VariableReadLength_Index
               * Genome_Model_RnaSeq_DetectFusionsResult_Chimerascan_VariableReadLength_Result
                    * Log
          * Reports
     * TopHat
     * Cufflinks
* Resources
* Example Experiment
* Frequently Asked Questions
     * Why did the RNA-seq metrics report a large amount of intronic sequence?
     * How do I list the BAM location for a model?
     * For strand specific library construction protocols, which settings do I use for each RNA-seq software tool?
          * TopHat
          * HTSeq
          * Picard
          * Summary

# What is RNA-seq
# Overview
## Conceptual
## Actual
### Pipeline
### TopHat2
# Processing Profile
## Current default
## Updates
### de novo Mode
# How to Analyze RNA-seq data?



## Start an RNA-seq Genome Model
## Create an RNA-seq only annotation build

Sometimes you may have RNA-seq data that you want to analyze with a non-Ensembl set of transcripts.  If you have a gtf file, you should be able to do this by creating an rna-seq only imported annotation build.

Command: genome model define imported-annotation --species-name=mouse --version=67_37_humanDNMT3A_v2 --reference-sequence-build=133635368 --processing-profile=2725293 --model-name=NCBI-mouse.ensembl_humanDNMT3A_v2 --gtf-file=all_sequences.gtf --annotation-import-version 2 --build-name=NCBI-mouse.ensembl_humanDNMT3A/67_37_humanDNMT3A_v2 

The resulting build can be used as the --annotation-build input to the RNA-seq model.

# Output Files and Formats
## GMS Build Data Directory
### Alignments
### Alignment Stats
#### alignment_stats.txt
### Metrics
### Junctions
#### summary
### BAM QC
#### *_fastqc
##### icons
##### images
### Logs
### De Novo (optional)
### Reference Guided (optional)
### Reference Only
### expression
### Results
#### digital_expression_result
##### underlying_results
###### per-instrument data result
### Fusions
#### filtered_chimeras.bedpe
#### Genome_Model_RnaSeq_DetectFusionsResult_Chimerascan_VariableReadLength_Index
#### Genome_Model_RnaSeq_DetectFusionsResult_Chimerascan_VariableReadLength_Result
##### Log
### Reports
## TopHat
## Cufflinks
# Resources
# Example Experiment
# Frequently Asked Questions
## Why did the RNA-seq metrics report a large amount of intronic sequence?
## How do I list the BAM location for a model?
## For strand specific library construction protocols, which settings do I use for each RNA-seq software tool?
### TopHat
### HTSeq
### Picard
### Summary

