# Assignment 1: Cleaning the Dataset

GEO Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE272061

TODO

Pre-preparation
- [x] read paper
- [x] understand how control and test data was obtained

Cleaning and preparing the data
- [x] download data using GEOquery bioconductor package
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

## Getting the data
Downloaded data within R using GEOQuery Package
```
# Getting expression data
sfilenames = GEOquery::getGEOSuppFiles(data_set_geoid, fetch_files = FALSE)
# only have one file to download from GEO, choose the first
raw_data_file <- sfilenames$fname[1]
# file directory to store data in
download_dir <- file.path(getwd(), "data")
if (!dir.exists(download_dir)) {
  dir.create(download_dir)
}
file_path <- file.path(download_dir, data_set_geoid, raw_data_file)
if (!file.exists(file_path)) {
  GEOquery::getGEOSuppFiles(
    data_set_geoid,
    filter_regex = raw_data_file,
    baseDir = download_dir,
    fetch_files = TRUE
  )
}
```

Had to untar the downloaded file
```
# decompressing files
extract_path = file.path(download_dir, "extracted")
download_path = file.path(download_dir, "GSE272061", raw_data_file)
untar(download_path, exdir=extract_path)
```

Trying to read in the data, inside the tar file was the 15 sample data counts. Must aggregate these into a single table
- want to make columns control and rows the genes
- clean up by removing any genes without counts