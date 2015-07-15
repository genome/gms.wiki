**This page is work-in-progress**
#Results from Clinseq
This page is a summary of the result files produced by the Clinseq pipeline of the Genome Modeling System.

## Table of contents
* [Single Nucleotide Variants(SNV)](#snv)<br>
  * [DOCM](#docm)<br>
  * [SNV-indel-report](#snv-indel-report)<br>
  * [Mutation diagrams/Lolliplots](#mutation-diagram)<br>
  * [Mutation spectrum](#mutation-spectrum)<br>
* [Indels](#indel)<br>
* [Copy Number Variation(CNV)](#cnv)<br>
  * [WGS CNV results](#wgs-cnv)<br>
  * [Microarray CNV results](#microarray-cnv)<br>
  * [Exome CNV results](#exome-cnv)<br>
* [Structural Variants(SV)](#structural-variants)<br>
* [Clonality](#clonality)<br>
* [IGV sessions](#igv-sessions)<br>
* [QC reports](#qc-reports)<br>

## SNV

### DOCM
The DOCM results are in the `docm_report/` folder.

The primary sites are the canonical mutations that were curated. For example BRAFV600E.
We are also interested in nucleotide changes that result in changes to the neighboring amino acids,
so we basically permuted the +/- 5 bases of the canonical sites to get the permuted sites.
So if the original ‘primary’ site was chr1:10000, we look for all possible changes from chr1:9995-10005
The column primary is a 0/1 field that tells you if this was a primary site or a permuted site.
In our experience so far we hardly see reads supporting the permuted variants(most sites have zero reads supporting the variant allele) but it’s good to make sure. The primary sites are definitely interesting for followup.
## Indels

##CNV

### Exome CNV
The copy-number results from exome data are in the `cnv/exome_cnv/` folder.

The `cnmops.cnvs.txt` would be the best to use at this point, the first three columns are the same as the BED format. The next two columns are the median and mean between the tumor and normal copy-number for the identified segments. The last column is the copy-number of the tumor assuming that the normal is diploid. For example, CN3 means that the tumor has 3 copies of this segment. If you’d like to use a discrete copy-number output, the last column would work. The median of the segment would work if you want to be more precise. A quick check that these values are right would be to look at the `cnmops.segplot_*pdf` plots.

## Structural variants

## Clonality

## IGV sessions

## QC reports
