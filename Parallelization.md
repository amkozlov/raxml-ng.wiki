For impatient readers: [**How many threads should I use?**](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#so-how-many-threadscores-should-i-use) 

- [Intro](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#introduction)
- [Multithreading](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#multithreading-pthreads)
- [MPI and hybrid](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#mpi-and-hybrid-mpipthreads)
- [Thread pinning](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#thread-pinning)
- [Core oversubscription](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#core-oversubscription)
- [Vector instructions](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#vector-instructions)
- [How many threads?](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#so-how-many-threadscores-should-i-use)
- [Coarse-grained parallelization](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#coarse-grained-parallelization-for-short-alignments)


## Introduction
RAxML-NG supports three levels of parallelism: CPU instruction (vectorization), intra-node (multithreading) and inter-node (MPI). Unlike with RAxML/ExaML, single RAxML-NG executable can handle all parallelism levels which can be configured in run-time (MPI support is optional and should be enabled at compile-time). 

As of v.0.9.0, RAxML-NG only supports *fine-grained* parallelization across alignment sites. This is the same parallelization approach that has been used in RAxML-PTHREADS and ExaML, and conceptually different from *coarse-grained* parallelization across tree searches or tree moves as implemented in RAxML-MPI or IQTree-MPI, respectively. 
With fine-grained parallelization, the number of CPU cores that can be efficiently utilized is limited by the alignment "width" (=number of sites). For instance, using 20 cores on a single-gene protein alignment with 300 sites would be suboptimal, and using 100 cores would most probably result in a huge slowdown. In order to prevent the waste of CPU time and energy, RAxML-NG will warn you  -- or, in extreme cases, even refuse to run  -- if you try to assign too few alignment sites per core. 

However, coarse-grained parallelization can be easily emulated with RAxML-NG, [please see instructions below](https://github.com/amkozlov/raxml-ng/wiki/Parallelization#coarse-grained-parallelization-for-short-alignments).

## Multithreading (pthreads)

By default, RAxML-NG will start as many threads as there are CPU cores available in your system. Most modern CPUs employ so-called *hyperthreading* technology, which makes each *physical* core appear as two *logical* cores to software. For instance, on my laptop with [Intel i7-3520M](https://ark.intel.com/products/64893/Intel-Core-i7-3520M-Processor-4M-Cache-up-to-3-60-GHz-) processor, RAxML-NG will detect 4 (logical) cores and use 4 threads by default, even though this CPU has only 2 physical cores. Hyperthreading can be beneficial for some programs, but **RAxML-NG shows best performance with one thread per physical core**. Thus, I would recommend using the `--threads` option to set the number of threads manually, to be on the safe side.

## MPI and hybrid MPI/pthreads
If [compiled with MPI support](https://github.com/amkozlov/raxml-ng/wiki/Installation#mpi-enabled-version), RAxML-NG can leverage multiple compute nodes for a single analysis. Please check your cluster documentation for system-specific instructions for running MPI programs. In MPI-only mode, you should start 1 MPI process *per physical CPU core* (the number of threads will be set to 1 by default). However, in most cases, hybrid MPI/pthreads setup will be more efficient in terms of both runtime and memory consumption. Typically, you would start 1 MPI rank *per compute node*, and 1 thread per physical core (e.g. `--threads 16` for nodes equipped with dual-slot octa-core CPUs). 
Here is a sample job submission script for our home cluster using 4 nodes * 16 cores:

```bash
#!/bin/bash
#SBATCH -N 4
#SBATCH -B 2:8:1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=16
#SBATCH --hint=compute_bound
#SBATCH -t 08:00:00

raxml-ng-mpi --msa ali.fa --model GTR+G --prefix H1 --threads 16
```


Once again, please consult your cluster documentation to find out how to properly configure a hybrid MPI/pthreads run. **Please note that incorrect configuration can result in extreme slowdowns und hence waste of time and resources!**

##  Thread pinning
For attaining optimal performance, it is crucial to ensure that only one RAxML-NG thread is running on each physical CPU core. Usually, operating system can handle thread-to-core assignment automatically. However, some (misconfigured) MPI runtimes tend to pack all threads on a single CPU core, resulting in abysmal performance. To avoid this situation, each thread can be "pinned" to a particular CPU core.   

In RAxML-NG, thread pinning is enabled by default only in hybrid MPI/pthreads mode when 1 MPI rank per node is used.
You can explicitly enable or disable thread pinning with `--extra thread-pin` and `--extra thread-nopin`, respectively.   

##  Core oversubscription
A situation when multiple program threads have to share a single CPU core is sometimes called "oversubscription". 
Since RAxML-NG puts heavy load on CPUs pretty much all the time, core oversubscription is counter-productive and can lead to a *major* (>10x) slowdown. Because we repeatedly observed that oversubcription can go unnoticed by the users, wasting time and energy, we introduced an automatic oversubscription check starting with RAxML-NG version 1.0. If you see the error message   
```
ERROR: CPU core oversubscription detected! RAxML-NG will terminate now to avoid wasting resources.
```
this might be due to one of the following reasons:
1. You specified more threads than there are CPU cores in your system -> reduce number of threads 
2. You are using a shared server and some cores are occupied by other programs -> investigate / reduce number of threads
3. You are (usually) using a hybrid MPI/pthreads parallelization, and MPI pinned RAxML-NG threads incorrectly -> check your cluster manual and submission script, try to use 1 MPI rank per node, try `--extra thread-pin` / `--extra thread-nopin`
4. If and only if you excluded the possibilities 1-3 above, this could be a false alarm -> use `--force perf_threads` to disable the oversubscription check, make sure that RAxML-NG runtime is "reasonable", and [please let us know](https://groups.google.com/forum/#!forum/raxml)

## Vector instructions
RAxML-NG will automatically detect the best set of vector instructions available on your CPU, and use the respective computational kernels to achieve optimal performance. On modern Intel CPUs, autodetection seems to work pretty well, so most probably you don't need to worry about this. However, you can force RAxML-NG to use a specific set of vector instructions with the `--simd` option, e.g.
```
raxml-ng --msa ali.fa --model GTR+G --simd sse
```
to use SSE3 kernels, or 
```
raxml-ng --msa ali.fa --model GTR+G --simd none
```
to use non-vectorized (scalar) kernels. This option might be useful for debugging, since distinct vectorized kernel might yield slightly different likelihood values due to numerical reasons.

## So how many threads/cores should I use?
As always, simple questions are the toughest ones. You might as well ask: *How fast should I drive?*. In both cases, the answer would be: *It depends*. Depends on where you drive (dataset), your vehicle (system), and your priorities (time vs. money/energy). In RAxML-NG, we put some warning signs and radar speed guns, for your own safety. As in real life, you are free to ignore them (`--force` option), which can have two outcomes: (1) earlier arrival, or (2) lost time and money. Fortunately, unlike on the road, you can experiment with RAxML-NG safely, and I encourage you to do so.

A reasonable workflow for analyzing a large dataset would be as follows. First, run RAxML-NG in parser mode, e.g.  
```
raxml-ng --parse --msa ali.fa --model partition.txt
```
This command will generate a binary MSA file (`ali.fa.raxml.rba`), which can be loaded by RAxML-NG much faster than the original FASTA alignment. Furthermore, it will print estimated memory requirements and the recommended number of threads for this dataset: 
```
[00:00:00] Reading alignment from file: ali.fa
[00:00:00] Loaded alignment with 436 taxa and 1371 sites

Alignment comprises 1 partitions and 1001 patterns

NOTE: Binary MSA file created: ali.fa.raxml.rba

* Estimated memory requirements                : 54 MB
* Recommended number of threads / MPI processes: 4
```
This recommended number of threads is computed using a simple heuristic and should yield a decent runtime/resource utilization trade-off in most cases. It is also a good starting point for your experimentation: you can now run tree searches with varying number of threads, e.g.
```
raxml-ng --search --msa ali.fa.raxml.rba --tree rand{1} --seed 1 --threads 2
raxml-ng --search --msa ali.fa.raxml.rba --tree rand{1} --seed 1 --threads 4
raxml-ng --search --msa ali.fa.raxml.rba --tree rand{1} --seed 1 --threads 8
```
and so on. For a small dataset like in the example above, the execution time will decrease initially as we add more threads, but will then quickly level off (leftmost plot below). Although the maximum speedup of ~3.75x can be attained with 8-14 threads (middle plot), it corresponds to a rather poor parallel efficiency of 60%-30% (right plot). The recommended number of threads (4) yields a reasonable speedup (3x) without compromising the parallel efficiency too much (75%). Finally, if we use an excessively large number of cores (>=16 in this example), the execution time will start to *increase* again. Although the actual speedups will vary across datasets and systems, the general trend will stay the same. Therefore, it is up to the user to decide how much resources (=higher CPU time) can be sacrificed to obtain the results faster (=lower execution time).  

[[images/raxng-scale.png]]

# Coarse-grained parallelization for short alignments

> **NEW**: Experimental version of "integrated" coarse-grained parallelization is available [in the coarse branch](https://github.com/amkozlov/raxml-ng/tree/coarse). Use `--workers N` to specify the number of parallel tree searches.

If you want to utilize many CPU cores for analyzing a small ("single-gene") alignment, please have a look at our [ParGenes pipeline](https://doi.org/10.1093/bioinformatics/bty839) which implements coarse-grained parallelization and dynamic load balancing. ParGenes is freely available at https://github.com/BenoitMorel/ParGenes.

Alternatively, coarse-grained parallelization can be easily emulated by starting multiple RAxML-NG instances with distinct random seeds. For instance, let's assume we want to run an "all-in-one" analysis on a dataset described above, and we want to use a server with 16 CPU cores. As we can see from the scaling plots above, fine-grained parallelization across 16 cores is very inefficient for this dataset. We will therefore use fine-grained parallelization with 2 cores per tree search, which means we can run `16 / 2 = 8` RAxML-NG instances in parallel. First, we will infer 24 ML trees, using 12 random and 12 parsimony-based starting trees. Hence, each RAxM-NG instance will run searches from `24 / 8 = 3` starting trees. Here is a sample `SLURM` script for doing this:

```bash
#!/bin/bash
#SBATCH -N 1
#SBATCH -n 8 
#SBATCH -B 2:8:1
#SBATCH --threads-per-core=1
#SBATCH --cpus-per-task=2
#SBATCH -t 02:00:00
 
for i in `seq 1 4`; 
do
  srun -N 1 -n 1 --exclusive raxml-ng --search --msa ali.fa.raxml.rba --tree pars{3} --prefix CT$i --seed $RANDOM --threads 2 &
done

for i in `seq 5 8`; 
do
  srun -N 1 -n 1 --exclusive raxml-ng --search --msa ali.fa.raxml.rba --tree rand{3} --prefix CT$i --seed $RANDOM --threads 2 &
done

wait
```

Of course, this script has to be adapted for your specific cluster configuration and/or job submission system. You can also use `GNU parallel`, or directly start multiple RAxML-NG instances from the command line. **Please pay attention to the ampersand symbol (`&`) at the end of each RAxML-NG command line: it is extremely important here, since if you forget the ampersand all RAxML-NG instances  will run one after another and not in parallel!** Furthermore, we add `--exclusive` flag to tell `srun` that `raxml-ng` instances must be assigned to *distinct* CPU cores (this is default behavior with some SLURM configurations, but not always).

Once the job has finished, we can check the likelihoods:

```
$ grep "Final LogLikelihood" CT*.raxml.log | sort -k 3

CT7.raxml.log:Final LogLikelihood: -30621.004116
CT6.raxml.log:Final LogLikelihood: -30621.537107
CT2.raxml.log:Final LogLikelihood: -30621.699234
CT3.raxml.log:Final LogLikelihood: -30622.534482
CT1.raxml.log:Final LogLikelihood: -30622.783250
CT8.raxml.log:Final LogLikelihood: -30623.963471
CT5.raxml.log:Final LogLikelihood: -30623.020351
CT4.raxml.log:Final LogLikelihood: -30623.378857
```

and pick the best-scoring tree (`CT7.raxml.bestTree` in our case):

```
$ ln -s CT7.raxml.bestTree best.tre
```

The same trick can be applied to bootstrapping. For simplicity, let's infer `8 * 15 = 120` replicate trees:

```bash
for i in `seq 1 8`; 
do
  raxml-ng --bootstrap --msa ali.fa.raxml.rba --bs-trees 15 --prefix CB$i --seed $RANDOM --threads 2 &
done

wait
```

Now, we can simply concatenate all replicate tree files (`*.raxml.bootstraps`) and then proceed with bootstrap convergence check and branch support calculation as usual:

```
$ cat CB*.raxml.bootstraps > allbootstraps

$ raxml-ng --bsconverge --bs-trees allbootstraps --prefix CS --seed 2 --threads 1

$ raxml-ng --support --tree best.tre --bs-trees allbootstraps --prefix CS --threads 1
```

There are two things to keep in mind when doing this type of coarse-grained parallelization. First, memory consumption  will grow proportionally to the number of RAxML-NG instances running in parallel. That is, in our case, an estimate given by `--parse` command should be multiplied by 8. Second, correct thread allocation (1 thread per CPU core) is crucial for achieving the optimal performance. Hence, we recommend to check thread allocation, e.g. by running `htop` after your first script submission.
