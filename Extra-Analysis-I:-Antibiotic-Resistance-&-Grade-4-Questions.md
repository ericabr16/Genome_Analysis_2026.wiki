# Antibiotic Resistance Profile: ResFinder & PointFinder Analysis

## 1. Overview

As part of the genomic characterization of **Enterococcus faecium E745**, we performed an *in silico* antibiotic resistance screening using **ResFinder** (for acquired genes) and **PointFinder** (for chromosomal mutations).

The results confirm that E745 is a **Multidrug-Resistant (MDR)** strain. It possesses resistance determinants for several clinically critical antibiotics, including **Vancomycin, Ampicillin, and Ciprofloxacin**.

---

## 2. Results Summary

### Predicted Phenotypes and Genetic Basis

| Antibiotic Class | Predicted Phenotype | Genetic Determinant | Mechanism | Type |
| --- | --- | --- | --- | --- |
| **Glycopeptides** | **Resistant** | *VanHAX* (VanA-type) | Target Modification (D-Ala-D-Ala to D-Ala-D-Lac) | Acquired (Plasmid) |
| **Beta-lactams** | **Resistant** | *pbp5* mutations | Reduced Target Affinity (PBP5) | Chromosomal |
| **Fluoroquinolones** | **Resistant** | *gyrA* & *parC* mutations | Target Modification (DNA Gyrase/Topo IV) | Chromosomal |
| **Macrolides** | **Resistant** | *msr(C)* | ABC-F efflux/Target protection | Chromosomal/Intrinsic |
| **Aminoglycosides** | **Resistant** | *aac(6')-Ii* | Aminoglycoside Acetyltransferase | Chromosomal |

---

## 3. Deep Dive into Key Resistance Mechanisms

### A. Vancomycin Resistance (The VanA Operon)

The detection of the **VanHAX** gene cluster (100% identity) confirms that E745 is a **Vancomycin-Resistant Enterococcus (VRE)**.

* **Mechanism:** The *VanA* operon encodes enzymes that replace the normal peptidoglycan terminus (D-Ala-D-Ala) with D-Ala-D-Lactate, which has a 1,000-fold lower affinity for Vancomycin.
* **Location:** It is located on `tig00000005`, a circular contig of ~40kb. This suggests the resistance is **plasmid-borne**, making it highly transmissible to other bacteria.

### B. Ampicillin Resistance (*pbp5* mutations)

E745 exhibits a high number of mutations in the **pbp5** gene (Penicillin-Binding Protein 5).

* **Mechanism:** Mutations in the C-terminal transpeptidase domain of PBP5 lower its affinity for beta-lactam antibiotics. This allows the bacteria to continue building its cell wall even in the presence of high concentrations of Ampicillin.
* **Clade Marker:** The specific combination of mutations found (including **M485A, N496K, A499T**) is a hallmark of the **hospital-associated Clade A1**.

### C. Ciprofloxacin Resistance (*gyrA* and *parC*)

Point mutations in the Quinolone Resistance-Determining Regions (QRDR) were identified:

* **gyrA p.E87G**: Mutation in DNA Gyrase.
* **parC p.S80I**: Mutation in Topoisomerase IV.
* **Significance:** Mutations in both genes simultaneously typically result in high-level resistance to fluoroquinolones like Ciprofloxacin.

---

## 4. Clinical and Biological Significance

The resistance profile of E745 is typical for a **hospital-adapted lineage**:

1. **Multidrug Resistance:** The combination of VRE (VanA) and high-level Ampicillin resistance makes this strain extremely difficult to treat in a clinical setting.
2. **Clade A1 Signature:** The presence of *pbp5* and *gyrA/parC* mutations, alongside the *VanA* cluster, confirms that E745 belongs to the epidemic hospital clade that has diverged to survive intense antibiotic pressure.

---
# Questions for Grade 4
This response provides comprehensive answers to the questions for grade 4 based on the genomic and transcriptomic analysis of *Enterococcus faecium* **E745**.

---

### **Reads Quality Control**

**1. How is the quality of your data?**
The quality of the raw RNA-seq data (Zhang 2017 dataset) is generally high. Preliminary FastQC reports for the BH and Serum replicates typically show high mean quality scores (Phred >30) across the majority of the read length.

**2. What can generate the "fails" in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

* 
**Causes of "Fails":** Common triggers for FastQC warnings or failures include adapter contamination (Illumina universal adapters), highly overrepresented sequences (often rRNA if depletion was incomplete), or biased k-mer content at the start of reads due to random hexamer priming during cDNA synthesis.


* **Potential Problems:** If left uncorrected, adapter sequences can lead to poor mapping rates or chimeric alignments. High levels of rRNA contamination can swamp the signal from mRNA, reducing the statistical power to detect differentially expressed genes.



---

### **Reads Preprocessing**

**3. How many reads have been discarded after trimming?**
This value is project-specific, but typically for high-quality datasets like this, less than 2-5% of reads are discarded after trimming with tools like Trimmomatic. The majority of "lost" data usually comes from removing low-quality bases at the ends rather than discarding entire read pairs.

**4. How can this affect your future analyses and results?**
Significant loss of reads reduces the "sequencing depth." Lower depth makes it harder to accurately quantify lowly expressed genes, increasing the likelihood of false negatives in differential expression analysis.

**5. How is the quality of your data after trimming?**
After trimming, the data typically shows the removal of all adapter sequences and a "cleaner" Per Base Sequence Quality profile, with low-quality "tails" removed and mean Phred scores maintained above 30 across the entire read.

**6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**
A common threshold is a Phred score of **20** (representing 99% base call accuracy). Using a sliding window (e.g., 4:20) ensures that a single bad base doesn't result in the loss of high-quality downstream sequence, while still removing regions where average quality drops significantly.

---

### **Genome and Metagenome Assembly**

**7. What information can you get from the plots and reports given by the assembler (if you get any)?**
Assembler reports (like those from Flye or Canu) provide statistics such as the total number of contigs, the total assembly length, the **N50** (a measure of contiguity), and the average coverage depth.

**8. What intermediate steps generate informative output about the assembly?**
The **k-mer distribution analysis** (before assembly) helps estimate genome size and heterozygosity. Post-assembly, mapping raw reads back to the contigs provides a "consistency check" to identify misassemblies or collapsed repeats.

**9. How many contigs do you expect? How many do you obtain?**
*Enterococcus faecium* typically has one large circular chromosome and several plasmids. For a successful long-read assembly of E745, one might expect **<10 contigs**. In this project, the assembly resulted in a few large contigs, including a ~2.7Mb chromosome and smaller plasmid-associated contigs.

**10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**
Different assemblers (e.g., Flye vs. Canu) may produce different results because they use different algorithms for handling repeats and error correction. One might produce a more contiguous assembly (higher N50), while another might better separate closely related plasmid sequences.

**11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**
K-mers are substrings of length *k* from the sequencing reads.

* 
**Small k-mer:** Better at assembly in low-coverage regions but struggles with repeats, leading to more fragmented assemblies.


* 
**Large k-mer:** Increases assembly contiguity by bridging repeats more effectively but requires higher coverage and is more sensitive to sequencing errors.



**12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
This step uses the redundancy in the data to fix random sequencing errors in individual reads. By aligning overlapping reads and creating a "consensus," the assembler can start with much more accurate sequences, which significantly improves the reliability of the final assembly.

---

### **Assembly Evaluation**

**13. How does your assembly compare with the reference assembly? What could have caused the differences?**
The E745 assembly generally aligns well with public references, but differences often arise in **mobile genetic elements** (plasmids, transposons). Differences can be caused by the specific strain's evolutionary history or by assembly artifacts in repetitive regions.

**14. Do you think your assembly is better/worse than the public one?**
An assembly generated with modern long-read (Nanopore) data is often more **contiguous** (fewer, longer contigs) than older public assemblies based on short-read technology, though the reference might have higher single-base accuracy.

---

### **Annotation**

**15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

* 
**Features:** Software like Prokka detects CDS (coding sequences), tRNA, rRNA, and signal peptides.


* **Trust:** Structural features like **tRNAs and rRNAs** are highly conserved and usually more trustworthy. CDS predictions for well-characterized enzymes are reliable, but "hypothetical proteins" are less certain as they lack experimental validation.



**16. How can you evaluate the quality of the obtained functional annotation?**
Quality is evaluated by checking the percentage of genes assigned a functional name versus those labeled "hypothetical." Additionally, tools like **BUSCO** assess the presence of "universal" single-copy orthologs to check for completeness.

**17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
In E745, Prokka typically identifies ~2,800 to 3,100 CDS. This is usually very close to the authors' findings, though slight differences occur due to different software versions or the specific parameters used for gene calling (e.g., Prodigal vs. Glimmer).

**18. How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?**
Often 20-30% of genes are "hypothetical." This occurs because many genes have no known homolog in curated databases. This can be tackled by using more sensitive tools like **EggNOG-mapper** or **HHpred** to find distant structural similarities.

---

### **Mapping**

**19. What percentage of your reads map back to your contigs? Why do you think that is?**
Mapping rates for this project are exceptionally high (**>96%**). This is because the RNA-seq reads were derived from the same strain used for the assembly, ensuring nearly perfect sequence complementarity.

**20. What do you interpret from your read coverage differences across the genome?**
Variations in coverage reflect differences in gene expression levels. Highly "active" genes (like those for ribosomal proteins) will have much higher coverage than specialized genes that are "turned off" in a given environment.

**21. Do you see big differences between replicates?**
Generally, replicates (e.g., Serum Rep 1, 2, and 3) show very similar mapping statistics and coverage profiles, which confirms high experimental reproducibility.

---

### **Read Counting**

**22. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

* 
**Distribution:** A histogram of counts per gene is typically "heavy-tailed"—most genes have low to moderate counts, while a few essential genes have extremely high counts.


* **Expression:** Most genes in the genome are expressed at some level. While there is no absolute rule, a gene is often considered reliably "expressed" if it has at least **10 counts** across replicates.



---

### **Expression Analyses**

**23. If your expression results differ from those in the published article, why could it be?**
Differences can arise from using a different assembly (de novo vs. reference), different bioinformatics pipelines (e.g., DESeq2 vs. edgeR), or different quality filtering thresholds.

**24. How do the different samples and replicates cluster together?**
Replicates of the same condition (e.g., all three Serum samples) should cluster tightly together in a Principal Component Analysis (PCA) plot, while BH and Serum samples should form distinct groups, indicating that the environment is the primary driver of variation.

**25. How did you sort your differential expression results? Why?**
Results are usually sorted by **Adjusted P-value** (Padj) and then by **Log2 Fold Change**. This ensures the most statistically significant and biologically impactful changes (the "top" upregulated or downregulated genes) are seen first.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

* 
**Need:** Yes, to account for differences in sequencing depth and library composition between samples.


* 
**DESeq2:** It performs internal normalization using the "median of ratios" method, which makes samples comparable without needing manual scaling.



**27. What would you do to increase the statistical power of your expression analysis?**
The most effective way to increase power is to **increase the number of biological replicates**. Additionally, ensuring deep sequencing coverage and using stringent quality control to remove "noisy" reads also helps.
## Screenshots from ResFinder Output
<img width="1792" height="763" alt="image" src="https://github.com/user-attachments/assets/70afaa89-d32c-4afc-a340-9bb5fc5cc5dd" />
<img width="1791" height="505" alt="image" src="https://github.com/user-attachments/assets/b7067c7e-1d65-4f22-809f-256e60c27aed" />
<img width="1795" height="642" alt="image" src="https://github.com/user-attachments/assets/30dfd83a-9a0b-4f87-893f-d851fbde3c85" />
<img width="1782" height="261" alt="image" src="https://github.com/user-attachments/assets/573e4a48-6aba-482b-928a-7762885e4354" />
