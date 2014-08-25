* [How to modify a Reference Alignment processing-profile ?](#ref-align)
* [How to modify a Somatic Variation processing-profile ?](#somatic-variation)
* [How to modify an RNASeq processing-profile ?](#rna-seq)

##<a name="ref-align"></a>Reference-Alignment
###How to create a reference-alignment processing profile with modified read aligner parameters ?
```
genome processing-profile list
genome processing-profile list reference-alignment
```
[[Images/processing_profile_tutorial/1.jpg]]
[[Images/processing_profile_tutorial/2.jpg]]

```
genome processing-profile describe 2635769
```
[[Images/processing_profile_tutorial/3.jpg]]


```
genome processing-profile create reference-alignment --based-on=2635769 --name refalign-test --read-aligner-params="-t 10 -q 5::"
genome processing-profile list reference-alignment
```
[[Images/processing_profile_tutorial/4.jpg]]
[[Images/processing_profile_tutorial/5.jpg]]

```
genome processing-profile describe refalign-test
```
[[Images/processing_profile_tutorial/6.jpg]]
```
genome model reference-alignment list
```
[[Images/processing_profile_tutorial/7.jpg]]
```
genome model copy 2891377997 name=refalign-hcc1395-faster processing_profile=name=refalign-test
genome model reference-alignment list

```
[[Images/processing_profile_tutorial/8.jpg]]
[[Images/processing_profile_tutorial/9.jpg]]

```
genome model build start refalign-hcc1395-faster
```
[[Images/processing_profile_tutorial/10.jpg]]


##<a name="somatic-variation"></a>Somatic Variation
###How to create a WGS somatic-variation processing profile that drops the SV detection step ?

```
genome processing-profile list  somatic-variation
```
[[Images/processing_profile_tutorial/11.jpg]]

```
genome processing-profile describe 2762562
```
[[Images/processing_profile_tutorial/12.jpg]]

```
genome processing-profile create somatic-variation --based-on='2762562' --name 'wgs_somatic_variation_no_sv' --sv-detection-strategy ''
```
[[Images/processing_profile_tutorial/13.jpg]]

```
genome processing-profile list  somatic-variation
```
[[Images/processing_profile_tutorial/14.jpg]]

```
genome model somatic-variation list
```
[[Images/processing_profile_tutorial/15.jpg]]

```
genome model copy c0b6c1929cad485e94dab67f5131f4c5  name=hcc1395-somatic-wgs-no-sv processing_profile=name=wgs_somatic_variation_no_sv
genome model somatic-variation list
```
[[Images/processing_profile_tutorial/16.jpg]]
[[Images/processing_profile_tutorial/17.jpg]]

```
genome model build start hcc1395-somatic-wgs-no-sv
```
[[Images/processing_profile_tutorial/18.jpg]]

##<a name="rna-seq"></a>RNA-Seq
###How to create an rna-seq processing profile that uses additional CPUs for alignment and expression estimation ?
```
genome processing-profile list rna-seq
```
[[Images/processing_profile_tutorial/19.jpg]]

```
genome processing-profile describe 2762841
```
[[Images/processing_profile_tutorial/20.jpg]]

```
genome processing-profile create rna-seq  --based-on='2762841' --name 'rnaseq_faster' --read-aligner-params '-p 8 --bowtie-version=2.0.0-beta7' --expression-params '-p 8'
```
[[Images/processing_profile_tutorial/21.jpg]]

```
genome model rna-seq list
```
[[Images/processing_profile_tutorial/22.jpg]]

```
genome model copy hcc1395-normal-rnaseq-ds  name=hcc1395-normal-rnaseq-ds-faster processing_profile=name=rnaseq_faster
genome model rna-seq list
```
[[Images/processing_profile_tutorial/23.jpg]]
[[Images/processing_profile_tutorial/24.jpg]]

```
genome model build start hcc1395-normal-rnaseq-ds-faster
```
[[Images/processing_profile_tutorial/25.jpg]]