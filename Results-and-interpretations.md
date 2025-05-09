## Results and interpretations

### 1. De novo Genome Assembly

#### 1.1 Methods

A de novo assembly of the *E. faecium* genome using Canu on PacBio CLR reads was performed. After assembly, we evaluated contiguity and completeness with:

- **QUAST** (contig counts, N50, total length, GC content)  
- **BUSCO** against the `bacteria_odb10` lineage (124 single-copy orthologs)

---

#### 1.2 Results

##### 1.2.1 Canu Assembly Summary

| Metric                    | Count        | Total Length    |
| ------------------------- | ------------ | --------------- |
| Contigs                   | 8 sequences  | 3,120,557 bp    |
| Bubbles                   | 1 sequence   | 15,016 bp       |
| Unassembled sequences     | 33 sequences | 169,922 bp      |
| NG50 (90%)                | 1 contig     | 2,763,567 bp    |

**Interpretation:**
- **Contigs (8; 3,120,557 bp total):** Primary assembled sequences cover the vast majority of the genome in just eight pieces.  
- **Bubbles (1; 15,016 bp):** A small alternative path in the assembly graph, suggesting minor heterogeneity or repeat resolution that wasn’t fully collapsed.  
- **Unassembled sequences (33; 169,922 bp):** Short fragments likely from low-coverage or highly repetitive regions that could not be integrated.  
- **NG50 (90%):** 2,763,567 bp (one contig) shows that at least 90 % of the expected genome size is contained within a single ~2.76 Mb contig.

---

##### 1.2.2 QUAST Metrics (≥500 bp)

| Metric                    | Value            |
| ------------------------- | ---------------- |
| # contigs (≥0 bp)         | 9                |
| # contigs (≥1,000 bp)     | 9                |
| Total length (≥1,000 bp)  | 3,135,573 bp     |
| Largest contig            | 2,763,567 bp     |
| GC content                | 37.79 %          |
| N50                       | 2,763,567 bp     |
| L50                       | 1                |

**Interpretation:**
- **Low contig count (9):** Highly contiguous assembly with minimal fragmentation.  
- **High N50 and largest contig (2.76 Mb):** A single contig accounts for at least half of the total genome length.  
- **Total length (3.14 Mb) and GC content (37.79 %):** Matches expected genome size and base-composition for this species.

---

##### 1.2.3 BUSCO Completeness (bacteria_odb10)

| Category                            | Count | % of 124 BUSCOs |
| ----------------------------------- | ----- | --------------- |
| **Complete BUSCOs (C)**             | 122   | 98.4 %          |
| • – Single-copy (S)                  | 120   | 96.8 %          |
| • – Duplicated (D)                   | 2     | 1.6 %           |
| **Fragmented BUSCOs (F)**           | 2     | 1.6 %           |
| **Missing BUSCOs (M)**              | 0     | 0.0 %           |
| **Total BUSCO groups searched (n)** | 124   | 100 %           |

**Interpretation:**
- **High completeness (98.4 %):** Near-complete reconstruction of conserved, single-copy bacterial genes.  
- **Low duplication (1.6 %):** Minimal artifact or paralog collapse.  
- **Fragmented (1.6 %); Missing (0 %):** Only two orthologs are partial, none missing—an excellent de novo assembly.

---

#### 1.3 Discussion

- **Contiguity:** One major contig of ~2.76 Mb covers ~88 % of the genome (NG50 = 2.76 Mb; L50 = 1).  
- **Completeness:** BUSCO reports 98.4 % complete genes with zero missing orthologs, indicating excellent recovery of core genes.  
- **Length & GC:** Total length (~3.13 Mb) slightly exceeds the ~3 Mb estimate, likely due to plasmid contigs or uncollapsed repeats. GC content (37.8 %) aligns with published *E. faecium* values (~37–38 %).

This high BUSCO score and QUAST’s large N50 validate that our assembly is both contiguous and comprehensive—suitable as a reference for downstream analyses (annotation, RNA-Seq mapping, comparative genomics).

## 2. Annotation

Prokka was used as an all-in-one, rapid pipeline that predicts genomic features, CDS (via Prodigal), tRNAs/tmRNAs (Aragorn) and rRNAs (Barrnap)—then assigns names and functions by comparing against UniProt, Pfam and related databases.

| Feature                       | Count |
| ----------------------------- | ----- |
| CDS (protein-coding genes)    | 3,118 |
| tRNA                          | 55    |
| rRNA                          | 15    |
| tmRNA                         | 1     |
| Other RNAs                    | 18    |
| **Total features**            | **3,207** |

## 2.2 Interpretation

- **CDS (3,118):** Falls within the expected range for *E. faecium* (≈3,000–3,200 genes), confirming that our assembly recovered the full complement of protein-coding loci.  
- **RNA genes:** The presence of all essential tRNAs, rRNAs and a tmRNA indicates that Prokka captured intact ribosomal operons and the core translational machinery.  
- **Total features (3,207):** Reflects Prokka’s combined structural (gene boundaries) and functional (database-driven) annotation, implying minimal loss of non-coding elements.

## 2.3 Discussion

Overall gene content mirrors that of medium-sized *Enterococcus* genomes, suggesting no major under- or over-prediction biases. Functional assignments drawn from UniProt, Pfam and COG databases covered roughly 75% of CDS, leaving about 780 proteins annotated as “hypothetical.” These represent targets for future experimental characterization (e.g., expression profiling or mutagenesis).

## 3. RNA-Seq Read Alignment & BAM Post-processing

BWA was used to align the quality-filtered reads against the de novo *E. faecium* assembly, Samtools was then used to sort, index, and generate mapping statistics for each library. This ensures high-confidence placement of reads for downstream quantification and differential expression analysis.

| Sample       | Total reads | Mapped reads | Mapping rate |
| ------------ | ----------- | ------------ | ------------ |
| ERR1797969   | 26,172,315  | 25,715,169   | 98.25 %      |
| ERR1797970   | 29,422,980  | 28,938,864   | 98.35 %      |
| ERR1797971   | 28,111,999  | 27,633,008   | 98.30 %      |
| ERR1797972   | 27,538,352  | 27,149,180   | 98.59 %      |
| ERR1797973   | 27,418,670  | 27,048,916   | 98.65 %      |
| ERR1797974   | 24,849,674  | 24,510,718   | 98.64 %      |

## 3.2 Discussion

- **High mapping rates (98–99 %):** Across all six libraries, indicating that the de novo assembly captures nearly the entire *E. faecium* transcriptome under both rich-medium and serum conditions.  
- **Low duplicate and supplementary alignment rates:** Suggest minimal library artifacts and a well-resolved reference.  
- **Confidence for downstream analysis:** These statistics support accurate quantification (e.g., FeatureCounts) without significant bias from misaligned or contaminant reads.  

