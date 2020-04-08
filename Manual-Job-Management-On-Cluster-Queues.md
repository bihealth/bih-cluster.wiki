**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


- :construction: TODO: Describe GPU queues
- :construction: TODO: Describe MPI queues

**NOTE: this needs updating for the Slurm scheduler**

# Cluster Queues

To understand the concept of the cluster and its queues, it is crucial to read the following paragraph.
We use Grid Engine (SGE) as the cluster scheduler (a system that breathes the spirit of a quarter decade ago).

* **Queues** in SGE are not, in contrast to what the name suggests, waiting queues but where the running jobs are queued.
  Stalled or waiting jobs are not associated to any queue until they run.
* **Projects** on the other hand are a concept that accepts jobs and holds them until they are submitted to a queue.

In the current cluster configuration we have queues set up with accordingly named projects that are connected.  The queue corresponding to a project has the same name, but with `.q` appended.  **However, this does not necessarily mean that when one submits a job to project `X`, it will eventually be run in queue `X.q`;** it simply means that queue `X.q` is *allowed*.  Certain other queues (in particular, `all.q`) are also allowed for every project, and exactly which queue the job will run in depends on other job requirements (specified, for example, with `-l h_rt=${time as HH:MM:SS}` or `-pe smp ${CORES}`).  In general, the "most restrictive" queue that meets all specified requirements will be chosen.

In the following document we will first list the projects and queues that are set up on the cluster and afterwards tell you how to use them properly, including some examples.

## Projects (a.k.a what you would call a queue in everyday language) and Queues

We have set up different projects with distinguishable properties to suit the every-day job usage that one will encounter during his cluster life and that we think are realistic.
Behind each project is a queue that manages the resources and the priorities.
In the following are all projects and associated queues described with an overview table at the end that sums the most important properties.

### Interactive session

This project you can’t specify.
You will be automatically scheduled to it by entering `qrsh`. Its properties are:

* **maximal running time:** 14 days
* **maximal slots per job:** 1 slot/core (no limitation on total number of jobs)
* **queue name:** `interactive.q`

Due to the restriction of 14 days maximal running time, it is advised to use `screen` to not lose a running session.
We have a tutorial on how to use [screen available in our wiki](Manual-Useful-Tips-Working-with-Screen).

In contrast, the following projects are all defined when using the `qsub` command.
The project a job belongs to affects the priority of a job while being schedule (and considered to be run in a queue).
The priority order in descending order is `critical`, `medium`, `default`.

### Default

Your jobs will be assigned to the default project if you don’t provide any project to the `qsub` command.
It is the lowest priority project with the queue with the lowest available running time but has access to all resources.

* **maximal running time:** 4 hours
* **maximal cores:** >6000 cores/slots (all nodes, **no limit**)
* **project name**: [none]
* **queue name:** `all.q`
* **priority:** **`default`** < `medium` < `long` < `critical` < `mini`
* **argument string:** maximal running time: `-l h_rt=4:00:00`

**NB:** *Here and below, the running time limit is per job while the limit on the total number of cores is over all jobs by one use.*

Please note that the jobs coming from the other projects are submitted to the `all.q` queue if there are free slots and the specifications fit the requirements of the `all.q` queue.

### Medium

This project is designed for jobs that have an expected medium running time, again using the `qsub` command.
The available slot count is in turn reduced when compared to the `default` project.

* **maximal running time:** 7 days
* **maximal cores:** 128 cores/slots (4 nodes)
* **project name:** `medium`
* **queue name:** `medium.q`
* **priority:** `default` < **`medium`** < `long` < `critical` < `mini`
* **argument string:** `-P medium` maximal running time: `-l h_rt=168:00:00`

If the specifications fit the `all.q` queue and there are free slots, the jobs are submitted to the `all.q` queue.

### Long

Jobs that are expected to have long running time should be assigned to this project, using `qsub`.
Therefore only one node is available.

