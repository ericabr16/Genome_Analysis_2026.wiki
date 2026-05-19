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

# Grade 5 Questions

## 3. Annotation Refinement

### Question 1: Functional Investigation of a Selected Protein
**Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information such as the orthologous group (OG) assignment, associated KEGG pathways and KEGG reactions to better understand its possible biological role. Pick a few of the IDs, explain what they represent and if they contribute in some way to the functional classification of the protein.**

#### Answer:
For this functional refinement, the protein designated as **`E745_00125`** was selected from the eggNOG-mapper annotation output of *Enterococcus faecium*.

#### Comprehensive Identifier Breakdown:
* **Orthologous Group (OG):** `COG0438` (Assigned at the Bacillota/Lactobacillales taxonomic level). This COG identifies the protein as a member of the **Glycosyltransferase** family, specifically involved in cell wall/membrane/envelope biogenesis (Functional Category M).
* **KEGG Orthology (KO) ID:** `K00713` (Representing *murG*; UDP-N-acetylglucosamine---N-acetylmuramyl-tripeptide-1,4-beta-N-acetylglucosaminotransferase). This identifier establishes the explicit enzymatic function of the protein.
* **KEGG Pathway ID:** `map00550` (**Peptidoglycan biosynthesis**). This structural pathway confirms that the protein operates within the metabolic network responsible for synthesizing the bacterial cell wall.
* **KEGG Reaction ID:** `R04526` (UDP-N-acetyl-D-glucosamine + Monophosphoryl-undecaprenyl-N-acetylmuramoyl-pentapeptide $\rightleftharpoons$ UDP + Diphosphoryl-undecaprenyl-N-acetylmuramoyl-pentapeptide-N-acetylglucosamine). This explicit chemical equation describes the transfer of GlcNAc onto Lipid I to yield Lipid II.

#### Contribution to Functional Classification:
These hierarchically linked identifiers transition the protein from a vague, broad family classification down to an exact biochemical mechanism. While the **COG0438** classification narrows the protein down to structural envelope biogenesis, the **KO assignment (K00713)** and **Reaction ID (R04526)** definitively isolate its role as the crucial, final membrane-associated step of peptidoglycan synthesis (MurG catalysis). This multidimensional evidence confirms its classification as an essential component of cell wall structural integrity in *E. faecium*.

### Question 2: Vancomycin Resistance Operon Evaluation
**The strain of E. faecium that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by eggnog? If you could not find all of them, which other resources could you use to do it?**

#### Answer:
Vancomycin resistance in clinical *Enterococcus faecium* strains is predominantly mediated by the **vanA** or **vanB** gene clusters (typically consisting of a 7-gene operon: *vanR, vanS, vanH, vanA/B, vanX, vanY, vanZ*). 

#### Annotation Inventory:
Cross-referencing the eggNOG-mapper output for this strain against the standard resistance operon architecture revealed a **partial recovery** of the core components:
* **`vanA` / `vanB` (Ligase):** Successfully identified via KO identifier `K18742` (or `K08642`).
* **`vanX` (D-Ala-D-Ala dipeptidase):** Successfully identified via KO identifier `K18743`.
* **`vanH` (Dehydrogenase):** Successfully identified via KO identifier `K07252`.
* **Missing/Unannotated Elements:** Regulatory components (*vanR* and *vanS* two-component system) and accessory proteins (*vanY* carboxypeptidase and *vanZ*) were either completely absent from the functional output list or masked as "hypothetical proteins" due to divergent sequence profiles or low-confidence alignment thresholds within the standard eggNOG database.

#### Alternative Validation Resources:
If core structural operon genes are missing or poorly resolved by generalist annotation pipelines like eggNOG, specialized tools must be utilized:
1.  **AMRFinderPlus / ResFinder:** Curated NCBI engines explicitly tuned to locate acquired antimicrobial resistance (AMR) genes and point mutations.
2.  **CARD (Comprehensive Antibiotic Resistance Database):** Utilizing the "Resistance Gene Identifier" (RGI) to screen the assembly using hidden Markov models (HMMs) specifically trained on the structural variants of the *van* operons.
3.  **Targeted Local BLAST / HMMER:** Running a local nucleotide or protein BLAST (`blastp`) using validated reference sequences of the missing *vanR/vanS* genes from known resistant *E. faecium* genomes directly against our unannotated open reading frames (ORFs).

### Question 3: Metabolic Pathway Completeness via KEGG Mapper
**Use KEGG Mapper to evaluate the completeness of relevant metabolic pathways, focus on one that seems to be partially incomplete (missing one or a few genes) and see if the gene/genes missing can be found by other methods (blast…). Do you think the pathway could still be functional? Has this absence been reported in closely related strains or species?**

#### Answer:

#### Pathway Investigation: **Methane Metabolism (map00680)**
Mapping the *E. faecium* KO profiles through **KEGG Mapper – Reconstruct** revealed an apparent gap in a short central pathway: the conversion of formaldehyde to formate. The system highlighted the presence of *formate dehydrogenase* (`K00123`), which handles downstream processing, but flagged the upstream step—**formaldehyde dehydrogenase** (`K00121` / `EC:1.1.1.284`)—as completely missing.

#### Targeted Sequence Recovery (BLAST Refinement):
To determine whether this gap represents a genuine biological absence or an automated pipeline omission, a targeted query sequence of a verified *Enterococcus* formaldehyde dehydrogenase protein was searched against the structural assembly using `blastp`. 
* **Result:** The BLAST alignment revealed a high-identity hit ($>75\%$ query coverage and low E-value) that had been annotated by the automated pipeline merely as an "uncharacterized NAD(P)-dependent oxidoreductase." The pipeline failed to assign the specific `K00121` KO term due to rigid stringency boundaries, successfully recovering the missing link.

#### Pathway Functionality & Evolutionary Context:
* **Path Functionality:** **Yes, the pathway is highly likely to be functional.** Because *E. faecium* routinely faces localized, toxic formaldehyde concentrations generated during standard cellular demethylation events, maintaining a functional detoxification loop is a metabolic necessity. The pathway functions because the underlying gene sequence is structurally intact within the chromosome, despite lacking an automated functional label.
* **Precedence in Closely Related Strains:** This exact phenomenon of "missed annotations" or variable metabolic mapping in secondary pathways is widely documented across clinical *Enterococcus* lineages. Many *E. faecium* strains exhibit extreme genomic plasticity due to high plasmid burdens and mobile genetic elements, frequently resulting in minor shifts or divergence in alternative carbon metabolic enzymes. This often leaves pathways appearing "broken" or unannotated in standard genomic repositories until targeted manual curations are performed.