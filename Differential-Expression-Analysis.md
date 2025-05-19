## 4. Differential Expression (DESeq2)

DESeq2 was used to identify genes whose expression changes significantly between *E. faecium* grown in rich medium (BH) versus human serum. After filtering out low-count genes (<10 total reads), counts were normalized for library size and dispersion, and a Wald test was applied:

| Category                                            | Count |
| --------------------------------------------------- | ----: |
| Tested after filtering                              | 3,103 |
| Strictly significant (padj < 0.001 & |log₂FC| > 1)    | 1,283 |
| Up in Serum (log₂FC > 1)                            |   628 |
| Down in Serum (log₂FC < –1)                         |   655 |

### 4.1.1 Interpretation
- **41.3% (1,283/3,103) of genes** meet strict DE criteria (padj < 0.001 and |log₂FC| > 1), highlighting a robust core response.  
- **Up/down balance:** 628 genes are upregulated and 655 downregulated in serum, indicating coordinated activation and repression programs.  
- **Focused candidate set:** These 1,283 genes represent the most confident DE hits for follow‑up functional studies.

![Volcano_plot_0 001](https://github.com/user-attachments/assets/1933f972-b0a7-485a-bd95-39d39dbdc5af)

### 4.1.2 Interpretation
- Out of 3,103 genes tested after pre‑filtering, **1,283 genes (≈41%)** are “significant” (red).  
- **628 genes** are strongly up in serum (log₂FC > 1), and **655 genes** are strongly down (log₂FC < –1).  
- The roughly balanced “wings” of red points shows a bidirectional transcriptional response in serum.  
- The highest points (very large –log₁₀ padj) most likely correspond to core metabolic genes with the most consistent expression changes.


### 4.2 Discussion
Over **40% of the genome** is significantly reprogrammed when shifting from rich medium (BHI) to human serum. Up‑regulated genes likely include those for nutrient scavenging (e.g., nucleotide biosynthesis, carbohydrate uptake), while down‑regulated genes reflect pathways that are less useful or too costly in serum. The volcano’s shape with many hits at moderate fold‑changes (1–3) and fewer at very high fold‑changes. Most differentially expressed genes adjust their output by a moderate amount (2–8×), rather than extreme swing which allows the cell to adapt metabolically without over‑committing resources.








