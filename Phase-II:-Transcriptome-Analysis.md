## Genomic Synteny Analysis

To validate the structural integrity of the E745 assembly, a synteny analysis was performed against the reference strain *E. faecium* Aus0004 using **MUMmer v4.0.1**.

### Results Interpretation
The resulting dot plot (shown below) confirms a high degree of sequence conservation between E745 and the reference, as evidenced by the consistent diagonal alignments.

* **Inversions:** Several large-scale chromosomal inversions (blue lines) were identified. These structural rearrangements are characteristic of *E. faecium* and reflect the high genomic plasticity of the species.
* **Assembly Continuity:** The "staircase" pattern of the forward alignments (purple) corresponds to the 10 contigs of the E745 assembly, showing exactly where each contig maps onto the 2.9 Mb Aus0004 chromosome.
* **Mobile Elements:** Scattered off-diagonal matches indicate the presence of repetitive sequences, such as transposons and insertion sequences, which are likely drivers of the identified rearrangements.

<img width="800" height="800" alt="E745_synteny" src="https://github.com/user-attachments/assets/5464cf34-e5a6-4c6b-b144-71a1d88b8e1b" />

## Genome Indexing

Before mapping, the E745 assembly (`E745_assembly.contigs.fasta`) was indexed using `BWA`. This creates a coordinate system that allows the aligner to find gene locations rapidly.

```bash

bwa index E745_assembly.contigs.fasta
```

## Read Mapping (BWA MEM)

We performed a paired-end alignment for 3 biological replicates per condition (6 samples total). We used a "piping" strategy to stream data directly from the aligner into samtools for sorting, which saved significant disk space and reduced I/O overhead.

Tool: BWA MEM (v0.7.17)

Parameters: -t 8 (utilizing 8 CPU cores for speed)

## Post-Mapping Processing

To make the data usable for downstream quantification and visualization, we performed:

* **Conversion & Sorting:** Transformed raw SAM output to sorted BAM format.

* **Indexing:** Generated .bai files for each BAM to allow rapid coordinate-based lookups.

* **Quality Control:** Validated mapping statistics using samtools flagstat.

### Results and Interpretation

The mapping statistics for all replicates were exceptionally high, indicating a successful experiment.

Mapping Statistics Summary

| Sample ID | Condition | Reads Mapped (%) | Properly Paired (%) |
| :--- | :--- | :---: | :---: |
| **ERR1797972** | BH Rep 1 | 97.37% | 96.05% |
| **ERR1797973** | BH Rep 2 | 97.71% | 96.15% |
| **ERR1797974** | BH Rep 3 | 97.13% | 95.88% |
| **ERR1797969** | Serum Rep 1 | 97.22% | 95.91% |
| **ERR1797970** | Serum Rep 2 | 96.96% | 95.74% |
| **ERR1797971** | Serum Rep 3 | 96.54% | 95.32% |

### Analysis of Results

* **High Mapping Rate (>96%):** This confirms that our E745 assembly is an extremely accurate representation of the strain used in the RNA-seq experiment. It also suggests the raw reads were of high quality with minimal contamination.

* **Proper Pairing (>95%):** The high percentage of properly paired reads indicates that the library preparation was successful and that the physical distance between reads in a pair matches the expected insert size of the DNA fragments.

* **Biological Consistency:** The mapping rates are consistent across all replicates and between the two conditions (BH and Serum). This reduces the likelihood of "batch effects" and ensures that downstream Differential Gene Expression (DGE) analysis will be statistically robust.