* **maximal running time:** 28 days
* **maximal cores:** 32 cores/slots (1 node)
* **project name:** `long`
* **queue name:** `long.q`
* **priority:** `default` < `medium` < **`long`** < `critical` < `mini`
* **argument string:** `-P long` maximal running time: `-l h_rt=672:00:00`

If the specifications fit the `all.q` queue and there are free slots, the jobs are submitted to the `all.q` queue.

### Critical

This project is for time-critical jobs with deadlines.
For access to it you have to first ask [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de).
Currently there are no technical checks whether you are allowed to use it or not.

As long as the cluster is not very busy, requests for critical jobs will be granted most of the time.
However, do not use this queue without arranging with hpc-gatekeeper as killing jobs will be used as the *ultima ratio* in case of such policy violations.

* **maximal running time:** 7 days of maximal running time
* **maximal cores:** 1536 cores/slots (48 nodes)
* **project name:** `critical`
* **queue name:** `critical.q`
* **priority:** `default` < `medium` < `long` < **`critical`** < `mini`
* **argument string:** `-P critical` maximal running time: `-l h_rt=168:00:00`

If the specifications fit the `all.q` queue and there are free slots, the jobs are submitted to the `all.q` queue.

### Control

This project is designed for scripts that are kicking off your actual jobs, e.g. a script that you submit to `qsub` that in return calls the actual `snakemake` command.

* **maximal running time:** 1 hour of CPU time
* **project name:** `control`
* **queue name:** `control.q`
* **argument string:** `-P control`

Note that here 1 hour of *actual computation* is considered not wall-clock time.

If the specifications fit the `all.q` queue and there are free slots, the jobs are submitted to the `all.q` queue.

### Mini

This project is solely made for testing scripts and should be used like this.
Jobs that are submitted to this project will have the highest priority but have an allowed runtime of only 10 minutes.

* **maximal running time:** 10 minutes
* **project name:** `mini`
* **queue name:** `mini.q`
* **prioritiy:** `default` < `medium` < `long` < `critical` < **`mini`**
* **argument string:** `-P mini` maximal running time: `-l h_rt=00:10:00`

### Highmem

This project is suitable for jobs that have a high memory demand. It is not part of the `all.q`, which means
that no jobs that are eventually running in the `all.q` queue will be scheduled to this node. It has its own 4
nodes that are equipped with 2x 1TB and 2x 0.5TB. Thus, there is no prioritizing involved. Additionally, it is not
limited in running time.
Before accessing the high memory nodes, please register at [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de).

* **project name:** `highmem`
* **maximal cores:** 80 cores/slots (4 nodes)
* **queue name:** `highmem.q`
* **argument string:** `-P highmem`

Note that in order to make sure that your jobs run **only** on the highmem queue, you have to submit both queue name and project name `-q highmem.q -P highmem` since, as stated above, jobs may be down graded to a lower queue if submission criteria are full filled (for which memory request is currently ignored).

### GPU

If you want to use the GPU, you should submit the jobs to this project. It contains only one node and is
also not part of the `all.q` queue (as the `highmem` project). Thus, there is no prioritizing involved.

* **project name:** `gpu`
* **maximal cores:** 40 cores/slots (1 node)
* **queue name:** `gpu.q`
* **argument string:** `-P gpu`

## Overview

| Project    | Queue           | Cores   | Nodes | Running time | Priority  |
|---         |---              |---      |---    |---           |---        |
| `qrsh`     | `interactive.q` | \~10    | 1     | 14 days      |           |
|            | `all.q`         | \~6000  | all   | 4 hours      | low       |
| `medium`   | `medium.q`      | 128     | 4     | 7 days       | medium    |
| `long`     | `long.q`        | 32      | 1     | 28 days      | high      |
| `critical` | `critical.q`    | 1536    | 48    | 7 days       | very high |
| `mini`     | `mini.q`        |         |       | 10 minutes   | highest   |
| `control`  | `control.q`     |         |       | 1 hour CPU   |           |
| `highmem`  | `highmem.q`     | 80      | 4     | unlimited    |           |
| `gpu`      | `gpu.q`         | 40      | 1     | unlimited    |           |

