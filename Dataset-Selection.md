# Choosing a dataset
- short read RNASeq
- types of parameters to consider:
    - # samples
    - sample preparation
    - read depth (number sequence reads/sample)
    - read lengths (need to be able to identify transcript with certainty)
    - paired end vs single end reads, single is usually fine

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
<img width="961" alt="image" src="https://github.com/user-attachments/assets/d1f0a675-94dd-4c52-b16c-1cd3f26946d6" />

    - eg. RSEM, CuffLinks, MMSeq, HTSeq (HTSeq mostly used)
- can get more transcripts for a longer gene, want to normalize
- RPKM/FPKM reads/fragments per kilobase million
    - gets reads per gene but also read depth
- raw counts

# For assignment
- know whether they are raw counts/normalized
- find a dataset and clean it
- ensure identifiers are in correct format for downstream analysis
