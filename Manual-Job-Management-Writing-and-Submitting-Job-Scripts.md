**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Writing and Submitting Job Scripts

This document gives a general overview of how to write and submit job scripts.

## Writing a Job Script

Interactive sessions can be started with `qrsh` but it is much better in terms of reliability and reproducibility to use job scripts instead.
A job script has the following general format:

```bash
#!/bin/bash

#$ <QSUB PARAM1>
#$ <QSUB PARAM2>
...
#$ <QSUB PARAMN>

<ACTUAL SCRIPT>
```

See `man qsub` for comprehensive documentation of qsub command line arguments.

A simple job script looks as follows:

```bash
#!/bin/bash

echo Hello World, I am on $(hostname)
```

## Submitting a Job

Store the contents of this file in `~/hello_world.sh` and submit the job:

```terminal
$ cd
$ qsub hello_world.sh
```

You can now use `qstat` to follow your job through its various states: waiting (`w`), being queued(`q`), being transferred to its host (`t`), and finally running (`r`):

```terminal
$ qstat
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID
-----------------------------------------------------------------------------------------------------------------
...
   2930 0.60500 hello_worl mholtgr      r     09/02/2015 11:04:01 all.q@med0225.hpc.bihealth.de     1
...
```

## Inspecting Log Files

When your job has finished, you will find log files with the standard output (`hello_world.sh.o2930`) and standard error output (`hello_world.sh.e2930`) in your home directory:

```terminal
$ cat hello_world.sh.e2930
$ cat hello_world.sh.o2930
Hello World, I am on med0225
```

The standard output log file contains the result of the `echo` and the standard error log file is empty.

## Specifying Resources

Resources are either allocated by passing command line arguments to `qsub` or by putting them at the top of your job script.
This section shows some examples of the latter.

### Processors / cores

```bash
#$ -pe smp 20
```

Run job in the multi-core (SMP = symmetric multiprocessing) environment with 20 cores ("slots" in SGE-speak).
Currently, there are no measures in place that enforce this.

```bash
#$ -l h_vmem=3g
```

Run with a hard limit 3GB of memory **per slot** with 20 cores, this would mean 60GB in total.
The job will be killed if it uses more memory.

- :exclamation: Re-read the previous paragraph and make sure you understand this completely.
  You always specify memory requirements **per-core**.

```bash
#$ -l h_rt=24:00:00
```

Run with hard wall-clock time limit of 24 hours.
I don't know if this is currently enforced.

```bash
#$ -cwd
```

Start the script in the current working directory (this is probably what you want). Otherwise the script starts in `/home/$USER`.

## Logging configuration

Having all your logs go to your home directory is not good.
Here is how to improve this:

```bash
#$ -o /home/$USER/logs
```

Write logs to `/home/$USER/logs`.
To be useful in this way, the directory must exist before starting the job.
When the path to the given file does not exist, the job will hang in error `E` state until `qdel`eted or restarted.

When specifying a directory, SGE will create log files `$JOB_NAME.e$JOB_ID` and `$JOB_NAME.o$JOB_ID` by default.
The following variables are available for log path generation: `$HOME`, `$USER`, `$JOB_ID`, `$JOB_NAME`, `$HOSTNAME`, `$TASK_ID`, for more details see `man qsub`.

It's **best practice** to specify a directory to place the jobs in and make SGE auto-generate the file names within the directory

```bash
#$ -j y
```

Combine standard output and standard error. Only one file will be generated.

## Fixing `TMPDIR`

The SGE scheduling engine has a feature that leads to a problem on the BIH
cluster due to our local disk allocation on our compute nodes.  SGE will
override your `TMPDIR` environment variable that specifies the directory
for temporary directories and files.

The `/fast` file system is on fast, network-attached storage (DDN) with a
lot of space, whereas our local nodes only have a very small (in a
bioinformatics NGS context) local disk. So you should explicitly set
`TMPDIR` in your scripts to point to a directory under `/fast`.  This is
very simple. Just put the following at the top of your job scripts:

```bash
export TMPDIR=/fast/users/${USER}/scratch/tmp
mkdir -p ${TMPDIR}
```

## Going On

- :arrow_right: [Control Job Script Submission](Manual-Job-Management-Control-Job-Script-Submission)
- :arrow_left: [Job Resource Management](Manual-Job-Management-Job-Resource-Management)
- :arrow_up: [Table of Contents](home)
