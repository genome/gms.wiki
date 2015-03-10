## How do I create a metadata export?
To create a new export of the metadata from inside TGI:

```
cd /gscuser/mgriffit/
genome model export metadata id=18177dd5eca44514a47f367d9804e17a --output-path=/gscuser/mgriffit/18177dd5eca44514a47f367d9804e17a-2014.1.3.dat
mv /gscuser/mgriffit/18177dd5eca44514a47f367d9804e17a-2014.1.3.dat $STAGING_DIR/gms/testdata/GMS1/export/
```

## How do I run the make target `db-drop`?
This can be useful when testing different schema dumps.
```
cd gms/
sudo /etc/init.d/postgresql restart
make db-drop
make db-rebuild
```

## How do I run the perl-debugger on a GMT or genome command?
```
genome-perl -d -S gmt varscan somatic-filter-workflow --tumor-bam=/gscmnt/gc13001/info/build_merged_alignments/merged-alignment-blade14-3-15.gsc.wustl.edu-apipe-builder-13744-135837918/135837918.bam --normal-bam=/gscmnt/gc8001/info/build_merged_alignments/merged-alignment-blade11-4-15.gsc.wustl.edu-apipe-builder-25117-135524160/135524160.bam --outdir=/gscuser/aramu/test/ --prefix=/gscmnt/gc7007/info/genome/test_inputs/Genome-Model-Tools-VarScan-SomaticWorkflowFilter/2015-02-06/varscan.snps --reference=/gscmnt/ams1102/info/model_data/2869585698/build106942997/all_sequences.fa
```

## How do I query the postgres tables directly ?
```
sudo -u postgres psql
\c genome
select * from timeline.allocation_event_type;
insert into timeline.allocation_event_type values ('invalidated');
\q
```
The schema of the tables is in the 'gms' repo under setup/schema.psql  
**postgres TIP** - use singlequotes while inserting values and not double-quotes. PostgreSQL interprets " as being quotes for identifiers, ' as being quotes for strings.