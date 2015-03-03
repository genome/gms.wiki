If you wish to use the HCC1395 and HCC1395/BL whole genome (WGS), exome, and/or RNA-seq data you are welcome to do so but please cite the GMS manuscript and website.

Refer to the following ATCC links for details on the breast cancer and matched normal lymphoblastoid cell lines: [HCC1395 at ATCC](http://www.atcc.org/products/all/CRL-2324.aspx) and [HCC1395/BL at ATCC](http://www.atcc.org/products/all/CRL-2325.aspx) cell lines 

All data are 2x100 bp reads generated on an Illumina HiSeq 2000 instrument.  For precise details on how the libraries were isolated please refer to the GMS manuscript.

While stored in BAM format for efficiency, all files below contain ALL reads.  Some will not actually align (percentage will depend on alignment strategy).  We recommend using [Picard SamToFastq](http://picard.sourceforge.net/command-line-overview.shtml#SamToFastq) to convert these BAMs back to Fastq format.

| Data type  | File name | Link |
| ------------- | ------------- | ------------- |
| WGS Normal (lane 1) | gerald_D1VCPACXX_6.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_6.bam) |
| WGS Normal (lane 2) | gerald_D1VCPACXX_7.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_7.bam) | 
| WGS Normal (lane 3) | gerald_D1VCPACXX_8.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_8.bam) | 
| WGS Tumor (lane 1) | gerald_D1VCPACXX_1.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_1.bam) |
| WGS Tumor (lane 2) | gerald_D1VCPACXX_2.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_2.bam) | 
| WGS Tumor (lane 3) | gerald_D1VCPACXX_3.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_3.bam) | 
| WGS Tumor (lane 4) | gerald_D1VCPACXX_4.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_4.bam) | 
| WGS Tumor (lane 5) | gerald_D1VCPACXX_5.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_D1VCPACXX_5.bam) |
| Exome Normal (lane 1) | gerald_C1TD1ACXX_7_CGATGT.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_C1TD1ACXX_7_CGATGT.bam) |
| Exome Tumor (lane 1) | gerald_C1TD1ACXX_7_ATCACG.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_C1TD1ACXX_7_ATCACG.bam) | 
| RNAseq Normal (lane 1) | gerald_C2DBEACXX_3.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_C2DBEACXX_3.bam) | 
| RNAseq Tumor (lane 1) | gerald_C1TD1ACXX_8_ACAGTG.bam | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/gerald_C1TD1ACXX_8_ACAGTG.bam) | 


Various downsampled versions of these BAMs are available here:

| Data set  | Description | Link |
| ------------- | ------------- | ------------- |
| Full sized | 12 Complete WGS, Exome, RNA-seq BAMs | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395/) |
| 1/100th | BAMs that were evenly downsampled to 1/100th original size | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395_1percent/) |
| 1/1000th | BAMs that were downsampled to 1/1000th and then supplemented with extra coverage for some regions | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395_1tenth_percent/) |
| Exome only | 2 complete Exome BAMs | [download](https://xfer.genome.wustl.edu/gxfer1/project/gms/testdata/bams/hcc1395_exome_only/) |

After installation of the GMS you should prime the system with one of these data sets using a command like the following (from where you cloned the GMS repository):
```
./setup/prime-system.pl --data=hcc1395_1tenth_percent --sync=tarball --low_resources --memory=Xgb
```

To select one of the datasets above set `--data` to one of: `hcc1395, hcc1395_1percent, hcc1395_1tenth_percent, hcc1395_exome_only`

#### Converting from BAM to FASTQ format for other uses of this data
Note: If you just want to use this data and need to create a complete version of the data in FASTQ format, you can do this quite easily using <a href="http://picard.sourceforge.net/command-line-overview.shtml#SamToFastq">Picard SamToFastq</a>

For example:
```
java -Xmx2g -jar picard-tools-1.118/SamToFastq.jar INPUT=gerald_D1VCPACXX_6.bam FASTQ=gerald_D1VCPACXX_6_R1.fastq SECOND_END_FASTQ=gerald_D1VCPACXX_6_R2.fastq 
```

Incidentally it is way more space efficient to store your raw data in BAM format as we do rather than FASTQ.  Most tools (even aligners) now take a BAM as input.  To convert FASTQ to a BAM of unaligned reads.  You can use <a href="http://picard.sourceforge.net/command-line-overview.shtml#FastqToSam">Picard FastqToSam</a>
```
java -Xmx2g -jar picard-tools-1.118/SamToFastq.jar FASTQ=gerald_D1VCPACXX_6_R1.fastq FASTQ2=gerald_D1VCPACXX_6_R2.fastq OUTPUT=gerald_D1VCPACXX_6.bam
```