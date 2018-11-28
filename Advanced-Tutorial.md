* [Checkpointing](https://github.com/amkozlov/raxml-ng/wiki/Tutorial#getting-help)
* [Terraces](https://github.com/amkozlov/raxml-ng/wiki/Tutorial#getting-help)

# Intro

Before you start:
* Download and install RAxML-NG ([instructions](https://github.com/amkozlov/raxml-ng/wiki/Installation))
* Download a toy dataset: 
* Read the [Quick Start Tutorial](https://github.com/amkozlov/raxml-ng/wiki/Tutorial)

# Checkpointing
RAxML-NG supports **checkpoints** that means if your run crashes because you have exceeded, for instance, 
the cluster time of 24 or 48 hours you can just re-start it from where it was stopped by re-invoking the same run with the same run ID. This is very important for analyzing very large datasets. 

Start with: 

```
raxml-ng --bootstrap --msa prim.phy --model GTR+G --prefix A1 --seed 2 --threads 2 --bs-trees 100
```
  
and interrupt it by pressing `CTRL+C` after a couple of replicates, then type again: 

```
raxml-ng --bootstrap --msa prim.phy --model GTR+G --prefix A1 --seed 2 --threads 2 --bs-trees 100
```
  
and watch the log: 

```
  [00:00:00] NOTE: Resuming execution from checkpoint (logLH: -3920.67, ML trees: 0, bootstraps: 9)
```

:-) If you want to restart the run form scratch for the same run ID, you need to specify `--redo`.

# Terraces
