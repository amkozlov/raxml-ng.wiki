## Choosing which parameters to optimize

By default, RAxML-NG will optimize all free model parameters (e.g., substitution rates and/or alpha parameter of discrete GAMMA distribution) as well as tree branch lengths. In most situations, this is the most reasonable choice. Nevertheless, RAxML-NG also offers ways to disable parameter optimization:

1. In tree evaluation mode (`--evaluate` option), you can use `--opt-branches off` and `--opt-model off` switches to disable branch length and model parameters optimization, respectively. Please note, that these options have no effect in the tree search mode. 

2. Alternatively, individual parameters can be fixed to the user-specified values by making adjustments to the [model definition](https://github.com/amkozlov/raxml-ng/wiki/Input-data#single-model). For instance:
```
./raxml-ng --msa test.fa --model HKY{2.3/1}+G{1.5}
```
3. Finally, you can re-use the optimized model parameters obtained in a previous RAxML-NG run:

```
./raxml-ng --msa test.fa --model myOldRun.raxml.bestModel
```


## Per-rate-category likelihood scalers

When computing likelihoods on very large trees (thousands of taxa), condition likelihood vectors (CLVs) close to the virtual roots contain very small values. To avoid numerical underflow, RAxML(-NG) uses a simple technique called 'scaling': if *all* CLV entries are below a certain threshold, they are *all* multiplied with a (large) constant `C`. This is then compensated for by adding `log(1/C)` to the site log-likelihood. However, this approach can lead to problems with the Γ model of rate heterogeneity (see [Izquierdo-Carrasco et al. 2012](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-470)). To deal with this issue, RAxML-NG supports an alternative scaling mode in which CLVs for each Γ category are scaled independently (see technical discussion [here](https://github.com/xflouris/libpll/issues/44)). This per-category scaling mode incurs significant performance overhead, and therefore it is off by default. However, if you are are analysing a very large dataset (>~5000 taxa) with `+G` model, please consider using `--rate-scalers on` to avoid numerical problems. 

## Tuning tree search heuristic
RAxML-NG inherits its tree search algorithm from RAxML, which was described in [(Stamatakis et al. 2005)](https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/bti191#2092683) and [(Stamatakis et al. 2007)](http://sco.h-its.org/exelixis/pubs/VLSI2007.pdf). Please refer to these papers to gain better understanding of tuning parameters listed below.

|     Command            |   Meaning         |
|------------------------|--------------------|
| `--spr-radius N`       | SPR re-insertion radius for fast iterations (default: auto-detect). This option corresponds to `-i` in RAxML 8.x.|
| `--spr-cutoff N`       | Relative LH cutoff for descending into subtrees (default: 1.0). This heuristic can be disabled with `--spr-cutoff off`, which corresponds to the slow hill-climbing algorithm in RAxML 8.x (`-f o` option)  |
