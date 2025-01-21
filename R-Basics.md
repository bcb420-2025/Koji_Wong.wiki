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

# R Syntax
Task 11
- [ ] try running commands in R console

```
# Generate sequence
seq(from=2, to=6, by=2)
'''

## Vectors
v <- c(1, 2, 3, 4)
# accessing item by index
v[1]
1

# adding item
v[5] <- 5

# check length
length(v)
5
```

## Vector Operations

Doing operations on a vector applies to all in parallel
```
# parallel functions
> v + 1
2 3 4 5 6

# change dimension
( a <- 1:12 )
##  [1]  1  2  3  4  5  6  7  8  9 10 11 12
> dim(a) <- c(2,6)
> a
##      [,1] [,2] [,3] [,4] [,5] [,6]
## [1,]    1    3    5    7    9   11
## [2,]    2    4    6    8   10   12

# bind rows or columns
> a
     [,1] [,2] [,3] [,4] [,5] [,6]
[1,]    1    3    5    7    9   11
[2,]    2    4    6    8   10   12
> b <- 13:18
> rbind(a, b)
  [,1] [,2] [,3] [,4] [,5] [,6]
     1    3    5    7    9   11
     2    4    6    8   10   12
b   13   14   15   16   17   18

> cbind(a, c(99, 98))
     [,1] [,2] [,3] [,4] [,5] [,6] [,7]
[1,]    1    3    5    7    9   11   99
[2,]    2    4    6    8   10   12   98
```

## Data Frames
```
# load in data
( plasmidData <- read.table(
                    file.path("data_files","plasmidData.tsv"),
                    sep="\t",
                    header=TRUE,
                    stringsAsFactors = FALSE) )

# check data
objectInfo(plasmidData)

# number rows/cols
nrow(plasmidData)
ncol(plasmidData)

# Retrieve column
plasmidData[ ,2] # by index
plasmidData[ ,"Size"] # by name
plasmidData$Size

# Retrieve row
plasmidData["pBR322", ]
plasmidData[2, ]

# remove row
plasmidData[-2:-3, ] # only gets rows 1, 4, 5

# add new column
plasmidData$newCol <- plasmidData$Size + 1

```

## Lists
- do not care about type like data frames
- can store any object
- can be indexed like data frames

## Subsetting
```
# order returns indices in order of values, ordered by increasing values by default
PlasmidData[order(plasmidData$Size, ]
[1] 1 3 2

# grep returns indices in vector x that match pattern
grep("T", c("One", "Two", "Three"))
[1] 2 3

```

## if/else
```
if (cond1) {
    command
} 
else if (cond2) {
    command
} 
else {
    command
}
```

## conditional expressions
```
# expressions
! not
== equals
!= not equals
<
> 
<= leq
>= geq

# functions
* all - are all values in the set TRUE
* any - are any of the values in the set TRUE
* exists - does the object exist
* is.character - is the object of type character
* is.factor - is the object of type factor
* is.integer - is the object of type integer
* is.null - is the object null
* is.na - is the object NA
* is.nan - is the object infinite.
* is.numeric - is the object of type numeric
* is.unsorted - is the object sorted
* is.vector - is the object of type vector
```

## Loops
- use vectorized function when applicable rather than looping over rows of data frame (eg. sqrt(data)
```
# for-loops like python
for (i in 1:10) {
}

# while loops
while(cond1 && cond2) {
    code
}
```

## Functions
```
# get function implementation by typing fn name without parentheses
ifelse

# writing functions
fnName <- function(arg1, arg2) {
    # <documentation>
    result <- arg1 + arg2
    return(result)
}

```
