## Choosing which parameters to optimize

By default, RAxML-NG will optimize all free model parameters (e.g., substitution rates and/or alpha parameter of discrete GAMMA distribution) as well as tree branch lengths. In most situations, this is the most reasonable choice. Nevertheless, RAxML-NG also offers ways to disable parameter optimization:

1. In tree evaluation mode (`--evaluate` option), you can use `--opt-branches off` and `--opt-model off` switches to disable branch length and model parameters optimization, respectively. You can re-use the optimized model parameters obtained in a previous RAxML-NG run:

```
raxml-ng --evaluate --opt-branches off --opt-model off --msa test.fa --tree oldRun.raxml.bestTree --model oldRun.raxml.bestModel
```

You can also use a shortcut command, `--loglh`:

```
raxml-ng --loglh --msa test.fa --tree oldRun.raxml.bestTree --model oldRun.raxml.bestModel
```

Please note, that `--opt-branches off` and `--opt-model off` options have no effect in the tree search mode. 

2. Alternatively, individual parameters can be fixed to the user-specified values by making adjustments to the [model definition](./Input-data#single-model). For instance:
```
raxml-ng --msa test.fa --model HKY{2.3/1}+G{1.5}
```
## FreeRate parameter optimization

Option: `--opt-freerate bfgs | em-bfgs | em-brent`

In tree search mode, RAxML-NG uses L-BFGS-B method to optimize rates and weights of the the FreeRate (`+R`) model.
During model selection, RAxML-NG resorts to a faster but usually less accurate Expectation-Maximization (EM) method.
This default behavior can be changed as follows:

|     Command               |   Meaning         |
|---------------------------|-------------------|
| `--opt-freerate bfgs`     | L-BFGS-B for weights and rates |
| `--opt-freerate em-bfgs`  | Expectation-Maximization (EM) for weights, L-BFGS-B for rates |
| `--opt-freerate em-brent` | Expectation-Maximization (EM) for weights, Brent for rates |

## Per-rate-category likelihood scalers

Option: `--rate-scalers on | off`

When computing likelihoods on very large trees (thousands of taxa), condition likelihood vectors (CLVs) close to the virtual roots contain very small values. To avoid numerical underflow, RAxML(-NG) uses a simple technique called 'scaling': if *all* CLV entries are below a certain threshold, they are *all* multiplied with a (large) constant `C`. This is then compensated for by adding `log(1/C)` to the site log-likelihood. However, this approach can lead to problems with the Γ model of rate heterogeneity (see [Izquierdo-Carrasco et al. 2012](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-470)). To deal with this issue, RAxML-NG supports an alternative scaling mode in which CLVs for each Γ category are scaled independently (see technical discussion [here](https://github.com/xflouris/libpll/issues/44)). This per-category scaling mode incurs significant performance overhead, and therefore it is off by default. However, if you are are analysing a very large dataset (>~5000 taxa) with `+G` model, please consider using `--rate-scalers on` to avoid numerical problems. 

## Tuning tree search heuristic

Option: `--opt-topology VAL`

RAxML-NG 2.x implements multiple tree search heuristics and has the `--opt-topology` option to switch between them:

|     Command               |   Meaning         |
|---------------------------|-------------------|
| `--opt-topology classic`  | Classic search heuristic from RAxML v8.x und RAxML-NG 1.x.<br> Please see  [(Stamatakis et al. 2005)](https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/bti191#2092683) and [(Stamatakis et al. 2007)](http://sco.h-its.org/exelixis/pubs/VLSI2007.pdf) for details.|
| `--opt-topology adaptive` | **(default)** Adaptive heuristic based on Pythia difficulty [(Togkousidis 2023)](https://doi.org/10.1093/molbev/msad227)|
| `--opt-topology simple`   | Simplified heuristic with fixed SPR radius 10 [(Togkousidis 2025)](https://doi.org/10.1093/sysbio/syaf043)|
| `--opt-topology rbs`      | Very fast heuristic used for rapid bootstrapping [(Stamatakis 2008)](https://cme.h-its.org/exelixis/pubs/SYSTBIO2008.pdf) |
| `--opt-topology nni`      | NNI moves only |
| `--opt-topology off`      | Topology optimization is disabled |

In addition, a tree search heuristic can be fine-tuned using following options:

|     Command              |   Meaning         |
|--------------------------|--------------------|
| `--spr-radius N`         | SPR re-insertion radius for fast iterations (default: auto-detect). This option corresponds to `-i` in RAxML 8.x.|
| `--spr-cutoff N`         | Relative LH cutoff for descending into subtrees (default: `1.0`). This heuristic can be disabled with `--spr-cutoff off`, which corresponds to the slow hill-climbing algorithm in RAxML 8.x (`-f o` option)  |
| `--lh-epsilon-triplet N` | Log-likelihood epsilon for branch length triplet optimization (default: `1000`)
| `--stop-rule kh \| kh-mult \| sn-rell \| sn-normal \| off` | Stopping criterion for SPR rounds (default: `OFF`)<br> For details, see [(Togkousidis 2025)](https://doi.org/10.1093/sysbio/syaf043)|

## Bootstrapping

By default, RAxML-NG bootstrapping analysis (`--bootstrap` and `--all` commands) will infer up to 1000 replicate trees (using `autoMRE` convergence test, see below), and then compute branch support using classical Felsentein's algorithm. This behavior can be modified in following ways:

1. **Number of replicate trees** can be set with the `--bs-trees` option, e.g.
```
raxml-ng --all --msa ali.fa --model GTR+G --bs-trees 500
```

2. **Bootstopping**: Alternatively, sufficient number of replicates can be determined automatically using the `autoMRE` bootstrap convergence test (so-called *bootstopping*, [Pattengale et al. 2009](https://sco.h-its.org/exelixis/pubs/RECOMB2009.pdf)):

```
raxml-ng --all --msa ali.fa --model GTR+G --bs-trees autoMRE
```
The *maximum* number of replicates can be additionally specified in curly brackets, e.g. `--bs-trees autoMRE{500}` (default: `1000`). The 'strictness' of convergence test can be adjusted by changing the cutoff value (e.g. `--bs-cutoff 0.01`), although the default setting (`0.03`) should be appropriate in most cases.

3. **Starting trees**: In raxml-ng `v1.2.0` and later, bootstrap searches will start from a parsimony tree by default. To use random starting trees instead, add `--extra bs-start-rand` option. Using random starting trees incurs substantial performance penalty (~30%), but eliminates potential bias towards parsimony tree topology. However, the difference in average support values seems to be negligible in practice (<=1-2 points).

4. **Transfer Bootstrap Expectation** ([Lemoine et al., Nature 2018](https://www.nature.com/articles/s41586-018-0043-0)) is a recent alternative to the classical Felsenstein's bootstrap which can better reveal support for deep branches in very large phylogenies (thousands of taxa). It can be used as follows:

```
raxml-ng --all --msa ali.fa --model GTR+G --bs-metric TBE
``` 
Transfer bootstrap can be also computed from an existing set of replicate trees using the `--support` command:
```
raxml-ng --support --tree bestML.tree --bs-trees bootstraps.tree --bs-metric TBE
``` 

## Fast branch support metrics (NEW v2.0)

Option: `--bs-metric VAL1,VAL2,...`

In [raxml-ng v2.0](https://github.com/amkozlov/raxml-ng/releases/tag/2.0.0), several fast support metrics have been implemented:

|     Command            |   Meaning         | Reference   |
|------------------------|-------------------|-------------|
| `--bs-metric rbs`      | Rapid bootstrap (RAxML8-style) |  [Stamatakis et al. 2008](https://doi.org/10.1080/10635150802429642)
| `--bs-metric sh`       | SH-like aLRT | [Guindon et al. 2010](https://academic.oup.com/sysbio/article-abstract/59/3/307/1702850)
| `--bs-metric ebg`      | Educated Bootstrap Guesser | [Wiegert et al. 2024](https://academic.oup.com/mbe/article/41/10/msae215/7825466)
| `--bs-metric ps`       | Parsimony support | 
| `--bs-metric pbs`      | Parsimony bootstrap support | 
| `--bs-metric ic1`      | Internode certainty (IC) | [Salichos et al. 2014](https://doi.org/10.1093/molbev/msu061)
| `--bs-metric ica`      | Internode certainty All (ICA) | [Salichos et al. 2014](https://doi.org/10.1093/molbev/msu061)
| `--bs-metric gcf`      | Gene Concordance Factor (gCF) | [Minh et al., MBE 2020](https://doi.org/10.1093/molbev/msaa106)

Multiple support metrics can be computed at once, e.g. `--bs-metric ebg,pbs,sh`.

For usage details, please see: [Computing branch support metrics](./Computing-branch-support-metrics)

## Expert options

Option: `--extra VAL1,VAL2,...`

Many internal default settings cam be changed via `--extra` flag. 
While not required for "regular" usage, it could be very helpful for debugging, benchmarking and exploration.
_(v2)_ = available since raxml-ng v2.0

|     Command               |   Meaning          |
|---------------------------|--------------------|
| `--extra bs-start-pars`   | Use **parsimony** starting trees in bootstrap searches |
| `--extra bs-start-rand`   | Use **random** starting trees in bootstrap searches |
| `--extra compat-v11`      | Run in `raxml-ng v1.1.0` compatibility mode |
| `--extra constraint-old`  | Use "old" algorithm for topological constraint check |
| `--extra constraint-new`  | Use "new" algorithm for topological constraint check |
| `--extra energy-off`      | Disable energy consumption monitoring and reporting |
| `--extra fastclv-on`      | Enable fast CLV recomputation in SPR rounds |
| `--extra fastclv-off`     | Disable fast CLV recomputation in SPR rounds |
| `--extra lb-naive`        | Use "naive" round-robin load balancing algorithm |
| `--extra lb-kassian`      | Use original partition-aware load balancing algorithm from [(Kobert 2014)](https://link.springer.com/chapter/10.1007/978-3-662-44753-6_16) |
| `--extra lb-benoit`       | Use improved load balancing algorithm accounting for site weights |
| `--extra pars-par`        | Compute parsimony trees in parallel |
| `--extra pars-seq`        | Compute parsimony trees sequentially |
| `--extra pars-spr`        | _(v2)_ Enable parsimony-based SPR rounds to improve parsimony starting trees |
| `--extra pars-nospr`      | _(v2)_ Disable parsimony-based SPR rounds to improve parsimony starting trees (stepwise addition only)  |
| `--extra rba-nopartload`  | Disable partial loading of RBA alignments |
| `--extra tbe-naive`       | Use naive&slow TBE computation algorithm |
| `--extra tbe-nature`      | Use fast re-implementation of the original TBE algorithm [(Lutteropp 2020)](https://academic.oup.com/bioinformatics/article/36/7/2280/5637754?login=false) |
| `--extra thread-pin`      | Enable thread pinning |
| `--extra thread-nopin`    | Disable thread pinning |
| `--extra pythia-on`       | _(v2)_ Force-enable Pythia |
| `--extra pythia-off`      | _(v2)_ Force-disable Pythia |
| `--extra brlen-reset`     | _(v2)_ Reset all branch lengths in user starting trees to default (0.1) |
| `--extra brlen-keep`      | _(v2)_ Keep original branch lengths in user starting trees |
| `--extra brlen-start-fixed`| _(v2)_ Use fixed (default) branch lengths in parsimony starting trees |
| `--extra newick-stream`   | _(v2)_ Read trees from Newick files one-by-one to save memory |
| `--extra moose-json`      | _(v2)_ Write model selection (MOOSE) results in JSON format (default)  |
| `--extra moose-xml`       | _(v2)_ Write model selection (MOOSE) results in XML format (deprecated)  |
| `--extra compat-v11`      | _(v2)_ Try to reproduce `raxml-ng v1.1` behavior (best-effort) |
| `--extra compat-v12`      | _(v2)_ Try to reproduce `raxml-ng v1.2` behavior (best-effort) |

### Handling of duplicate and gap-only sequences

|     Command                 |   Meaning          |
|-----------------------------|--------------------|
| `--extra seq-dup-keep`      | _(v2)_ Keep duplicate sequences |
| `--extra seq-dup-regraft`   | _(v2)_ Prune duplicate sequences before search and re-insert into the final tree  |
| `--extra seq-dup-remove`    | _(v2)_ Remove duplicate sequences |
| `--extra seq-dup-error`     | _(v2)_ Exit with an error if duplicate sequences are present |
| `--extra seq-allgap-keep`   | _(v2)_ Keep all-gap sequences |
| `--extra seq-allgap-remove` | _(v2)_ Remove all-gap sequences |
| `--extra seq-allgap-error`  | _(v2)_ Exit with an error if all-gap sequences are present |

