**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# How-To: Run Illumina Demultiplexing

:construction: Warning, under construction, wear a hard hat :construction_worker: ;) Beta!

This article describes how to run demultiplexing on the BIH cluster, including the setup.

## Overview and Data Locations

We first describe the big picture, the details are then below.

Overall, the data sequencer data is transferred to `/slow/projects/raw-data-bih-genomics-cvk` and `/slow/projects/raw-data-bih-genomics-buch`.
These directories are only available on `med-transfer1.bihealth.org` (and `med-transfer2`).

The process for demultiplexing and data delivery is as follows:

1. Login to `med-transfer1.bihealth.org` (or `med-transfer2`) and copy the data from `/slow/projects/raw-data-bih-genomics-$UNIT` to the group folder on `/fast`.
2. Logout of `med-transferX` and connect to a compute node via `med-login1.bihealth.org` (or `med-login2`).
3. There, use bcl2fastq v1/v2 directly (instructions below) or `cubi_demux` (instructions below).
4. For copying data out from the cluster, disconnect from the compute and login nodes and copy them from `/fast` through `med-transfer1.bihealth.org` (or `med-transfer2`).

**Important node usage notes**

- Use the transfer nodes only for file transfer (no computation!) and do any computation on a compute node.
- Do not copy any files through the login nodes as this conflicts with other user's interactive sessions.
- Usage of login nodes for computation/file transfer or transfer nodes for computation is prohibited as this can degrade performance for other users.

## Setting up demultiplexing tools with Conda

### Installing conda/miniconda

Install conda, e.g., into `$HOME/miniconda3`:

```
# wget -O /tmp/Miniconda3-latest-Linux-x86_64.sh https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
# bash /tmp/Miniconda3-latest-Linux-x86_64.sh -b -p $HOME/miniconda3
```

Add `miniconda3`'s `bin` directory to your `PATH` and also do this on login.

```
# cat <<"EOF" >>~/.bashrc
# Initialization of miniconda --------------------------------------------------

case "${HOSTNAME}" in
    med-login*)
        ;;
    med-transfer1*)
        ;;
    *)
        export DRMAA_LIBRARY_PATH=/opt/sge/lib/lx-amd64/libdrmaa.so
        export PATH=$HOME/miniconda3/bin:$PATH
        ;;
esac
EOF
```

### Add Required Channels

Make sure that all channels are installed appropriately (including the "cubiconda" one that contains the bcl2fastq package):

```
# conda config --add channels defaults
# conda config --add channels conda-forge
# conda config --add channels bioconda
# conda config --add channels http://cubi-conda.bihealth.org/cubiconda/
```

### Setup bcl2fastq v1 environment

Create environment `bcl2fastq-v1` with bcl2fastq for RTA 1.x:

```
# conda create --yes --name bcl2fastq-v1 bcl2fastq
```

Now, test this:

```
# source activate bcl2fastq-v1
# which configureBclToFastq.pl
~/miniconda3/envs/bcl2fastq-v1/bin/configureBclToFastq.pl
# configureBclToFastq.pl --help
Usage:
    configureBclToFastq.pl
                [--adapter-sequence *adapter_fasta_file_path*]
[...]
```

You can use `source deactivate` for disabling the environment again.

### Setup bcl2fastq v2 environment

Create environment `bcl2fastq-v2` with bcl2fastq for RTA 2.x:

```
# conda create --yes --name bcl2fastq-v2 bcl2fastq2
```

Now, test this:

```
# source activate bcl2fastq-v2
# which bcl2fastq
~/miniconda3/envs/bcl2fastq-v2/bin/bcl2fastq
# bcl2fastq --help
BCL to FASTQ file converter
bcl2fastq v2.17.1.14
Copyright (c) 2007-2015 Illumina, Inc.
[...]
```

## Running bcl2fastq directly

In your scripts, you can make bcl2fastq v1/v2 available by using the following script prelude (after installation)

For v1:

```
# Make bcl2fastq v1 available -----------------------------------------------
export PATH=$HOME/miniconda3/bin:$PATH
source activate bcl2fastq-v1
# ---------------------------------------------------------------------------
```

For v2:

```
# Make bcl2fastq v2 available -----------------------------------------------
export PATH=$HOME/miniconda3/bin:$PATH
source activate bcl2fastq-v2
# ---------------------------------------------------------------------------
```

## Using `cubi_demux`

`cubi_demux` is a combined demultiplexing + raw data QC pipeline.
It uses bcl2fastq for demultiplexing RTA 1.x and 2.x data and FastQC and a script similar to Fastq screen for QC.

### Installing `cubi_demux`

See [project page on Github](https://github.com/bihealth/cubi_demux) for more information on `cubi_demux`.

Make sure to do this in your root environment (e.g., after `source deactivate`).

```
# conda install cubi_demux
```

### Using `cubi_demux`

Create a working directory and configuration:

```
# mkdir -p demux_working_dir && cd demux_working_dir
# cat <<"EOF" >demux_config.yaml
# Configuration for cubi-demux.
#
# This file is a YAML configuration file.  The default configuration is
# preconfigured for the BIH cluster and has to be adjusted accordingly.

# Configuration for the demultiplexing.
cubi_demux:
input_dir: null  # path to input, override with `--input-dir`
output_dir: null  # path to input, override with `--output-dir`
cores: 8   # number of threads, override with `--cores`
barcode_mismatches: null  # default is RTA version specific
# Selecting lanes and tiles are mutually exclusive.
lanes: null  # null or list of integers
tiles: null  # tile specifications for bcl2fastq executable
continue: false  # continue (do not break if output dir exists)

# Configuration for the screening after demultiplexing.  You should provide
# a list of BWA-indexed references and the path to a Kraken DB.  The data
# will first be subsampled and screened versus the given model organisms'
# genomes.  Unaligned reads will then be screened by Kraken.
hts_screen:
sample_rate: 0.001  # sample this rate of reads for screening
kraken_db: '/fast/projects/cubit/current/static_data/app_support/kraken/0.10.5-cubi20160426/minikraken_20141208'
references:
- name: 'H. sapiens'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/GRCh37/hs37/hs37.fa'
- name: 'M. musculus'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/NCBIM37/sanger/NCBIM37_um.fa'
- name: 'D. rerio'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/danRer10/ucsc/danRer10.fa'
- name: 'D. melanogaster'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/dm6/ucsc/dm6.fa'
- name: 'S. cerevisiae'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/sacCer3/ucsc/sacCer3.fa'
- name: 'E. coli'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/ecoli/GCA_000005845.2_ASM584v2/ecoli.fa'
- name: 'Phi X 174'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/phix/illumina/phix.fa'
- name: 'Univec 9'
    bwa_index: '/fast/projects/cubit/current/static_data/precomputed/BWA/0.7.12/UniVec/9/UniVec.fa'

# The sample sheet.  Either a path to the sample sheet or a dict with the
# sample sheet.  The path can can also be set with `--sample-sheet`.
sample_sheet: null
EOF
```

Next, export the YAML sample sheet from Flowcelltool:

```
# vi sample_sheet.yaml
[...]
```

Then, you can call `cubi-demux` as follows (in the working directory setup above):

```
# RUN_DIR=path/to/run/directory
# OUTPUT_DIR=path/to/output/directory

# cubi-demux \
    --config demux_config.yaml \
    --sample-sheet sample_sheet.yaml \
    --input-dir $RUN_DIR \
    --output-dir $OUTPUT_DIR
```

## Going On

- :arrow_up: [Table of Contents](home)
