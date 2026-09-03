> [!WARNING]
> Support metrics described below are available since [raxml-ng v2.0](https://codeberg.org/amkozlov/raxml-ng/releases/latest).

## RBS: Rapid bootstrap (RAxML8-style)

Infer 100 rapid bootstrap replicate trees:

`raxml-ng --bootstrap --msa A7.fa --model LG+G -bs-metric rbs --bs-trees 100`

 Run a regular ML tree search and estimate support on the best-found ML tree:

`raxml-ng --all --msa A7.fa --model LG+G --bs-metric rbs`

Reference: [Stamatakis et al. 2008](https://doi.org/10.1080/10635150802429642)

## EBG: Educated Bootstrap Guesser

Estimate branch support for a reference tree without pre-optimized model and/or branch lengths (e.g. obtained with parsimony, FastTree):

`raxml-ng --ebg --msa A7.fa --model LG+G --tree reftree.nw`

Estimate branch support for an existing tree with pre-optimized model parameters  (e.g. from a previous raxml-ng run, similar to Python version of EBG):

`raxml-ng --ebg --msa A7.fa --model A7.bestModel --tree A7.bestTree --opt-model off --opt-branches off`

 Run a regular ML tree search and estimate support on the best-found ML tree:

`raxml-ng --all --msa A7.fa --model LG+G -bs-metric ebg`

> [!NOTE]
> In `raxml-ng`, we integrated the *lightweight* version of EBG *regressor* with a reduced set of features. It only reports median predicted  branch support. We think that this is a good tradeoff between speed, implementation complexity, and ease of result interpretation. However, if you need advanced features such as classifier, lower bound prediction, and uncertainty estimation, please use full-featured version of EBG: https://github.com/wiegertj/EBG

Reference: [Wiegert et al. 2024](https://academic.oup.com/mbe/article/41/10/msae215/7825466)


## SH-aLRT

Estimate branch support for an existing tree, with 1000 replicates:

`raxml-ng --sh --msa A7.fa --model LG+G --tree A7.bestTree --sh-reps 1000`

 Run a regular ML tree search and estimate support on the best-found ML tree:

`raxml-ng --all --msa A7.fa --model LG+G --bs-metric sh`

Reference: [Guindon et al. 2010](https://academic.oup.com/sysbio/article-abstract/59/3/307/1702850)

## TBE: Transfer Bootstrap Expectation 

Compute transfer bootstrap from an existing set of replicate trees:

`raxml-ng --support --tree bestML.tree --bs-trees bootstraps.tree --bs-metric TBE`

Run a regular ML tree search and estimate support on the best-found ML tree:

`raxml-ng --all --msa ali.fa --model GTR+G --bs-metric tbe`

Reference: [Lemoine et al., Nature 2018](https://www.nature.com/articles/s41586-018-0043-0)

## PS/PBS: Parsimony (Bootstrap) Support

**PS**: generate 100 parsimony-based stepwise addition replicate trees on the original MSA (**without** site re-sampling):

`raxml-ng --bootstrap --msa A7.fa --model LG+G -bs-metric ps --bs-trees 100`

**PBS**: generate 100 parsimony-based stepwise addition replicate trees on bootstrapped MSAs (**with** site re-sampling):

`raxml-ng --bootstrap --msa A7.fa --model LG+G -bs-metric pbs --bs-trees 100`

 Run a regular ML tree search and estimate PS and PBS support on the best-found ML tree:

`raxml-ng --all --msa A7.fa --model LG+G -bs-metric ps,pbs`


## IC/TC: Internode certainty

1. All-in-one: run ML tree-inference, infer bootstrap replicate trees, and compute
   IC/TC scores as well as standard Felsenstein bootstap (FBP) supports:

`raxml-ng --all --msa ali.phy --model GTR+G --bs-metric fbp,ic1 --prefix ictc_ALL`

2. Compute IC/TC and ICA/TCA scores for a given ML topology and a set of replicate trees:

`raxml-ng --support --tree ML.tree --bs-trees BSREP100.tree --bs-metric ic1,ica --prefix ictc_ML`

3. Compute ICA supports on a majority-rule (MR) consensus tree:

`raxml-ng --support --tree cons:MR --bs-trees BSREP100.tree --bs-metric ica --prefix ictc_MR`

For more details on IC/TC please read: https://doi.org/10.1093/molbev/msu061

## gCF: Gene Concordance Factor (since v2.0-beta3)

Compute Gene Concordance Factors from an existing set of replicate trees:

`raxml-ng --gcf REFTREE.nw --bs-trees GENETREES.nw`
    
WARNING: implementation differs from gCF in IQTree and can produce (slightly) different support values.

TODO: describe differences in detail

Reference: [Minh et al., MBE 2020](https://doi.org/10.1093/molbev/msaa106)

Further reading: https://academic.oup.com/mbe/article/41/11/msae214/7824840?login=false#495280149
