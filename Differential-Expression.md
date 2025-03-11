# A2 - Differential Expression

## TODO
### Differential Gene Expression
- [x] Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?
- [x] Multiple hypothesis testing - correct your p-values using a multiple hypothesis correction method. Which method did you use? And Why? How many genes passed correction?
- [x] Show the amount of differentially expressed genes using an MA Plot or a Volcano plot. Highlight genes of interest.
- [x] Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.
- [x] Make sure all your figures have proper heading and labels. Every figure included in the report should have a detailed figure legend

### Thresholded over-representation analysis
- [x] Which method did you choose and why?
- [x] What annotation data did you use and why? What version of the annotation are you using?
- [x] How many genesets were returned with what thresholds?
- [x] Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?
- [x] Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
- [ ] If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

### Interpretation
- [ ] Do the over-representation results support conclusions or mechanism discussed in the original paper?
- [ ] Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results.

# Lectures
Packages to store data
- limma, edgeR, DeSeq2

edgeR
- uses negative binomial distribution to score data
- models to use:
    - exactTest - for models with one factor
    - Quasi likelihood - used for more complicated models, good for bulk RNASeq experiments
```
d = DGEList(counts=filtered_data_matrix, group=sample_type$tumor type)
```

1. Estimate dispersion
```
d <- estimateDisp(d, model_design)
```
2. Fit model
```
fit <- glmQLFit(d, model_design)
```
3. Calculate differential expression using Quasi likelihood model
```
qlf.primary_vs_recurrent <- glmQLFTest(fit, coef="sample_type$tumor typeRecurrent")
kable(topTags(qlf.primary_vs_recurrent), type="html", row.names=TRUE)
```
4. Get results

```
qlf_output_hits <- topTags(qlf.primary_vs_recurrent, sort.by = "PValue", n = nrow(normalized_count_data))
```
5. Check how many genes pass p-value threshold and correction
Tested with limma patient + condition and edgeR
Limma:
```
[1] "Number of genes with p > 0.05: 2343"
[1] "Number of genes that pass correction: 1"
```

In contrast, edgeR:
```
> length(which(qlf_output_hits$table$PValue < 0.05))
[1] 1683
> length(which(qlf_output_hits$table$FDR < 0.05))
[1] 167
```

so interestingly, less genes pass p-value threshold but more pass correction with edgeR.