## Choosing what to optimize

By default, RAxML-NG will optimize all free model parameters (e.g., substitution rates and/or alpha parameter of discrete GAMMA distribution) as well as tree branch lengths.

In tree evaluation mode (`--evaluate` option), this behaviour can be changed using `--opt-branches off` and/or `--opt-model off` command line switches. However, these options have no effect in the tree search mode. Alternatively, individual parameters can be fixed to the user-specified values [by making adjustments to the model definition](https://github.com/amkozlov/raxml-ng/wiki/Input-data#single-model).

## Per-rate-category likelihood scalers



## Tuning tree search heuristic

