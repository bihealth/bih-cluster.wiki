**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# How-To: Configure Snakemake with DRMAA

## Log into Compute Node

Use `qrsh` for connecting to one of the cluster nodes.

```terminal
$ qrsh
```

Verify that the environment variable is set correctly after `qrsh`.

```terminal
$ echo $DRMAA_LIBRARY_PATH
/opt/sge/lib/lx-amd64/libdrmaa.so
```

## Setting up snakemake

Currently, the recommended way of installing Snakemake for DRMAA is using conda, as described in [Software Management](Manual-Software-Management/home).
After setting up conda, you can install Snakemake via

```terminal
$ conda install snakemake drmaa
```

## Testing Installation and Configuration

Follow this example for creating a simple test workflow.
Create workflow directory and `sge_log` sub folder for SGE output files.

```terminal
$ mkdir -p drmaa_example/sge_log && cd drmaa_example
```

### Create a simple Snakefile

```terminal
$ cat <<"EOF" >Snakefile
rule all:
    input: "out.txt"

rule create_out:
    output: "out.txt"
    shell: "touch {output}"
EOF
```

### Create a configuration file for SGE resources

```terminal
$ cat <<"EOF" >config_sge.yaml
__default__:
    h_vmem: '2g'
    h_rt: '00:05:00'
    pe: 'smp 1'

__default__:
    h_vmem: '1g'
    h_rt: '00:10:00'
    pe: 'smp 1'
EOF
```

### Create a job script for kicking of running Snakemake

```bash
$ cat <<"EOF" >snake_job.sh
#!/bin/bash

# Join stderr and stdout log files into stdout log file
#$ -j y
# Keep current environment variables, keeps virtualenv
#$ -V
# Use current working directory as working directory of the job.  This
# requires you to cd/popd into the directory where the snake_job.sh lies.
#$ -cwd
# Send a mail upon job completion and error
#$ -m eas
##$ -M user@mdc-berlin.de
#
#$ -o sge_log

set -x

# Enforce existence of TMPDIR -----------------------------------------------

export TMPDIR=/fast/users/${USER}/scratch/tmp
mkdir -p ${TMPDIR}

# Create one log directory per Snakemake run --------------------------------

test -z "${JOB_ID}" && JOB_ID=$(date +%Y-%m-%d_%H-%M)
LOGDIR=sge_log/${JOB_ID}
mkdir -p ${LOGDIR}

# Activate bash cmd printing, debug info ------------------------------------

set -x
>&2 hostname
>&2 date

# Kick off Snakemake --------------------------------------------------------

MAX_JOBS=10

snakemake \
    -j ${MAX_JOBS} \
    --max-jobs-per-second 10 \
    --cluster-config config_sge.yaml \
    --drmaa " -V -l h_vmem={cluster.h_vmem} -l h_rt={cluster.h_rt} -pe {cluster.pe} -j yes -o ${PWD}/${LOGDIR}" \
    -k \
    -p \
    $*

# Print date after finishing, for good measure ------------------------------
>&2 date
>&2 echo "All done. Have a nice day."
EOF
```

Finally, you can run Snakemake in this directory:

```terminal
$ qsub snake_job.sh
Your job 1899963 ("snake_job.sh") has been submitted
```

All SGE parameters will be set in the lines starting with `#$` in `snake_job.sh` by `qsub`.

You should see a resulting structure as follows:

```terminal
$ tree
.
├── config_sge.yaml
├── out.txt
├── sge_log
│   ├── 1899963
│   │   └── snakejob.create_out.0.sh.o1899964
│   └── snake_job.sh.o1899963
├── Snakefile
└── snake_job.sh

2 directories, 6 files
```

## Going On

- :arrow_up: [Table of Contents](home)
