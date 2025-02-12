# Assignment 1: Cleaning the Dataset

GEO Reference: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE272061

TODO

Pre-preparation
- [x] read paper
- [x] understand how control and test data was obtained

Cleaning and preparing the data
- [x] download data using GEOquery bioconductor package
- [x] compute overview statistics to assess data quality for both control and test conditions
- [x] map rows to HUGO gene symbols
- [x] clean dataset, remove any outliers with measurement errors
- [x] choose a normalization method
- [x] normalize data

Report
- [x] interpret and document data and answer questions below
- [x] Why is the dataset of interest to you?
- [x] What are the control and test conditions of the dataset?
- [x] How many samples in each of the conditions of your dataset?
- [x] Were there expression values that were not unique for specific genes? How did you handle these?
- [x] Were there expression values that could not be mapped to current HUGO symbols?
- [x] Were there any outliers in your dataset? How were they handled in the originating paper? How many outliers were removed?
- [ ] How did you handle replicates?
- [x] What is the final coverage of your dataset?

## Paper notes
- high levels of GRHL2 contribute to worse outcomes for patients with breast cancer tumours that express estrogen receptor (ER)
- high GRHL2 promotes both epithelial and mesenchymal phenotypes
- investigate effects of high levels of GRHL2 in ER-positive breast cancere cells, created an overexpression model in MCF7 cells in which GRHL2-GFP fusion protein produced upon induction with doxycycline (Dox)
- RNA-seq performed on GFP-positive, GFP-negative, and control cells not treated with Dox
- differential expression analysis performed with DESeq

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
- [x] want to make columns control and rows the genes
- [x] clean up by removing any genes without counts

Removed low count genes using simple R.
```
cat(sprintf("Number of genes before filtering: %s", nrow(count_matrix)))
sample_type_dt <- data.table::data.table(count_matrix)
min_num_samples <- 16
# Calculate row sums
row_sums <- rowSums(count_matrix)
# Filter rows where row sums are greater than or equal to 20
filtered_dataset <- count_matrix[row_sums > min_num_samples, ]
cat(sprintf("Number of genes after filtering low counts: %s", nrow(filtered_dataset)))
```

Got the data from each sample file individually and aggregated all relevant count data
```
# List all .gz files in the directory
gz_files <- list.files(extracted_dir, pattern = "\\.gz$", full.names = TRUE)
# Initialize a list to store the last columns
last_columns <- list()
row_names <- NULL
# Loop through each .gz file
for (file in gz_files) {
  # Print the current file being processed
  cat("Processing file:", file, "\n")
  
  # Read the .gz file
  data <- tryCatch(
    {
      read.table(gzfile(file), header = TRUE, sep = "\t", stringsAsFactors = FALSE)
    },
    error = function(e) {
      cat("Error reading file:", file, "\n")
      cat("Error message:", e$message, "\n")
      return(NULL)
    }
  )
  # Skip if the file couldn't be read
  if (is.null(data)) {
    next
  }
  # Check if the data has at least one column
  if (ncol(data) > 0) {
    # Extract the last column
    last_column <- data[, ncol(data)]
    
    # Extract the file name without path and extension
    file_name <- tools::file_path_sans_ext(basename(file))
    
    # Clean up the file name to match the p{number}-{condition} format
    # Eg: "GSM123_p8-GFPnegative.counts" -> "p8-GFPnegative"
    col_name <- sub("^[^_]*_", "", file_name)
    col_name <- sub("\\.counts\\.txt$", "", col_name)
    
    # Store the last column in the list, using the cleaned-up name as the key
    last_columns[[col_name]] <- last_column
    
    # Store the row names (only once, assuming all files have the same row names)
    if (is.null(row_names)) {
      row_names <- data[, "Geneid"]
    }
    
  } else {
    cat("File has no columns:", file, "\n")
  }
}
max_length <- max(sapply(last_columns, length))
last_columns <- lapply(last_columns, function(col) {
  if (length(col) < max_length) {
    c(col, rep(NA, max_length - length(col)))
  } else {
    col
  }
})
count_matrix <- do.call(cbind, last_columns)
# Convert to a data frame
count_matrix <- as.data.frame(count_matrix)
# Add row names to the data frame
rownames(count_matrix) <- row_names

# Printing out the data
cat(
  c(
    sprintf("Summary of Count Matrix"),
    sprintf("number of genes: %d", nrow(count_matrix)),
    sprintf("number of conditions: %d", ncol(count_matrix))
  ),
  sep='\n'
)

# Check if any row names are duplicated
if (anyDuplicated(rownames(count_matrix)) == 0) {
  print("All row names are unique.")
} else {
  print("There are duplicate row names.")
}
```
## Cleaning our data
- remove genes with low counts
- edgeR protocol recommends genes filtered out if they can't be expressed in all samples for any of the conditions


## Normalizing the Data
Normalization is an important step in data analysis which can drastically impact downstream results. We have to ensure that data fits with the assumptions of normalization methods.

### Trimmed Means of M-values (TMM)
- implemented in edgeR
- based on hypothesis that most genes are not differentially expressed
- sample based, compares 2 samples together

### Relative Log Expression (RLE)
- implemented in DESeq
- based on hypothesis that most genes are not differentially expressed too
- gene based, compares across a gene

Normalized our data using TMM with the edgeR package
```
# Create a DGEList object, make sure we use a matrix
dge <- edgeR::DGEList(counts = as.matrix(filtered_dataset))
# Calculate TMM normalization factors
dge <- edgeR::calcNormFactors(dge, method = "TMM")
# Get normalized counts per million (log2-transformed)
normalized_counts <- edgeR::cpm(dge, log = TRUE)
# Convert to a data frame
normalized_df <- as.data.frame(normalized_counts)
```

Used biomart to map genes to symbols
```
```{r eval=TRUE, message=FALSE}
# Mapping our data to gene symbols
ensembl <- biomaRt::useMart("ensembl")

datasets <- biomaRt::listDatasets(ensembl)
knitr::kable(head(datasets[grep(datasets$dataset,
                                pattern="sapiens"),]), format="html")
# Use homo sapiens gene ensembl dataset
ensembl <- biomaRt::useDataset("hsapiens_gene_ensembl", mart=ensembl)
# Want to get attributes gene Ids and HGNC symbols
genes <- unique(rownames(normalized_df))
# Remove any version numbers
genes <- gsub("\\..*", "", genes)
# Check if we have already processed data, very expensive task
conversion_stash <- "id_conversion.rds"
if (file.exists(conversion_stash)) {
  id_conversion <- readRDS(conversion_stash)
} else {
  id_conversion <- biomaRt::getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = genes,
    mart = ensembl
  )
  saveRDS(id_conversion, conversion_stash)
}
```
```