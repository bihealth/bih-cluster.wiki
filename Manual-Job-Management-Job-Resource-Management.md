**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Job Resource Management

This page describes fundamentals for specifying the resource requirements of your job.
Here we will only focus on multi-core parallelism, as is the most important issue
in the context of Bioinformatics.

## Resource Dimensions

At a high level, there are three different dimensions for your job:

- **CPU core requirements**
- **time spent computing**
- **memory requirements**

## Fair and Realistic Resource Usage

In order for all cluster users to peacefully coexist, using resources in a fair fashion is very important.

First, this consists of making your jobs relatively small.
For example, it is better to create one read alignment job for each of your samples that runs a few hours on a fraction of a machine (say 1/2 or 1/4 of a machine) than to create one large job that blocks a whole node for days.
This also has the advantage that many small jobs can be scheduled in parallel.
Further, "small" jobs of other users can then be scheduled between your individual alignment steps (and of course if everyone does this then you profit as well).

Second, give realistic resource requirements for your jobs.
If you just use one core, do not request a whole node of 32 cores.
If you just need 1GB, do not request a whole node of 128GB.

:bulb: Excessive and non-fulfillable resource requests are responsible for jobs in wait state `qw` in the output of `qstat`.

## Selecting CPU Cores

When submitting your jobs with `qsub`, you specify the number of CPU cores (`NUM`) as follows:

```terminal
$ qsub -pe smp NUM job_script.sh
```

For specifying resources in your interactive jobs, use the `-now no` parameter.

```terminal
$ qrsh -now no -pe smp NUM
```

:bulb: Currently, CPU usage is not enforced on the cluster.
Excessive overuse of CPU cores violates the current fair-use policy.

## Giving Run Time Requirements

You give the maximal running time using `-l h_rt=HH:MM:SS`, where `-l` starts the resource list, `HH` is an hour count, `MM` are the minutes and `SS` are the seconds.
This time is in wall-clock time.

```terminal
$ qsub -l h_rt=24:00:00 job_script.sh
```

This submits your job scripts with a maximal running time of 24 hours.

:bulb: Use running time wisely: (1) ensure your job is killed if it runs rampage and is preferred by the scheduler as a short job but (2) make sure your job finishes on time.

:warning: After the running time is exceeded, your job will be terminated.

## Selecting Memory Usage

First, the most important fact:

:exclamation: **Memory usage is specified *per-core*, if you reserve 2 cores and give `h_vmem=1g` then you reserve 2GB on the machine** :exclamation: 

You give the maximal memory usage using `-l h_vmem=MEM`, where `-l` starts the resource list, `h_vmem` sets the limit on (virtual) memory and `MEM` is the memory usage, e.g. `3g` for 3 GB and `10m` for 10 MB.
Note that you specify memory per-core, i.e. `MEM` multiplies by the number of cores (or slots) that you request. 
The default memory per CPU is 1GB, i.e. -l h_vmem=1G. 

For example, the following reserves 2 GB of main memory for each of the requested 4 cores.

```terminal
$ qsub -pe smp 4 -l h_vmem=2g job_script.sh
```

:bulb: Note that the operating system also needs some memory, so you cannot saturate all of the memory of a machine.
Expect to leave ~5-10% of the memory for the operating system.

:bulb: `med01XX` and  `med02XX` have roughly ~4GB of main memory per (virtual) core.
Specifying 3.75GB of main memory per used core is a good initial approximation when asking for a fraction of the machine (e.g., 4 cores and 4*3.75GB in total is about 1/8th of the machine).

```terminal
$ qsub -pe smp 4 -l h_vmem=3.75g job_script.sh
```

:warning: If your job exceeds its memory requirement, it will be killed.
Specifying excessive memory violates the fair-use policy.

## Slots and Environments

There are two different "parallel environments" available for your jobs:

- `smp` -- multi-core parallelism using threads or processes, as implemented by BWA, STAR, GATK, etc.
- `mpi`/`mpi.*` -- (Open)MPI based parallelism, i.e., jobs running in parallel on more than one node, see [How-To: Build and Run OpenMPI Programs](How-To-Build-Run-OpenMPI-Programs)

When running bioinformatics programs, you will most likely only use the `smp` parallel environment.
(Open)MPI is mostly often used for "classic" scientific numeric computation such as solving (partial) differential equations.

A machine with 32 cores has 32 slots available.
You can look at the slots available on the cluster machines using `qhost -q`

```terminal
$ qhost -q -h med0101
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
med0101                 lx-amd64       32    2   16   32  0.01  125.7G    5.7G    4.0G  297.3M
   all.q                BP    0/0/32        
   interactive.q        I     0/0/2         
```

Here, `med0101` has 32 slots in the `all.q` queue and 2 slots in the `interactive.q` queue.

## Going On

- :arrow_right: [Writing and Submitting Job Scripts](Manual-Job-Management-Writing-and-Submitting-Job-Scripts)
- :arrow_left: [On Cluster Queues](Manual-Job-Management-On-Cluster-Queues)
- :arrow_up: [Table of Contents](home)
