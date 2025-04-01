# A3 - Dataset Pathway and Network Analysis

Part 1
- [x] What method did you use? What genesets did you use? Make sure to specify versions and cite your methods. Summarize your enrichment results.
- [x] How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?

Part 2

- [x] Create an enrichment map - how many nodes and how many edges in the resulting map? What thresholds were used to create this map? Make sure to record all thresholds. Include a screenshot of your network prior to manual layout.
- [x] Annotate your network - what parameters did you use to annotate the network. If you are using the default parameters make sure to list them as well.
- [x] Make a publication ready figure - include this figure with proper legends in your notebook.
- [x] Collapse your network to a theme network. What are the major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?


Part 3
- [x] Do the enrichment results support conclusions or mechanism discussed in the original paper? How do these results differ from the results you got from Assignment #2 thresholded methods
- [x] Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your result?
- [x] Add a post analysis to your main network using specific transcription factors, microRNAs or drugs. Include the reason why you chose the specific miRs, TFs or drugs (i.e publications indicating that they might be related to your model). What does this post analysis show?


## Enrichment Map Analysis
- network of pathways as nodes and similar proteins as edges
- can compare upregulated vs downregulated networks

## GSEA
- gsea with min 15, max 200 and 1000 permutations.
```
  command <- paste("",gsea_jar,  
                   "GSEAPreRanked -gmx", dest_gmt_file, 
                   "-rnk" ,file.path(working_dir,rnk_file), 
                   "-collapse false -nperm 1000 -scoring_scheme weighted", 
                   "-rpt_label ",analysis_name,
                   "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
                   " -set_min 15 -zip_report false ",
                   " -out" ,output_dir, 
                   " > gsea_output.txt",sep=" ")
  system(command)
```
## Cytoscape
- created theme network using autoannotate summarize network
![image](https://github.com/user-attachments/assets/a8d2be56-50b7-4b74-a065-8bdf58efc4c2)

- created the following network using auto annotate
<img width="587" alt="image" src="https://github.com/user-attachments/assets/8d7a16bd-1c4e-4b1b-8cd7-efc6a57dfa16" />

- added the following apps for enrichment map analysis
<img width="410" alt="image" src="https://github.com/user-attachments/assets/dc46aef9-0141-47dc-a3f5-3f300695fc0d" />

- open-source network analysis tool
- can download apps in cytoscape app store
- basic navigation from lecture cytoscape tutorial 2
![image](https://github.com/user-attachments/assets/74359a9b-2a61-4654-b06f-8e50805077b6)
