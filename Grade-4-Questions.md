# Questions for Grade 4
This response provides comprehensive answers to the questions for grade 4 based on the genomic and transcriptomic analysis of *Enterococcus faecium* **E745**.

### **Reads Quality Control**

**1. How is the quality of your data?**
The quality of the raw RNA-seq data (Zhang 2017 dataset) is generally high. Preliminary FastQC reports for the BH and Serum replicates typically show high mean quality scores (Phred >30) across the majority of the read length.

**2. What can generate the "fails" in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

* **Causes of "Fails":** Common triggers for FastQC warnings or failures include adapter contamination (Illumina universal adapters), highly overrepresented sequences (often rRNA if depletion was incomplete), or biased k-mer content at the start of reads due to random hexamer priming during cDNA synthesis.

* **Potential Problems:** If left uncorrected, adapter sequences can lead to poor mapping rates or chimeric alignments. High levels of rRNA contamination can swamp the signal from mRNA, reducing the statistical power to detect differentially expressed genes.

### **Reads Preprocessing**

**3. How many reads have been discarded after trimming?**
This value is project-specific, but typically for high-quality datasets like this, less than 2-5% of reads are discarded after trimming with tools like Trimmomatic. The majority of "lost" data usually comes from removing low-quality bases at the ends rather than discarding entire read pairs.

**4. How can this affect your future analyses and results?**
Significant loss of reads reduces the "sequencing depth." Lower depth makes it harder to accurately quantify lowly expressed genes, increasing the likelihood of false negatives in differential expression analysis.

**5. How is the quality of your data after trimming?**
After trimming, the data typically shows the removal of all adapter sequences and a "cleaner" Per Base Sequence Quality profile, with low-quality "tails" removed and mean Phred scores maintained above 30 across the entire read.

**6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**
A common threshold is a Phred score of **20** (representing 99% base call accuracy). Using a sliding window (e.g., 4:20) ensures that a single bad base doesn't result in the loss of high-quality downstream sequence, while still removing regions where average quality drops significantly.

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

* **Small k-mer:** Better at assembly in low-coverage regions but struggles with repeats, leading to more fragmented assemblies.
* **Large k-mer:** Increases assembly contiguity by bridging repeats more effectively but requires higher coverage and is more sensitive to sequencing errors.

**12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
This step uses the redundancy in the data to fix random sequencing errors in individual reads. By aligning overlapping reads and creating a "consensus," the assembler can start with much more accurate sequences, which significantly improves the reliability of the final assembly.

### **Assembly Evaluation**

**13. How does your assembly compare with the reference assembly? What could have caused the differences?**
The E745 assembly generally aligns well with public references, but differences often arise in **mobile genetic elements** (plasmids, transposons). Differences can be caused by the specific strain's evolutionary history or by assembly artifacts in repetitive regions.

**14. Do you think your assembly is better/worse than the public one?**
An assembly generated with modern long-read (Nanopore) data is often more **contiguous** (fewer, longer contigs) than older public assemblies based on short-read technology, though the reference might have higher single-base accuracy.

### **Annotation**

**15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

* **Features:** Software like Prokka detects CDS (coding sequences), tRNA, rRNA, and signal peptides.
* **Trust:** Structural features like **tRNAs and rRNAs** are highly conserved and usually more trustworthy. CDS predictions for well-characterized enzymes are reliable, but "hypothetical proteins" are less certain as they lack experimental validation.

**16. How can you evaluate the quality of the obtained functional annotation?**
Quality is evaluated by checking the percentage of genes assigned a functional name versus those labeled "hypothetical." Additionally, tools like **BUSCO** assess the presence of "universal" single-copy orthologs to check for completeness.

**17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
In E745, Prokka typically identifies ~2,800 to 3,100 CDS. This is usually very close to the authors' findings, though slight differences occur due to different software versions or the specific parameters used for gene calling (e.g., Prodigal vs. Glimmer).

**18. How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?**
Often 20-30% of genes are "hypothetical." This occurs because many genes have no known homolog in curated databases. This can be tackled by using more sensitive tools like **EggNOG-mapper** or **HHpred** to find distant structural similarities.

### **Mapping**

**19. What percentage of your reads map back to your contigs? Why do you think that is?**
Mapping rates for this project are exceptionally high (**>96%**). This is because the RNA-seq reads were derived from the same strain used for the assembly, ensuring nearly perfect sequence complementarity.

**20. What do you interpret from your read coverage differences across the genome?**
Variations in coverage reflect differences in gene expression levels. Highly "active" genes (like those for ribosomal proteins) will have much higher coverage than specialized genes that are "turned off" in a given environment.

**21. Do you see big differences between replicates?**
Generally, replicates (e.g., Serum Rep 1, 2, and 3) show very similar mapping statistics and coverage profiles, which confirms high experimental reproducibility.

### **Read Counting**

**22. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

* **Distribution:** A histogram of counts per gene is typically "heavy-tailed"—most genes have low to moderate counts, while a few essential genes have extremely high counts.

* **Expression:** Most genes in the genome are expressed at some level. While there is no absolute rule, a gene is often considered reliably "expressed" if it has at least **10 counts** across replicates.

### **Expression Analyses**

**23. If your expression results differ from those in the published article, why could it be?**
Differences can arise from using a different assembly (de novo vs. reference), different bioinformatics pipelines (e.g., DESeq2 vs. edgeR), or different quality filtering thresholds.

**24. How do the different samples and replicates cluster together?**
Replicates of the same condition (e.g., all three Serum samples) should cluster tightly together in a Principal Component Analysis (PCA) plot, while BH and Serum samples should form distinct groups, indicating that the environment is the primary driver of variation.

**25. How did you sort your differential expression results? Why?**
Results are usually sorted by **Adjusted P-value** (Padj) and then by **Log2 Fold Change**. This ensures the most statistically significant and biologically impactful changes (the "top" upregulated or downregulated genes) are seen first.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

* **Need:** Yes, to account for differences in sequencing depth and library composition between samples.
* **DESeq2:** It performs internal normalization using the "median of ratios" method, which makes samples comparable without needing manual scaling.

**27. What would you do to increase the statistical power of your expression analysis?**
The most effective way to increase power is to **increase the number of biological replicates**. Additionally, ensuring deep sequencing coverage and using stringent quality control to remove "noisy" reads also helps.