Roadmap to rMSA2:

[1] Replace RNAfold with PETfold as the default rSS predictor

[2] Output a3m rather than afa format alignment

[3] Instead of just a deep MSA, also build a shallow MSA with one ortholog per species.
May need to edit the blastn and cd-hit-est part so that more species and less species-level redundancy are included.


[4] Update SS prediction in each stage

[5] Build paired MSA for dimer coevolution.