#Results from Clinseq
This page is a summary of the result files produced by the Clinseq pipeline of the Genome Modeling System.

Table of contents
[DOCM results](##DOCM)

## DOCM
The primary sites are the canonical mutations that were curated. For example BRAFV600E.
We are also interested in nucleotide changes that result in changes to the neighboring amino acids,
so we basically permuted the +/- 5 bases of the canonical sites to get the permuted sites.
So if the original ‘primary’ site was chr1:10000, we look for all possible changes from chr1:9995-10005
The column primary is a 0/1 field that tells you if this was a primary site or a permuted site.
In our experience so far we hardly see reads supporting the permuted variants(most sites have zero reads supporting the variant allele) but it’s good to make sure. The primary sites are definitely interesting for followup.
