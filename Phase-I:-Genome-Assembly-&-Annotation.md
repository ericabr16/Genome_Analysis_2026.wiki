## Executive Summary
This document outlines the de novo assembly of the E. coli E745 genome using PacBio long-read sequencing data. The assembly was performed on the UPPMAX Pelle cluster using the Canu assembler. The process resulted in a high-quality draft genome consisting of 10 contigs, including a dominant chromosome-sized fragment and three circularized elements.

## 1. Methodology and Computational Environment
The assembly utilized Canu v2.3, which employs an Overlap-Layout-Consensus (OLC) algorithm specifically optimized for high-error long-read data.

### 1.1 Hardware and Software Configuration
* **System:** UPPMAX (Pelle Cluster)
* **Resource Manager:** SLURM
* **Memory Allocation:** 30 GB
* **Processor Threads:** 4
* **Walltime:** 03:00:00 (Actual runtime: ~01:10:00)
* **Software Dependencies:** 
    * Canu/2.3-GCCcore-13.3.0-Java-17
    * SAMtools/1.22.1-GCC-13.3.0

### SLURM
```#!/bin/bash
#SBATCH -A uppmax2026-1-61
#SBATCH -M pelle
#SBATCH -n 4
#SBATCH -t 03:00:00
#SBATCH -J canu_embr16
#SBATCH --mem=30G
#SBATCH -o /proj/uppmax2026-1-61/nobackup/work/embr16/assembly/canu_%j.out
#SBATCH -e /proj/uppmax2026-1-61/nobackup/work/embr16/assembly/canu_%j.err

module load canu/2.3-GCCcore-13.3.0-Java-17
module load SAMtools/1.22.1-GCC-13.3.0

canu -p E745_assembly -d /proj/uppmax2026-1-61/nobackup/work/embr16/assembly/output \ genomeSize=2.8m \
useGrid=false \
bamOutput=false \
-pacbio /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*.fastq.gz \
     maxThreads=4 maxMemory=30g
```

### 1.2 Pipeline Parameters
The assembly was initiated with a genome size estimate of 2.8 Mb. To ensure compatibility with the cluster environment and bypass non-essential dependency issues, the following flags were applied:
* `genomeSize=2.8m`
* `-pacbio`: Input format for raw PacBio reads.
* `useGrid=false`: Forces local execution within the allocated SLURM node.
* `bamOutput=false`: Disables optional BAM file generation to streamline the consensus phase.

## 2. Assembly Workflow
The pipeline followed three distinct automated phases:
1. **Correction:** All-to-all read overlapping to generate high-accuracy corrected sequences.
2. **Trimming:** Removal of low-quality ends and adapter contamination.
3. **Unitigging/Assembly:** Calculation of the final layout and generation of consensus sequences.

## 3. Assembly Results and Metrics
The assembly successfully resolved the genome into 10 discrete contigs. Total assembly length is approximately 3.1 Mb, closely aligning with the biological expectations for this species.

### 3.1 Key Assembly Statistics
* **Total Number of Contigs:** 10
* **Total Assembly Length:** ~3,118,285 bp
* **Largest Contig (tig00000001):** 2,762,475 bp
* **Mean Read Coverage (tig00000001):** 10,775x
* **N50:** ~2.76 Mb

### 3.2 Contig Analysis
The primary chromosome was successfully assembled into a single 2.76 Mb contig. Additionally, three smaller contigs were identified indicating the presence of extrachromosomal plasmids. Contig tig00000002 represents a large (~199 kb) fragment. Based on its length, coverage profiles that mirror the circular plasmids, and functional content, it is highly indicative of an megaplasmid element typical of complex E. faecium genomic architectures.

| Contig ID | Length (bp) | Read Coverage |
| :--- | :--- | :--- |
| tig00000001 | 2,762,475 | 10,775 | 
| tig00000002 | 199,382 | 580 |
| tig00000005 | 40,013 | 124 |
| tig00000007 | 16,044 | 9 |
| tig00000008 | 15,428 | 21 | 

## 4. Genome Assembly Evaluation (QUAST)

The quality and continuity of the *Enterococcus faecium* E745 de novo assembly were evaluated using **QUAST v5.3.0**. The results confirm a high-quality draft genome with excellent chromosomal continuity.

### Assembly Metrics Summary

The following statistics summarize the assembly performance based on contigs of size ≥ 500 bp.

| Metric | Result |
| :--- | :--- |
| **Total Length** | 3,115,034 bp |
| **Number of Contigs** | 10 |
| **Largest Contig** | 2,762,475 bp |
| **N50** | 2,762,475 bp |
| **L50** | 1 |
| **GC (%)** | 37.80% |
| **N's per 100 kbp** | 0.00 |

## Interpretation of Results

### Chromosomal Continuity
The **L50 of 1** is a significant result, indicating that 50% of the total assembly length is contained within a single, massive contig. With the largest contig measuring **2.76 Mb**, it is highly probable that the primary *E. faecium* chromosome has been assembled into a single, contiguous sequence.

### Taxonomic Verification
Initial genome size estimates for *E. faecium* are typically between 2.6 Mb and 3.2 Mb. The final assembly length of **3.11 Mb** falls squarely within this expected biological range. Furthermore, the **GC content of 37.80%** serves as a definitive taxonomic marker, matching the established range for this species (37–39% GC) and confirming the absence of significant contamination.

### Data Integrity
The value of **0.00 N's per 100 kbp** indicates a "clean" assembly with no ambiguous bases or internal gaps in the consensus sequence, which is a common advantage of high-coverage PacBio long-read data processed through the Canu pipeline.

## 5. Genome Annotation (Prokka)
The final assembly was annotated using **Prokka v1.14.5**. The annotation successfully identified the coding sequences and RNA components of the *E. faecium* E745 genome.

## Summary Statistics
| Feature | Count |
| :--- | :--- |
| **Total Bases** | 3,115,034 |
| **Contigs** | 10 |
| **CDS (Protein Coding)** | 3,093 |
| **tRNA** | 70 |
| **tmRNA** | 1 |

## 6. Genomic Synteny Analysis (MummerPlot)

To validate the structural integrity of the E745 assembly, a synteny analysis was performed against the reference strain *E. faecium* Aus0004 using **MUMmer v4.0.1**.

### Results Interpretation
The resulting dot plot (shown below) confirms a high degree of sequence conservation between E745 and the reference, as evidenced by the consistent diagonal alignments.

* **Inversions:** Several large-scale chromosomal inversions (blue lines) were identified. These structural rearrangements are characteristic of *E. faecium* and reflect the high genomic plasticity of the species.
* **Assembly Continuity:** The "staircase" pattern of the forward alignments (purple) corresponds to the 10 contigs of the E745 assembly, showing exactly where each contig maps onto the 2.9 Mb Aus0004 chromosome.
* **Mobile Elements:** Scattered off-diagonal matches indicate the presence of repetitive sequences, such as transposons and insertion sequences, which are likely drivers of the identified rearrangements.

<img width="800" height="800" alt="E745_synteny" src="https://github.com/user-attachments/assets/5464cf34-e5a6-4c6b-b144-71a1d88b8e1b" />