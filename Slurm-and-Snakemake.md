> :warning: We are in the process of updating all of our documentation to use SLURM over SGE. However, work is still ongoing. The SLURM pages will (partially) be integrated back into the rest of the documentation :warning: 

## Prerequisites

- This assumes that you have Miniconda properly setup with Bioconda.
- Also it assumes that you have already activated the Miniconda base environment with `source miniconda/bin/activate`.

## Environment Setup

We first create a new environment `snakemake-slurm` and activate it.
We need the `snakemake` package and the `drmaa` Python library for interfacing with the SLURM scheduler via the DRMAA interface.

```bash
host:~$ conda create -y -n snakemake-slurm snakemake drmaa
[...]
#
# To activate this environment, use
#
#     $ conda activate snakemake-slurm
#
# To deactivate an active environment, use
#
#     $ conda deactivate
host:~$ conda activate snakemake-slurm
(snakemake-slurm) host:~$
```

TODO: need to setup DRMAA