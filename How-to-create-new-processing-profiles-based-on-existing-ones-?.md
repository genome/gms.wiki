[IN PROGRESS]
## How to create a reference-alignment processing profile with modified read aligner parameters.
```
genome processing-profile list
genome processing-profile list reference-alignment
```
```
genome processing-profile create reference-alignment --based-on=2635769 --name refalign-test --read-aligner-params="-t 10 -q 5::"
genome processing-profile list reference-alignment
```
```
genome model list
```
```
genome model copy 2891377997 name=refalign-hcc1395-faster processing_profile=name=refalign-test
```
```
genome model build start refalign-hcc1395-faster
```

##Create a WGS somatic-variation processing profile that drops the SV detection step

genome processing-profile list  somatic-variation

genome processing-profile describe 2762562

genome processing-profile create reference-alignment --based-on=2635769 --name refalign-test --read-aligner-params="-t 10 -q 5::"

##Create an rna-seq processing profile that uses additional CPUs for alignment and expression estimation