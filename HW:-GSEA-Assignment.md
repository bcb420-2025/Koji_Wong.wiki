# GSEA Assignment

## Questions

1. Explain the reasons for using each of the above parameters. geneset size determines how large the returned genesets are. By setting the max to 200 we get genesets that aren't too large and setting to 15 we have a higher floor for including genesets.
1. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
1. What is its pvalue, ES, NES and FDR associated with it.
1. How many genes in its leading edge?
1. What is the top gene associated with this geneset.

| Geneset  | ES | pvalue  | NES  | FDR | #genes leading edge | top gene | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| HALLMARK_EPITHELIAL MESENCHYMAL_TRANSITION (mesenchymal) | 0.86477774 | 0.0  | 2.5755174  | 0.0  | 81 | [FBN1](https://ensembl.org/Search/Results?q=FBN1) |
| HALLMARK_INTERFERON ALPHA_RESPONSE (immunoreactive)  | -0.8557666  | 0.0  | -2.9835997  | 0.0  | 79 - 21 = 58 | [GBP4](https://ensembl.org/Search/Results?q=GBP4) |

- [mesenchymal vs immuno rank fileLinks to an external site.](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab genesetLinks to an external site.](http://download.baderlab.org/EM_Genesets/) collection from January 1, 2025 containing GO biological process, no IEA and pathways.
- maximum geneset size of 200
- minimum geneset size of 15
- gene set permutation

## running GSEAPreranked
<img width="800" alt="image" src="https://github.com/user-attachments/assets/91b16959-9b24-41c7-bb89-568e5823dbdf" />

parameters for running

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d6dbfbe0-2680-4eb4-b709-5605563d544b" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/37cdabae-9ce2-485b-b0f4-5647bc86eb8f" />

top genesets for positive (mesenchymal)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/319e9b95-fa57-4112-b7fb-cd5d82717d41" />

Enrichment plot for top mesenchymal geneset

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c583a45a-06d7-4201-8750-954aa715ba99" />

Enrichment plot for top immunoreactive geneset

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f73e2542-b1fd-44fc-b6c7-97c9744b5ff6" />

top genesets for negative (immunoreactive)

