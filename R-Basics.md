# R Basics
Course Journal for R Basics

# Setup and Packages
## Tasks
- [x] install R
- [x] install Rstudio
- [x] install Docker (done in docker tutorial)
- [x] run R in Docker (done in docker tutorial)
- [x] understand R packages

## Packages
- packages are a collection of code, documentation, and sample data
- easily extensible
- use package prefixes for clarity

```
# load packages
library(package)

# use package function
package::function()

# see all packages on device
> library()

# see which packages are loaded
> search()
 [1] ".GlobalEnv"        "tools:rstudio"     "package:stats"     "package:graphics"  "package:grDevices"
 [6] "package:utils"     "package:datasets"  "package:methods"   "Autoloads"         "package:base"   

# install packages
> install.packages("seqinr",repos="https://cran.rstudio.com/")  

# get help on command
?command
> ?install.packages

# get help with package
> library(help="seqinr")

# list package functions
> ls("package:seqinr")

# run function
> seqinr::a("Tyr")
[1] "Y"
```

Running the function `seqinr::words(3, c("A", "G", "C", "U"))` creates all 64 possible 3-letter combinations with the 4 characters.
```
> seqinr::words(3, c("A", "G", "C", "U"))
 [1] "AAA" "AAG" "AAC" "AAU" "AGA" "AGG" "AGC" "AGU" "ACA" "ACG" "ACC" "ACU" "AUA" "AUG" "AUC" "AUU" "GAA"
[18] "GAG" "GAC" "GAU" "GGA" "GGG" "GGC" "GGU" "GCA" "GCG" "GCC" "GCU" "GUA" "GUG" "GUC" "GUU" "CAA" "CAG"
[35] "CAC" "CAU" "CGA" "CGG" "CGC" "CGU" "CCA" "CCG" "CCC" "CCU" "CUA" "CUG" "CUC" "CUU" "UAA" "UAG" "UAC"
[52] "UAU" "UGA" "UGG" "UGC" "UGU" "UCA" "UCG" "UCC" "UCU" "UUA" "UUG" "UUC" "UUU"
```

Indexing a dataset
```
> data(aaindex, package="seqinr")
> aaindex$FASG890101
... output omitted, lots of data to index
> aaindex$FASG890101$H
[1] "FASG890101"
```

Check if we have package installed before running as script would be much slower
```
if (! requireNamespace("seqinr", quietly = TRUE)) {
    install.packages("seqinr")
}
```

## Script vs Console
- console: efficient, quick, but lose info after session
- for lab use script with comments, reproducible results

## R Syntax
Task 11
- [ ] try running commands in R console
