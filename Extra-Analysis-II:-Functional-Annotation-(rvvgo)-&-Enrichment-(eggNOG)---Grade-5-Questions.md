# Functional Enrichment (rvvgo)
After identifying the differentially expressed (DE) genes using DESeq2, I performed a functional enrichment analysis to move beyond simple gene lists and understand the higher-level biological pathways affected in Enterococcus faecium. This was achieved by annotating the genome with eggNOG-mapper and visualizing the results using the rrvgo package in R.

## 1. Functional Annotation with eggNOG-mapper
To assign biological functions to the locus tags (e.g., IBPFAHIO_03155), I used the eggNOG-mapper (v2.1.12) tool.

* **Workflow:** I utilized the Galaxy Europe platform to process the protein sequences (.faa file) from my assembly.

* **Search Parameters:** I used the DIAMOND search mode for high-throughput alignment against the eggNOG database. The taxonomic scope was restricted to Bacteria to ensure the most relevant orthologs were used for mapping.

* **Results:** The primary output was a tabular file containing Gene Ontology (GO) terms. These terms provide a standardized vocabulary for describing the biological processes, molecular functions, and cellular components associated with each gene.

## 2. Bioinformatic Processing in R
The raw annotation data required significant cleaning and restructuring before it could be used for pathway visualization.

### Data Integration
I merged the functional annotations with the statistical results from DESeq2. Because DESeq2 stores gene IDs as row names, I first moved them into a dedicated locus_tag column to allow the two datasets to be combined into a single data frame:
 
```bash
res_df <- as.data.frame(res_sig)
res_df$locus_tag <- rownames(res_df)
final_map <- merge(res_df, egg_anno, by = "locus_tag")
```

### Expanding One-to-Many Mappings
A single protein often has multiple functions. In the eggNOG output, these are listed as comma-separated GO terms. I used the tidyr package to "expand" these terms so that every Gene-GO pair had its own row, which is a requirement for the rrvgo input format:

```bash
final_long <- separate_rows(final_map, go_terms, sep = ",")
```

## 3. Redundancy Reduction with rrvgo
Enrichment analyses often produce redundant results where many similar terms describe the same process. To solve this, I used the rrvgo package to cluster the 858 identified GO terms into meaningful "parent" categories.

* **Semantic Similarity:** I calculated how closely related the GO terms were using the Rel (Relevance) method within the Biological Process (BP) ontology.

* **Scoring:** Each GO term was assigned a score based on the -log10(padj) from my DESeq2 analysis. This ensured that the most statistically significant pathways were emphasized in the final plots.

* **Thresholding:** I applied an aggressive clustering threshold (0.9). This forced the software to group the hundreds of granular terms into a smaller number of distinct, interpretable functional blocks.

## 4. Visualizations and Significance
### Treemap Analysis
The treemap is the central visualization of this analysis. Each rectangle represents a cluster of related biological processes.

* **Box Size:** The area represents the significance of the pathway; larger boxes indicate more dominant biological shifts in the data.

* **Coloring:** Groups of boxes with the same color belong to the same "super-category."

* **Significance:** This plot revealed that the E. faecium response was heavily concentrated in specific areas such as transmembrane transport, organic acid metabolism, and cell wall organization.

<img width="765" height="640" alt="rrvgo_plot_1" src="https://github.com/user-attachments/assets/8873faa0-6484-4589-aaaa-0dbd78a03103" />

<img width="765" height="640" alt="rrvgo_plot_2" src="https://github.com/user-attachments/assets/a0cf7da7-c9b6-4562-8da1-5c891b92b367" />

<img width="765" height="640" alt="rrvgo_plot_3" src="https://github.com/user-attachments/assets/63e20719-a869-459e-8856-f03ec11acc3c" />

### Semantic Scatterplot
The scatterplot visualizes the "semantic space" of the DE genes.

* **Clusters:** GO terms that are functionally similar appear closer together on the X and Y axes.

* **Significance:** The presence of tight, distinct clusters indicates that the transcriptional response in E. faecium is highly coordinated. It proves that the experiment triggered specific biological "programs" rather than a random fluctuation of genes.

<img width="765" height="640" alt="rrvgo_scatterplot" src="https://github.com/user-attachments/assets/414d83e1-2675-46ba-bcaf-15ae8f07f14f" />

# Conclusion
This pipeline successfully translated a list of locus tags and p-values into a biological narrative. By reducing the complexity of nearly 900 functional terms into a clear hierarchy, I was able to pinpoint the exact metabolic and structural adaptations E. faecium underwent during the experiment.
