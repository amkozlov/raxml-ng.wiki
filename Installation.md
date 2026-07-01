# Installation instructions

## Static binaries
For most desktop Unix/Linux and macOS systems, the easiest way to install RAxML-NG is by using the pre-compiled binaries provided with every release:

https://codeberg.org/amkozlov/raxml-ng/releases

## Bioconda

RAxML-NG is also available as [bioconda package](https://anaconda.org/bioconda/raxml-ng), to install it just run: 
```
 conda install -c bioconda raxml-ng 
```

## Homebrew

Install homebrew [formula](https://formulae.brew.sh/formula/raxml-ng#default) :beer: 
```
brew install raxml-ng
```

## Docker / Podman

Container images are available from both [DockerHub](https://hub.docker.com/r/amkozlov/raxml-ng) and [GitHub](https://github.com/amkozlov/raxml-ng/pkgs/container/raxml-ng).

Install latest stable version (currently: `2.0.0`) from DockerHub:

```
docker pull amkozlov/raxml-ng
```

Install `v2.x` from GitHub:

```
docker pull ghcr.io/amkozlov/raxml-ng:2
```
Usage example:
```
docker run -it --rm -v /home/user/mydatafolder:/data amkozlov/raxml-ng raxml-ng --msa /data/dna125.fasta --model GTR+G
```
> [!NOTE]
> Only `x86-64` images are available so far.

## Web services

### Phylogeny.fr (simple)

An easy-to-use web interface with basic functionality: https://v2.phylogeny.fr/tools/raxml-ng

### Galaxy (advanced)

Latest stable version (currently: `2.0.1`) is available on [Galaxy-Europe webserver](https://usegalaxy.eu/?tool_id=toolshed.g2.bx.psu.edu%2Frepos%2Fiuc%2Fraxmlng%2Fraxmlng%2F1.2.2%2Bgalaxy0&version=latest).

This is a great option if you want to try RAxML-NG without local installation, prefer a graphical user interface, or want to integrate RAxML-NG into your data analysis workflow.
Learn more about Galaxy project: https://galaxyproject.org/

## MPI-enabled version

**For raxml-ng 2.x with MPI support,  please [use SPACK](https://packages.spack.io/package.html?name=raxml-ng) or [build from source](./Installation#building-from-source).**

For raxml-ng 1.x, we provide an installation package with pre-built `libpll`, which greatly simplifies the compilation process. 

In order to compile RAxML-NG for your system:

1. Please make sure you have `GCC 6.4+`, `CMake 3.0+` and MPI libraries installed. On a cluster and/or in RedHat-like distros (CentOS, Rocky, AlmaLinux etc.), you might need to load the respective modules, eg.:  `module load mpi/openmpi-x86_64`

2. Download the `raxml-ng_vX.X.X_linux_x86_64_MPI.zip` package from the [release page](https://github.com/amkozlov/raxml-ng/releases).

3. Unzip the archive and run the following commands:
```
 mkdir build && cd build
 cmake ..
 make
```

## Building from source

**1. Install the dependencies (optional but recommended)**

On Ubuntu and other Debian-based systems, you can simply run:
```
sudo apt-get install libhts-dev libhtscodecs-dev libgmp3-dev libgtest-dev libgmock-dev
```
For other systems, please make sure you have following packages/libraries installed:  
- [`htslib`](https://github.com/samtools/htslib)
- [`GMP`](https://gmplib.org/)

**2. Build RAxML-NG.**

PTHREADS version:

```
git clone --recursive https://codeberg.org/amkozlov/raxml-ng
cd raxml-ng
mkdir build && cd build
cmake ..
make
```

MPI version:

```
git clone --recursive https://codeberg.org/amkozlov/raxml-ng
cd raxml-ng
mkdir build && cd build
cmake -DUSE_MPI=ON ..
make
```

Portable PTHREADS version (static linkage, compatible with old non-AVX CPUs):

```
git clone --recursive https://codeberg.org/amkozlov/raxml-ng
cd raxml-ng
mkdir build && cd build
cmake -DSTATIC_BUILD=ON -DPORTABLE_BUILD=ON ..
make
```

### Building development branch

If you want to use the latest RAxML-NG features which are not yet available in the released version and/or master branch, you can compile the dev branch as follows:

```
git clone --recursive -b dev https://codeberg.org/amkozlov/raxml-ng raxml-ng-dev
cd raxml-ng-dev
mkdir build && cd build
cmake ..
make 
```

Build a portable binary:
```
git clone --recursive -b dev https://codeberg.org/amkozlov/raxml-ng raxml-ng-dev
cd raxml-ng-dev
mkdir build && cd build
cmake -DSTATIC_BUILD=ON -DPORTABLE_BUILD=ON ..
make
```

### Building with VCF support

RAxML-NG can read input MSA files in VCF format if compiled with `htslib`:
    
1. Install htslib: https://github.com/samtools/htslib
    
    For Ubuntu, you can try:
    
    `sudo apt install libhts-dev libhtscodecs-dev`
    
2. Configure and build raxml-ng as follows:
    
    ```
    mkdir build && cd build
    cmake -DUSE_VCF=ON ..
    make
    ```

## Troubleshooting

### Problem #1: CMake fails to find the correct GCC version.

**Solution:** Manually set `CXX` and `CC` environment variables, e.g.: 

```CXX=/cm/shared/apps/gcc/5.3.0/bin/gcc CC=/cm/shared/apps/gcc/5.3.0/bin/gcc cmake ..```
  
### Problem #2: Linker complains about unrecognized relocation:

```/cm/shared/apps/binutils/2.25/bin/ld: <..>/raxml-ng-0.6/localdeps/lib/libpllmodalgorithm_static.a(pllmod_algorithm.c.o): unrecognized relocation (0x2a) in section `.text'```

or

```/usr/bin/ld: BFD version 2.20.51.0.2-5.47.el6_9.1 20100205 internal error, aborting at reloc.c line 443 in bfd_get_reloc_size```

**Solution:** Make sure you have a recent version of `binutils` installed/configured (2.26 or later, use `ld -v` to check). In cluster environment, this can usually be achieved by loading a corresponding module, e.g.:
```
module load binutils
```


### Problem #3: CMake fails to find `simd` file:

```console
CMake Error at src/CMakeLists.txt:2 (include):
  include could not find requested file:

    simd
```

**Solution:** 

Ensure you have also cloned coraxlib: `git submodule update --init --recursive`
