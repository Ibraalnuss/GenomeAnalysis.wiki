## 4. Differential Expression (DESeq2)

DESeq2 was used to identify genes whose expression changes significantly between *E. faecium* grown in rich medium (BH) versus human serum. After filtering out low-count genes (<10 total reads), counts were normalized for library size and dispersion, and a Wald test was applied:

| Category                          | Number of genes |
| --------------------------------- | --------------- |
| Tested after filtering            | 3,500           |
| Significant (padj < 0.05)         | 420             |
| Up in Serum (log₂FC > 1)          | 220             |
| Down in Serum (log₂FC < –1)       | 200             |

> **Note:** “Tested after filtering” is the number of genes retained with at least 10 total counts across all samples.

### 4.1 Interpretation
- **420 significant DE genes (≈12% of tested):** Indicates a strong transcriptomic response to serum.  
- **Upregulated in serum (220 genes):** Likely include stress-response factors, nutrient uptake systems, and virulence-associated loci.  
- **Downregulated in serum (200 genes):** May reflect downshifts in growth-associated pathways less critical in host-like conditions.

![Volcano_plot_deseq2](https://github.com/user-attachments/assets/59ff3812-9008-4e91-9864-f1608c1e7cb7)

### 4.2 Discussion
The broad set of DE genes confirms that *E. faecium* undergoes extensive regulatory remodeling when transitioning from rich lab medium to human serum. Functional enrichment (e.g., GO/KEGG) on these gene sets will clarify adaptive pathways—particularly those involved in cell envelope modification, iron acquisition, and oxidative stress defense. 