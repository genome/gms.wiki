To demonstrate that the GMS can be run on external data we will import some completely new data from a public repo and run through the GMS pipelines. To proceed you must have an installed version of the GMS (see [Installation Types](Installation-Types-Overview) for options) and have already run the `./setup/prime-system.pl` command as documented in the installation [instructions](https://github.com/genome/gms/wiki/Install) or use the <a href="https://github.com/genome/gms/wiki/Quick-VM-Tour">Pre-configured Virtual Machine</a>. We completed the following tutorial on an AWS instance of the i2.2xlarge type.

###Downloading an external data set from GEO/SRA

To illustrate we will process data from an additional breast cancer cell line that was reported in:

Daemen A*, Griffith OL*, Heiser LM, Wang NJ, Enache OM, Sanborn Z, Pepin F, Durinck S, Korkola JE, Griffith M, Hur JS, Huh N, Chung J, Cope L, Fackler MJ, Umbricht C, Sukumar S, Seth P, Sukhatme VP, Jakkula LR, Lu Y, Mills GB, Cho RJ, Collisson E, van’t Veer LJ, Spellman PT, Gray JW. 2013. Modeling precision treatment of breast cancer. Genome Biology. 14:R110.
http://genomebiology.com/2013/14/10/R110

A good pair of candidate cell lines (with match tumor/normal) are HCC1143/HCC1143BL.

Exome-seq data are available for both tumor/normal and RNAseq data for tumor. They were sequenced each with a single lane of Illumina GAIIx 2x100bp reads for exome and 2x76bp reads for RNA-seq.

Data were deposited at GEO/SRA and are accessible through the GEO dataset superseries:
http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE48216

DNA subseries + SRA link:
* http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE48215
* http://www.ncbi.nlm.nih.gov/sra?term=SRP026538

RNA subseries + SRA link:
* http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE48213
* http://www.ncbi.nlm.nih.gov/sra?term=SRP026537

A BioStar tutorial exists on how to download fastq/bam files for individual cell lines from this dataset here:
https://www.biostars.org/p/111040/

These datasets are substantially smaller (GAIIx vs Hiseq2000 lanes) but otherwise conceptually similar to the HCC1395/HCC1395BL cell line pair that we used previously for demonstration purposes. Except of course they lack WGS.

NCBI fetch utilities are pre-installed in the sGMS. 

By default, downloading with prefetch is set to /home/ubuntu/ncbi/. There is insufficient space there. A quick fix for this is to simply create a new folder in /opt/ and symlink to it as follows:

```
mkdir /opt/ncbi/
ln -s /opt/ncbi/ /home/ubuntu/
```

Individual run record pages can be found here:
* http://www.ncbi.nlm.nih.gov/sra/SRX317772
* http://www.ncbi.nlm.nih.gov/sra/SRX317773
* http://www.ncbi.nlm.nih.gov/sra/SRX317709

The run IDs for the three HCC1143/HCC1143BL datasets are SRR925765, SRR925766, and SRR925702 for tumor exome, normal exome and tumor RNAseq respectively. With these run IDs you can download data using the ncbi `prefetch` command.

```
prefetch -v SRR925765
prefetch -v SRR925766
prefetch -v SRR925702
```

The downloaded sra files can then be converted to fastq format

```
mkdir /opt/fastq
fastq-dump --outdir /opt/fastq/ --split-files /home/ubuntu/ncbi/public/sra/SRR925765.sra
fastq-dump --outdir /opt/fastq/ --split-files /home/ubuntu/ncbi/public/sra/SRR925766.sra
fastq-dump --outdir /opt/fastq/ --split-files /home/ubuntu/ncbi/public/sra/SRR925702.sra
```

Fastq files can be converted to unaligned bam format as expected by the GMS. This can be done using the Genome Model Tool for Picard as follows:
```
mkdir /opt/bam/
gmt picard fastq-to-sam --fastq=/opt/fastq/SRR925765_1.fastq --fastq2=/opt/fastq/SRR925765_2.fastq --output=/opt/bam/SRR925765_1.bam --quality-format=Standard --sample-name=HCC1143_DNA
gmt picard fastq-to-sam --fastq=/opt/fastq/SRR925766_1.fastq --fastq2=/opt/fastq/SRR925766_2.fastq --output=/opt/bam/SRR925766_1.bam --quality-format=Standard --sample-name=HCC1143BL_DNA
gmt picard fastq-to-sam --fastq=/opt/fastq/SRR925702_1.fastq --/opt/fastq/fastq2=SRR925702_2.fastq --output=/opt/bam/SRR925702_1.bam --quality-format=Standard --sample-name=HCC1143_RNA
```

Now that all bam files have been created, you may wish to recover some disk space by cleaning up fastq and sra files:
```
rm -r /opt/fastq/
rm -r /home/ubuntu/ncbi/public/sra/
```

###Importing the external bam files and meta-data into the GMS

You can now follow the data import tutorial to add new data. This will require modifying some commands and meta-data. One strategy would be to simply copy the sample commands from the [Beginner's Guide to Data Import](Beginner's-Guide-to-Data-Import) and modify appropriately for this new data set.

```
cp /opt/src/gms/downsampled-demo-data/example-import-data.sh /opt/bam/import-hcc1143-data.sh
```

Alternatively, you can review our modified version of the [import script for HCC1143 data](https://github.com/genome/gms/blob/ubuntu-12.04/demo-data/import-hcc1143-data.sh) or simply run it from `/opt/src/gms/demo-data/import-hcc1143-data.sh`. 

###Analyzing the imported data

To create the required models and start appropriate builds you can use `genome model clin-seq advise` and follow the instructions. First, use the common name to identify sample IDs for HCC1143. Then run again, specifying those sample ids. Follow the prompts to define models and start builds. Depending on the resources of your hardware you may need to first run the two reference alignment builds (wait for completion), then exome somatic variation (wait for completion), then RNAseq (wait for completion), and finally clin-seq.

```
genome model clin-seq advise  --allow-imported --individual='common_name=HCC1143'
genome model clin-seq advise --allow-imported --individual='common_name=HCC1143' --samples='id in [b5926e79060f41ca8a3ac3ddcdf7acbe,b6c71f0fb66e40939822c7433601da3b,5deb2f53bc404249b6816c7d8b2fd2a8]'
```
