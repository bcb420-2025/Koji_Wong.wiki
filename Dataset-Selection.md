# Requirements for choosing a dataset
- short read RNASeq
- don't use raw data, should be aligned already
- types of parameters to consider:
    - number of samples
    - sample preparation
    - read depth (number sequence reads/sample)
    - read lengths (need to be able to identify transcript with certainty)
    - paired end vs single end reads, single is usually fine
- Requirements: in human and RNASeq
- Personal aspects to look for:
    - cancer
    - something with gut microbiome

# Searching on GEO
<img width="700" alt="image" src="https://github.com/user-attachments/assets/4e101c97-a14c-4c9e-9ef1-dbefc63f5b02" />

- searched for RNA-seq on GEO, filtered by:
    - organism: homo sapiens
    - study type: expression profiling by high throughput sequencing
    - publication date: within 1 year
    - supplementary files: default + TXT files
- found one dataset

<img width="677" alt="image" src="https://github.com/user-attachments/assets/0874291b-5822-4922-a6b8-0b936e07e944" />
- dataset was invalid due to only having raw data
- found one more dataset
- dataset was invalid due to not having enough duplicates
- added "rep 3" to search bar to help narrow down results with more replicates
- found a dataset for breast cancer "Elevated GRHL2 imparts plasticity in estrogen receptor positive breast cancer cells [RNA-seq]"
- dataset contains 15 samples with 5 replicates and 3 conditions (GFP negative, GFP positive, and negative control)

## Searching on GEO
- profiling by high throughput sequencing
- supplementary file
- organism: homo sapiens
- must have publication, check citation inside link
- sample count, eg. 5 to 1000
- publication date, recent is better

# RNASeq Analysis

## Alignment and Assembly
- FASTQ file with sequences and mapped to transcriptome
- takes a lot of time to align/assemble/process
- can obtain the raw files, but differential expression analysis we just need to know which tool they used

## Normalization and Filtering
- account for sample issues/technical biases
- normalize so different samples are on same page
- filtering: genes don't map properly, exclude them

## Quantification
- count how many short reads/transcripts associated with each gene

## RNA Seq Expression Analysis
- FASTQ File (already done) -> align/assemble (already done) -> quantify -> model
    - eg. RSEM, CuffLinks, MMSeq, HTSeq (HTSeq mostly used)
- can get more transcripts for a longer gene, want to normalize
- RPKM/FPKM reads/fragments per kilobase million
    - gets reads per gene but also read depth
- raw counts

## For assignment
- know whether they are raw counts/normalized
- find a dataset and clean it
- ensure identifiers are in correct format for downstream analysis
