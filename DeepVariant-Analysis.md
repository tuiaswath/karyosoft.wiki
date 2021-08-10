## Introduction

* Deep Variant can learn to call variants in a variety of sequencing technologies and experimental designs, from deep whole genomes from 10X Genomics to Ion Ampliseq exomes.
* The pre-built model that ships with DeepVariant generalizes across genome builds and other mammalian species, thus allowing for non-human sequencing projects to benefit from the wealth of human ground truth data.
* The widely-used GATK uses logistic regression to model base errors, hidden Markov models to compute read likelihoods, and naive Bayes classification to identify variants.
* These techniques allow the GATK to achieve high but still imperfect accuracy on the Illumina sequencing platform 3,4.
* Deep Variant is robust to changes in sequencing depth, preparation protocol, instrument type, genome build, and even mammalian species.
* We can either call the existing deep variant base model or train a model on top of the base model and call it. 

## DeepVariant Variant Calling Pipeline

![ Stages of DeepVariant Variant Calling](https://raw.githubusercontent.com/tuiaswath/karyosoft/main/DeepVariant.svg)

### 1. make_examples
* make_examples consumes sequence reads and the reference genome to create TensorFlow examples for evaluation with our deep learning models. 
* It supports sharding of the input files thus allowing multiple shards to be processed simultaneous. 
* It also supports parsing specific regions identified by the chromosome ids or the indices of the bases (--regions chr20:10,000,000-11,000,000)
* When running in training mode the truth_vcf and confident_regions arguments should point to VCF and BED files containing the true variants and regions where we are confident in our calls
### 2. call_variants
* call_variants consume TFRecord file(s) of tf.Examples protos created by make_examples and a deep learning model checkpoint and evaluates the model on each example in the input TFRecord file. 
* It can make use of multiple cores, but scaling is sub-linear
* The output here is a TFRecord of CallVariantsOutput protos. It is not the full output as in the VCF file yet. The numbers are just field numbers in the data structure.

### 3. postprocess_variants

* postprocess_variants reads all of the output TFRecord files from call_variants, sorts them, combines multi-allelic records, and writes out a VCF file
* When gVCF output is requested, it also outputs a gVCF file which merges the VCF with the non-variant sites

![DeepVariant Variant Calling Flowchart](https://github.com/tuiaswath/karyosoft/blob/main/DeepVariant%20Variant%20Calling%20Flowchart.png)

***

**Example command for Variant Calling using DeepVariant**

```
BIN_VERSION="1.1.0"
docker run \
  -v "/mnt/disks/snpvariant/deepvariant/input":"/input" \
  -v "/mnt/disks/snpvariant/deepvariant/output":"/output" \
  google/deepvariant:"${BIN_VERSION}" \
  /opt/deepvariant/bin/run_deepvariant \
  --model_type=WGS \ **Replace this string with exactly one of the following [WGS,WES,PACBIO,HYBRID_PACBIO_ILLUMINA]**
  --ref=/input/GRCh38.fasta \
  --reads=/input/SRR098401.bam \
  --output_vcf=/output/output.vcf.gz  \
  --output_gvcf=/output/output.g.vcf.gz  \
  --call_variants_extra_args="use_openvino=true" \ **Optional. Setting this will use OpenVINO on Intel CPUs, which empirically reduces call_variants runtime by 15%-25%.
  --num_shards=$(nproc) \ **This will use all your cores to run make_examples. Feel free to change.**
  --logging_dir=/output/logs **Optional. This saves the log output for each stage separately.
```
## DeepVariant Pre-built Data Models

All the number of examples is from the current version of **r1.1** of DeepVariant as of **07/12/2021**. All referenced to **Coriell university datasets**.

### Whole Genome Sequence (WGS) Model

 &nbsp;&nbsp;&nbsp;&nbsp;It is trained with **388,337,190** variant calls from the following genomes samples:

* 12 Samples of HG001 - [NA12878](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA12878&Product=DNA)
* 3 Samples of HG002 - [NA24385](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24385&Product=DNA)
* 3 Samples of HG004 - [NA24149](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24149&Product=DNA)
* 3 Samples of HG005 - [NA24631](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24631&Product=DNA)
* 3 Samples of HG006 - [NA24694](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24694&Product=DNA)
* 3 Samples of HG007 - [NA24695](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24695&Product=DNA)

### Whole Exome Sequence (WES) Model

  &nbsp;&nbsp;&nbsp;&nbsp;It is trained with **13,450,688** variant calls from the following exome samples:

* 41 Samples of HG001 - [NA12878](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA12878&Product=DNA)
* 9 Samples of HG002 - [NA24385](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24385&Product=DNA)
* 6 Samples of HG004 - [NA24149](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24149&Product=DNA)
* 12 Samples of HG005 - [NA24631](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24631&Product=DNA)
* 9 Samples of HG006 - [NA24694](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24694&Product=DNA)
* 9 Samples of HG007 - [NA24695](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24695&Product=DNA)

### PacBio HiFi

 &nbsp;&nbsp;&nbsp;&nbsp;It is trained with **569,225,616** variant calls from the following genome samples:

* 1 Samples of HG001 - [NA12878](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA12878&Product=DNA)
* 9 Samples of HG002 - [NA24385](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24385&Product=DNA)
* 2 Samples of HG004 - [NA24149](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24149&Product=DNA)
* 1 Samples of HG005 - [NA24631](https://www.coriell.org/0/Sections/Search/Sample_Detail.aspx?Ref=NA24631&Product=DNA)

## Blog by Google
[Technical Improvements in DeepVariant v1.0 and Training a Hybrid model](https://ai.googleblog.com/2020/09/improving-accuracy-of-genomic-analysis.html)

## Training Data
The [Genome in a Bottle](https://www.nist.gov/programs-projects/genome-bottle) consortium from the [National Institute of Standards and Technology (NIST)](https://www.nist.gov/) creates gold-standard samples with known variants covering the regions of the genome. These are used as labels to train DeepVariant. Using long-read technologies the Genome in a Bottle expanded the set of confident variants, increasing the regions described by the standard set from 85% of the genome to 92% of it.

[Data Directory of Genome in a Bottle](https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/)

### Human Genome Data
* [AshkenazimTrio](https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/)
* [ChineseTrio](https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/ChineseTrio/)
* [NA12878](https://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/NA12878/)

The Vcf files that is used to train the deepvariant model is located inside the folders mentioned above.
