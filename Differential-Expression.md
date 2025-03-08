# A2 - Differential Expression

# Lectures
Packages to store data
- limma, edgeR, DeSeq2

limma
- uses linear models to define differential expression
- use MDSplot to look at how samples are clustering
- eg. patient can be an important factor in clustering
```
# create a model
model_design <- model.matrix(~sample_type$tumor type)
model_design[1:5,]
```