## Caveats

Using the SGE system can at times be counterintuitive (to say the least).
Also see the [Frequently Asked Questions](Manual-Useful-Tips-Frequently-Asked-Questions) page for some more specific information.

Here are some hints for helping you to understand scheduling better.

- SGE queues are where jobs run not where they wait.
  E.g., jobs run in `all.q@med0123`.
- The SGE projects on the cluster allow for access to queues.
  However, e.g., jobs in the `medium` project will run in the `all.q` if they have a short running time given.
- Specifying no running time will make your job run in the `all.q` where it will be killed after 4 hours.
- As best practice, use `-l h_rt=${running_time}`, `-l h_vmem=${memory}GB`, `-pe smp ${cores}` for specifying your jobs requirements.
  The scheduler will then find an appropriate slot for you jobs.
- For **fair use of `all.q`**, try to split your jobs into small chunks, roughly, using less than 16 cores, 60 GB of RAM, and running 1-4 hours for the `all.q`.
- You can force your job to a specific queue using `-q ${queue}` (e.g., `-q medium.`) (the scheduler will enforce the queue restrictions, i.e., you cannot enforce a longer running time than the queue's maximum running time).
- Similarly, you can force a job to a host with `-h ${hostlist}` (e.g., `-h med0101,med0102`).
  The same restrictions as above apply.
- Please note that when you are submitting jobs into the `medium` project that have a `-l h_rt=04:00:00` or below, they will be schedule with a higher priority than jobs in the default project.
  Thus, you get preferable access to the `all.q` over jobs without default projects.
  At the moment (September 4, 2017), this is not a hard rule but based on the quite default formulas of the SGE system.

## Usage

To assign a job to a project you need to provide the `-P <project>` parameter to the `qsub` command, e.g.

```terminal
$ qsub -P long your_script.sh
```

### Snakemake

When using `snakemake` you can use the `control` project for submitting the snake job and for the actual jobs that `snakemake` will start a different project.
The following is an example including a `Snakefile` and script to start the `snakemake` run.
In this example we submit our jobs to the `medium` project because our running time (5 days) and job requirements (100 cores) meet the specifications (for `medium` it is up to 7 days and 128 cores).

The `Snakefile`:

```python
rule all:
    input:
        expand("output/file{no}", no=list(range(0,100)))

rule load:
    output:
        touch('output/file{no}')
    shell:
        r"""
        sleep 10
        """
```

The `snake_job.sh`. Note the `-P long` in the `drmaa` variable:

```bash
#!/bin/bash

#$ -j y
#$ -r yes
#$ -cwd
#$ -S /bin/bash
#$ -V

export LOGDIR=sge_log/$JOB_ID
mkdir -p $LOGDIR

drmaa=" -V -l h_vmem=1g -l h_rt=240:00:00 "
drmaa="$drmaa -P long -pe smp 1 -j yes -o ${LOGDIR} -cwd"

snakemake \
    --drmaa "$drmaa" \
    -j 100 \
    -p
```

Then the actual run would start like this (note the `-P control`):

```terminal
$ mkdir sge_log
$ qsub -P control -o sge_log snake_job.sh
```

### Information on Projects

The following command lists all available projects on the cluster:

```terminal
$ qconf -sprjl
```

To see how many jobs a user can send to a project/queue, issue:

```terminal
$ qconf -srqs
```

### Information on Queues

The following command lists all the queues on the cluster:

```terminal
$ qconf -sql
```

A specific information on the queue and its resource limitations can be retrieved with the following command:

```terminal
$ qconf -sq <queuename>
$ # For example:
$ qconf -sq mini.q
```

## Going On

- :arrow_right: [Job Resource Management](Manual-Job-Management-Job-Resource-Management)
- :arrow_left: [General Job Management](Manual-Job-Management-General-Job-Management)
- :arrow_up: [Table of Contents](home)
