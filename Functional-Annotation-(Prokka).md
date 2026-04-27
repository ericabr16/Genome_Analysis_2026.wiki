The final assembly was annotated using **Prokka v1.14.5**. The annotation successfully identified the coding sequences and RNA components of the *E. faecium* E745 genome.

## Summary Statistics
| Feature | Count |
| :--- | :--- |
| **Total Bases** | 3,115,034 |
| **Contigs** | 10 |
| **CDS (Protein Coding)** | 3,093 |
| **tRNA** | 70 |
| **tmRNA** | 1 |

## Antibiotic Resistance Profile
Analysis of the annotation reveals that *E. faecium* E745 is a **Vancomycin-Resistant Enterococcus (VRE)**. A VanA-type resistance cluster was identified on **tig00000005**, containing the following key genes:

* **vanA**: Vancomycin/teicoplanin A-type resistance protein.
* **vanH**: D-specific alpha-keto acid dehydrogenase.
* **vanX**: D-alanyl-D-alanine dipeptidase.

The presence of multiple copies of the `vanA` operon suggests the resistance elements may be associated with mobile genetic elements (transposons) located on a plasmid.

## Command Used
```bash
prokka --outdir /proj/uppmax2026-1-61/nobackup/work/embr16/assembly/annotation \
       --prefix E745_annotated \
       --cpus 4 \
       /proj/uppmax2026-1-61/nobackup/work/embr16/assembly/output/E745_assembly.contigs.fasta