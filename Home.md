# Project Plan: Genome and Transcriptome Analysis of *Enterococcus faecium* E745

## 1. Introduction
This project focuses on the re-analysis of the genomic and transcriptomic data of *Enterococcus faecium* strain E745, a vancomycin-resistant clinical isolate. The original study by Zhang et al. (2017) aimed to identify fitness determinants that allow this pathogen to survive and thrive in human serum, a nutrient-poor environment, compared to rich laboratory media (BHI). 

By reproducing and extending the authors' bioinformatic workflow, I will investigate the genetic basis of *E. faecium* pathogenicity and its metabolic adaptation during bloodstream infections.

## 2. Research Questions & Hypotheses
* **Genome Structure:** What is the genomic architecture of strain E745, and where are the antibiotic resistance genes located (chromosome vs. plasmids)?
* **Transcriptomic Response:** Which genes are significantly upregulated when *E. faecium* is transitioned from rich media to human serum?
* **Fitness Determinants:** Which metabolic pathways (e.g., purine biosynthesis, carbohydrate transport) are essential for survival in serum based on the integration of RNA-seq and Tn-seq data?
* **Hypothesis:** I hypothesize that *E. faecium* undergoes a major metabolic shift toward *de novo* nucleotide biosynthesis and utilizes specific phosphotransferase systems (PTS) to compensate for the limited nutrient availability in human blood.

## 3. Dataset Description
The data is located on UPPMAX at `/proj/uppmax2026-1-61/Genome_Analysis/paper1/`.
* **Genomic Data:** Hybrid sequencing data including Illumina short-reads (high accuracy) and PacBio/Oxford Nanopore long-reads (to resolve repetitive regions and plasmids).
* **RNA-seq Data:** Read sets from *E. faecium* E745 grown in two conditions:
    1.  **BHI (Brain Heart Infusion):** Rich medium (Control).
    2.  **Human Serum:** Nutrient-limited environment (Treatment).
* **Tn-seq Data:** Transposon insertion libraries to identify genes where mutations lead to decreased fitness in serum.

## 4. Methodology and Workflow
Following the **Prokaryote Track** outlined in the Student Manual, the workflow is divided into three main phases:

### Phase I: Genome Assembly & Annotation
1.  **Preprocessing:** (Not necessary for PacBio) Quality control of reads using `FastQC` and trimming/filtering with `Trimmomatic` or `Cutadapt`.
2.  **Assembly:** Hybrid assembly of the E745 genome using `Canu` to generate a closed chromosome and circular plasmids.
3.  **Evaluation:** Assessment of assembly quality using `QUAST` (continuity) and `BUSCO` (completeness of essential genes).
4.  **Annotation:** Functional annotation of the assembled genome using `Prokka`.

### Phase II: Transcriptome Analysis (RNA-seq)
1.  **Mapping:** Aligning RNA-seq reads from both conditions to the newly assembled E745 reference genome using `BWA`.
2.  **Quantification:** Generating gene counts using `featureCounts` or `HTSeq-count`.
3.  **Differential Expression:** Statistical analysis using `DESeq2` in R to identify genes with significant fold-changes ($P_{adj} < 0.05$).
4.  **Functional Enrichment:** Analyzing the biological pathways of DE genes using `rrvgo` or similar tools.

### Phase III: Integration & Comparison
1.  **Tn-seq Integration:** Comparing the list of upregulated genes (RNA-seq) with the essential fitness genes (Tn-seq) provided in the paper.

## 5. Project Schedule (Checkpoints)
I will follow the deadlines provided in the 2026 course syllabus:
* **April 10:** Project plan finalized on GitHub Wiki.
* **April 15:** Canu assembly on PacBio data
* **April 16:** Completion of Genome Assembly and initial evaluation.
* **April 24:** Structural Annotation. `Prokka` on the best assembly.
* **April 28:** Completion of Structural and Functional Annotation.
* **May 5:** Prepare genome s=index with `BWA`. Mapping of RNA-seq reads
* **May 11:** Completion of RNA-seq read mapping.
* **May 15:** Quantifycation & Extra Analysis
* **May 19:** Completion of Differential Expression analysis and figure generation.
* **May 22:** **Final Deadline** (Submission of GitHub link).
* **May 26:** Final Presentation.

## 6. Potential Future Analyses for Project Extension:
* **Hybrid Comparison:** Run SPAdes using both Illumina and Nanopore reads to compare the contiguity of a hybrid assembly versus the PacBio-only Canu assembly.
* **Resistome Mapping:** Identifying antibiotic resistance genes using the Illumina reads to "polish" the Canu assembly.
* **Synteny/Comparative Genomics:** Using `BLAST` or `Mauve` to compare the E745 assembly with other known *E. faecium* strains to identify clade-specific features.

## 7. Computational Resources & Reproducibility
* **Platform:** All analyses will be conducted on the **UPPMAX** cluster (Snowy/Rackham).
* **Data Management:** Raw data will be accessed via symbolic links (`ln -s`) to save space. Work will be stored in `/proj/uppmax2026-1-61/nobackup/work/[my_user]`.
* **Scripts:** All SLURM sbatch scripts and R scripts will be documented in the `scripts/` directory of this repository to ensure full reproducibility.
* **Environment:** Software will be managed using `module load` commands on UPPMAX.