## 2. Annotation

Prokka was used as an all-in-one, rapid pipeline that predicts genomic features, CDS (via Prodigal), tRNAs/tmRNAs (Aragorn) and rRNAs (Barrnap), then assigns names and functions by comparing against UniProt, Pfam and related databases.

| Feature                       | Count |
| ----------------------------- | ----- |
| CDS (protein-coding genes)    | 3,118 |
| tRNA                          | 70    |
| rRNA                          | 18    |
| tmRNA                         | 1     |
| **Total features**            | **3,207** |

## 2.2 Interpretation

- **CDS (3,118):** Falls within the expected range for *E. faecium* (≈3,000–3,200 genes), confirming that our assembly recovered the full complement of protein-coding loci.  
- **RNA genes:** The presence of all essential tRNAs, rRNAs and a tmRNA indicates that Prokka captured intact ribosomal operons and the core translational machinery.  
- **Total features (3,207):** Reflects Prokka’s combined structural (gene boundaries) and functional (database-driven) annotation, implying minimal loss of non-coding elements.

## 2.3 Discussion

Overall gene content mirrors that of medium-sized *Enterococcus* genomes, suggesting no major under- or over-prediction biases. Functional assignments drawn from UniProt, Pfam and COG databases covered roughly 75% of CDS, leaving about 780 proteins annotated as “hypothetical.” These represent targets for future experimental characterization (e.g., expression profiling or mutagenesis).
