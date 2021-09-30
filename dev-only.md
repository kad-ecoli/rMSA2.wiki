Roadmap to rMSA2:

[1] Replace RNAfold with PETfold as the default rSS predictor

check the issue with  1il2C. why it is so much worse by rMSA2 compared to rMSA1.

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


[4] Update SS prediction in each stage. In particular, we should at least use the blastn+nhmmer msa rather than single sequence for PETfold.

[5] Build paired MSA for dimer coevolution.