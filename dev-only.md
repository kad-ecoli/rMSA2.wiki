Roadmap to rMSA2:

[1] Replace RNAfold with PETfold as the default rSS predictor

[2] Output a3m rather than afa format alignment.
Some MSAs have insertion residues that could have been matched residues. For example,
```
>query
GGACTTATAGATGGCTAAAATCTGAGTCCA
>AY547299.1_61_1340_f/311-357
GTACTTATAGATCGCTA--cgttatttcaattttgaaaATCTGAGTCCT
```
instead of 
```
>query
GGACTTATAGATGGCTAAAATCTGAGTCCA
>AY547299.1_61_1340_f/311-357
GTACTTATAGATCGCTAcgttatttcaattttgaAAATCTGAGTCCT
```
we should fix this at least for the shallow alignment, which is sensitive to missing residues if applied to PETfold.

[3] Instead of just a deep MSA, also build a shallow MSA with one ortholog per species. This requires mapping the query to a species if possible.
May need to edit the blastn and cd-hit-est part so that more species and less species-level redundancy are included.
Probably just the first three stages are sufficient for this purpose.
According to SPOT-RNA2 paper, "For all the predictors (except CentroidAlifold and PETFold), performance starts decreasing after more than 500 homologous sequences as input." The final number of sequences used in their benchmark was PETfold: 1000; aliFreefold: 200; MXSCARNA: 500; RNAalifold: 100; SPARSE: 200; Turbofold II: 200; CentroidAlifold: 1000. Similarly, in our rMSA manuscript, "for PETfold, we filter the MSAs to exclude sequences for which >5% of its positions are gaps. If the resulting MSAs have >1500 sequences, only the top 1500 sequences are retained for PETfold. This aggressive filtering allows PETfold to complete prediction for 97.8% of the benchmark RNAs. For the remaining 8 RNAs whose alignments from rMSA (but not from other programs) cannot complete PETfold computation, their rMSA alignments are further reduced to the top 1000 sequences." Therefore, there is little reason to obtain >1000 hits (only those with -cov 95).

[4] Update SS prediction in each stage. In particular, we should at least use the blastn+nhmmer msa rather than single sequence for PETfold.

[5] Build paired MSA for dimer coevolution.