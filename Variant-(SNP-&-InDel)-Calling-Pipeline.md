### Overview
Part of the Staphopia pipeline is variant discovery, both SNPs and InDels. [*Staphylococcus aures* N315](http://www.ncbi.nlm.nih.gov/nuccore/NC_002745.2) has been selected as the reference of choice when calling variants. Our pipeline makes use of a few programs (listed below), but the variants are determined by [GATK](https://www.broadinstitute.org/gatk/) developed by the [Broad Institute](http://www.broadinstitute.org). We have based our implementation of this pipeline on the [GATK Best Practices](https://www.broadinstitute.org/gatk/guide/best-practices) workflows.

### Programs used in the Variant Calling pipeline.

- [BWA v0.7.12](https://github.com/lh3/bwa/releases/tag/0.7.12)
    - mem
    - aln/samse
- [SAMtools v1.2](https://github.com/samtools/samtools/releases/tag/1.2)
    - view
- [Picard Tools v1.140](https://github.com/broadinstitute/picard/releases/tag/1.140)
    - SamFormatConverter
    - AddOrReplaceReadGroups
    - BuildBamIndex 
    - SortSam
- [GATK v3.4](https://github.com/broadgsa/gatk/releases/tag/3.4)
    - RealignerTargetCreator
    - IndelRealigner
    - UnifiedGenotyper
    - VariantFiltration
- [vcf-annotator](https://github.com/rpetit3/vcf-annotator)


### Step 1: Sequence Alignment to [*Staphylococcus aures* N315](http://www.ncbi.nlm.nih.gov/nuccore/NC_002745.2)
Reads from the input FASTQ file are aligned to a BWA index of N315. Depending on the average read length of the input sequences either *bwa mem* (>70bp) or *bwa aln* (<=70bp) is used. In both cases the reads are mapped as single-end reads, as the paired-end status is not always available.

##### Mean Read Length > 70bp: bwa mem


##### Mean Read Length <= 70bp: bwa aln/samse
```
bwa aln -e 10 -f OUTPUT_SAI -t NUM_CPUS REFERENCE INPUT_FASTQ
    -e INT    maximum number of gap extensions, -1 for disabling long gaps [-1]
    -f FILE   file to write output to instead of stdout 
    -t INT    number of threads

bwa samse -f OUTPUT_SAM REFERENCE INPUT_SAI INPUT_FASTQ
```

### Step 2: Mark Duplicates and Make Targeted Realignments
##### [Picard Tools - AddOrReplaceReadGroups](http://broadinstitute.github.io/picard/command-line-overview.html#AddOrReplaceReadGroups)

##### [Picard Tools - MarkDuplicates](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates)


### Step 3: Realign InDels
##### [GATK - RealignerTargetCreator](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_indels_RealignerTargetCreator.php)

##### [GATK - IndelRealigner](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_indels_IndelRealigner.php)


### Step 4: Recalibrate Bases

##### Sort SAM file


##### SAMTools View

### Step 5: Call Variants
##### [GATK - UnifiedGenotyper](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_genotyper_UnifiedGenotyper.php)

### Step 6: Filter and Annotate Variants