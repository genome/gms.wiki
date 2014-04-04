#### How do I cite the GMS?
A paper submission is under way. Please check back here for citation details.

#### I think I have discovered a bug.  How should I report it.
This is an open source project. Bug reports and other contributions are welcome. To report a bug please open a GitHub issue here: https://github.com/genome/gms/issues

#### The documentation of the GMS seems to indicate that BAM files are used to store data even as input to alignment. Why? What if I only have FASTQ files?
We store all read data, even unaligned reads in BAM format to save space.  If we absolutely need fastq files for a particular step the GMS alignment API will generate them, use them and then discard them. If you only have fastq files for your input data, these should work once imported in the GMS. Or you can convert them to BAM format using the tool: Picard FastqToSam.  If the GMS has generated a BAM file and you want to go back to Fastq, use the tool: Picard SamToFastq.    


---------
| [[Home]] | [[Install]] | [[Documentation]] | [[Tutorials]] | [[FAQ]] |
|----------------------------|----------------------------|----------------------------|----------------------------|----------------------------|