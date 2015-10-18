### Overview
Part of the Staphopia pipeline is variant discovery, both SNPs and InDels. [*Staphylococcus aures* N315](http://www.ncbi.nlm.nih.gov/nuccore/NC_002745.2) has been selected as the reference of choice when calling variants. Our pipeline makes use of a few programs (listed below), but the variants are determined by [GATK](https://www.broadinstitute.org/gatk/) developed by the [Broad Institute](http://www.broadinstitute.org). We have based our implementation of this pipeline on the [GATK Best Practices](https://www.broadinstitute.org/gatk/guide/best-practices) workflows, with the exceptions of a few modifications (base recalibration).

### Programs used in the Variant Calling pipeline.

- [BWA v0.7.12](https://github.com/lh3/bwa/releases/tag/0.7.12)
    - mem
    - aln/samse
- [Picard Tools v1.140](https://github.com/broadinstitute/picard/releases/tag/1.140)
    - AddOrReplaceReadGroups
    - MarkDuplicates
- [GATK v3.4](https://github.com/broadgsa/gatk/releases/tag/3.4)
    - RealignerTargetCreator
    - IndelRealigner
    - HaplotypeCaller
    - VariantFiltration
- [vcf-annotator](https://github.com/rpetit3/vcf-annotator)

### Step 1: Alignment against [*Staphylococcus aures* N315](http://www.ncbi.nlm.nih.gov/nuccore/NC_002745.2)
Reads from the input FASTQ file are aligned to a BWA index of N315. Depending on the average read length of the input sequences either *bwa mem* (>70bp) or *bwa aln* (<=70bp) is used. In both cases the reads are mapped as single-end reads, as the paired-end status is not always available.

##### Mean Read Length > 70bp: bwa mem
```
bwa mem -M -t {NUM_CPUS} {REFERENCE} {INPUT_FASTQ} > {OUTPUT_SAM}
    -M        Mark shorter split hits as secondary (for Picard compatibility).
    -t INT    Number of threads
```

##### Mean Read Length <= 70bp: bwa aln/samse
```
bwa aln -f {OUTPUT_SAI} -t {NUM_CPUS} {REFERENCE} {INPUT_FASTQ}
    -f FILE   File to write output to instead of stdout 
    -t INT    Number of threads

bwa samse -f OUTPUT_SAM {REFERENCE} {INPUT_SAI} {INPUT_FASTQ}
```

### Step 2: Mark Duplicates
##### [Picard Tools - AddOrReplaceReadGroups](http://broadinstitute.github.io/picard/command-line-overview.html#AddOrReplaceReadGroups)
```
java -Xmx4g -jar AddOrReplaceReadGroups \
    INPUT={INPUT_SAM} \
    OUTPUT={SORTED_BAM} \
    SORT_ORDER=coordinate \
    RGID='GATK' \
    RGLB='GATK' \
    RGPL='Illumina' \
    RGSM='GATK' \
    RGPU='GATK' \
    VALIDATION_STRINGENCY=LENIENT
```
##### [Picard Tools - MarkDuplicates](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates)
```
java -Xmx4g -jar MarkDuplicates \
    INPUT={SORTED_BAM} \
    OUTPUT={DEDUPED_BAM} \
    METRICS_FILE={METRICS_FILE} \
    ASSUME_SORTED=true \
    REMOVE_DUPLICATES=false \
    VALIDATION_STRINGENCY=LENIENT
```

### Step 3: Realign InDels
##### [GATK - RealignerTargetCreator](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_indels_RealignerTargetCreator.php)
```
java -Xmx4g -jar GenomeAnalysisTK.jar -T RealignerTargetCreator \
    -R {REFERENCE} \
    -I {DEDUPED_BAM} \
    -o intervals.list
```

##### [GATK - IndelRealigner](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_indels_IndelRealigner.php)
```
java -Xmx4g -jar GenomeAnalysisTK.jar -T IndelRealigner \
    -R {REFERENCE} \
    -I {DEDUPED_BAM} \
    -o {REALIGNED_BAM} \
    -targetIntervals intervals.list                             
```

### Step 4: Recalibrate Bases
Due to a few requirements (known variant sites and minimum number of base pairs) we have opted to skip this step in the GATK Best Practices workflow.

### Step 5: Call Variants
##### [GATK - HaplotypeCaller](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_haplotypecaller_HaplotypeCaller.php)
```
java -Xmx4g -jar GenomeAnalysisTK.jar -T HaplotypeCaller \
    -R {REFERENCE} \
    -I {REALIGNED_BAM} \
    -o {OUTPUT_VCF} \
    -ploidy 1 \
    -stand_call_conf 30.0 \
    -stand_emit_conf 10.0 \
    -rf BadCigar 
```

### Step 6: Filter Variants
##### [GATK - VariantFiltration](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_filters_VariantFiltration.php)
```
java -Xmx4g -jar GenomeAnalysisTK.jar -T VariantFiltration \
    -R {REFERENCE} \
    -V {INPUT_VCF} \
    -o {FILTERED_VCF} \
    --clusterSize 3 \
    --clusterWindowSize 10 \
    --filterExpression 'DP < 9 && AF < 0.7' \
    --filterName 'Fail' \
    --filterExpression 'DP > 9 && AF >= 0.7 && AF < 0.95' \
    --filterName 'Pass' \
    --filterExpression 'DP > 9 && AF >= 0.95' \
    --filterName 'SuperPass' \
    --filterExpression 'QUAL < 20' \
    --filterName 'Low Quality' \
    --filterExpression 'GQ < 20' \
    --filterName 'Low GQ' 
```

### Step 7: Annotate Variants
##### [VCF-Annotator](https://github.com/rpetit3/vcf-annotator)
```
vcf_annotator --gb {REFERENCE_GENBANK} --vcf {FILTERED_VCF} > {ANNOTATED_VCF}
```
