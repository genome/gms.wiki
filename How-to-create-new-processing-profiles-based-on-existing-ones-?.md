[IN PROGRESS]
## How to create a reference-alignment processing profile with modified read aligner parameters.
```
genome processing-profile list
genome processing-profile list reference-alignment
```

```
genome processing-profile describe 2635769
```


```
genome processing-profile create reference-alignment --based-on=2635769 --name refalign-test --read-aligner-params="-t 10 -q 5::"
genome processing-profile list reference-alignment
```

```
genome processing-profile describe refalign-test
```

```
genome model reference-alignment list
```
```
genome model copy 2891377997 name=refalign-hcc1395-faster processing_profile=name=refalign-test
genome model reference-alignment list

```
```
genome model build start refalign-hcc1395-faster
```

##Create a WGS somatic-variation processing profile that drops the SV detection step

```
genome processing-profile list  somatic-variation
```

```
genome processing-profile describe 2762562
```
```
genome processing-profile create somatic-variation --based-on='2762562' --name 'wgs_somatic_variation_no_sv' --sv-detection-strategy ''
```
```
genome processing-profile list  somatic-variation
```
```
genome model somatic-variation list
```
```
genome model copy c0b6c1929cad485e94dab67f5131f4c5  name=hcc1395-somatic-wgs-no-sv processing_profile=name=wgs_somatic_variation_no_sv
genome model somatic-variation list
```
```
genome model build start hcc1395-somatic-wgs-no-sv
```

##Create an rna-seq processing profile that uses additional CPUs for alignment and expression estimation
```
genome processing-profile list rna-seq
```

```
genome processing-profile describe 2762841
```
```
genome processing-profile create rna-seq  --based-on='2762841' --name 'rnaseq_faster' --read-aligner-params '-p 8 --bowtie-version=2.0.0-beta7' --expression-params '-p 8'
```
```
genome model rna-seq list
```
```
genome model copy hcc1395-normal-rnaseq-ds  name=hcc1395-normal-rnaseq-ds-faster processing_profile=name=rnaseq_faster
genome model rna-seq list
```
```
genome model build start hcc1395-normal-rnaseq-ds-faster
```
