Command: `--ancestral`

Example: `raxml-ng --ancestral --msa ali.fa --tree best.tre --model HKY --prefix ASR`

RAxML-NG implements marginal ancestral state reconstruction using the 'classical' empirical Bayesian method (same method is supported by PhyML and IQTree).

**NOTE:** RAxML8.x implemented a different approach to ancestral state reconstruction (`-f A` option), thus its results cannot be directly compared to RAxML-NG.