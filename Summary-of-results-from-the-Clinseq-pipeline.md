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

In the examples below the base directory assumed is,
```
$clinseq_build_data_directory/$sample_identifier/
```
The $sample_identifier can be a individual_common_name or a sample_name or any other valid identifier depending on the samples that serve as input to the clin-seq model.

## SNV
The Single Nucleotide Variant(SNV) results are a major portion of the ClinSeq build's output and there are several different directories containing these results currently. This can be quite confusing at first but once you identify your use-case you should be able to figure out where to look pretty quickly.

A couple of rough guidelines that might be helpful in this regard,
1. If you are looking for read-support for all somatic variants in the sample look at [SNV-indel-report](#snv-indel-report.) This recently added tool should satisfy most of your needs with respect to SNVs and INDELs.
2. If you are looking read-support information for previously known canonical mutations in cancer look at [SNV-indel-report](#snv-indel-report)
3. If you are looking for general patterns of somatic mutation such as mutation-rates or frequency of different nucleotide changes(A->C, G->T etc.) look at [Mutation spectrum](#mutation-spectrum.)
4. If you are looking for visualizations of the mutation within the context of a gene(the classic 'lolliplot') look at [Mutation diagrams/Lolliplots](#mutation-diagram)


### DOCM
The Database of canonical mutations(DOCM) is a resource that is an effort from folks at MGI. The web-server is [here.](http://docm.genome.wustl.edu/) We are obviously interested in using this resource as well. The way we use DOCM is by looking at all the DOCM positions and counting the number of reads supporting the reference and variant alleles using [bam-readcount.](https://github.com/genome/bam-readcount) This offers us to be very sensitive and look for variants that might have very little read support. This tradeoff of specificity for sensitivity is affordable since we are looking at a fairly 'small' number of curated sites. Almost all of these sites will have zero reads supporting the alternate allele.

DOCM has a concept of 'primary' and 'permuted' sites. The primary sites are the canonical mutations that were curated. For example BRAFV600E. We are also interested in nucleotide changes that result in changes to the neighboring amino acids, so we basically permuted the +/- 5 bases of the canonical sites to get the permuted sites.
So if the original ‘primary’ site was chr1:10000, we look for all possible changes from chr1:9995-10005
The column primary is a 0/1 field that tells you if this was a primary site or a permuted site.

In our experience so far we usually don't see reads supporting the permuted variants(most sites have zero reads supporting the variant allele) but it’s good to make sure. The primary sites are definitely interesting for followup.

#### Files to use
The DOCM results are in the `docm_report/` folder.


## Indels

##CNV

### Exome CNV
The copy-number results from exome data are in the `cnv/exome_cnv/` folder.

The `cnmops.cnvs.txt` would be the best to use at this point, the first three columns are the same as the BED format. The next two columns are the median and mean between the tumor and normal copy-number for the identified segments. The last column is the copy-number of the tumor assuming that the normal is diploid. For example, CN3 means that the tumor has 3 copies of this segment. If you’d like to use a discrete copy-number output, the last column would work. The median of the segment would work if you want to be more precise. A quick check that these values are right would be to look at the `cnmops.segplot_*pdf` plots.

## Structural variants

## Clonality

## IGV sessions

## QC reports
