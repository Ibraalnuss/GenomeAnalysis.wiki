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
- **Confidence for downstream analysis:** These statistics support accurate quantification (FeatureCounts) without significant bias from misaligned or contaminant reads.  