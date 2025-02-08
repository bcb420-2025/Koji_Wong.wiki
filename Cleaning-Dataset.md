# Assignment 1: Cleaning the Dataset

GEO Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE272061

TODO

Pre-preparation
- [ ] read paper
- [ ] understand how control and test data was obtained

Cleaning and preparing the data
- [ ] download data using GEOquery bioconductor package
- [ ] compute overview statistics to assess data quality for both control and test conditions
- [ ] map rows to HUGO gene symbols
- [ ] clean dataset, remove any outliers with measurement errors
- [ ] choose a normalization method
- [ ] normalize data

Report
- [ ] interpret and document data
- Why is the dataset of interest to you?
- What are the control and test conditions of the dataset?
- How many samples in each of the conditions of your dataset?
- Were there expression values that were not unique for specific genes? How did you handle these?
- Were there expression values that could not be mapped to current HUGO symbols?
- Were there any outliers in your dataset? How were they handled in the originating paper? How many outliers were removed?
- How did you handle replicates?
- What is the final coverage of your dataset?