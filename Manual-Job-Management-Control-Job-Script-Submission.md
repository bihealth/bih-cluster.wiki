**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Controlling the number of parallel jobs without snakemake

There exist alternatives to snakemake to manage your jobs.
While snakemake in conjunction with the SGE does a good job of distributing jobs, including controlling how many jobs should be started in parallel at once, it is harder to learn and might be overkill for simple tasks.

The problem is when you automatically submit jobs, it is not obvious how to control how many jobs should be run in parallel at the same time.
Luckily there are two solutions that let you do so easily.

You will find the files that are used in the following tutorial [here](https://gitlab.com/bihealth/job_control_example):

```
# git clone git@gitlab.com:bihealth/job_control_example.git
```

## Solution 1: `qmake`

The command `qmake` is part of the command suite of the SGE and behaves like `make` command.
It uses the same `Makefile` the `make` command would, but also accepts arguments that kick off the SGE to distribute the jobs.
Although a skim through the manual pages is unavoidable (`$ man qmake`) here is a small example so you get an idea of how it works.

Assume the following `Makefile`:

```
done: file1 file2 file3
	sleep 2
	touch done

file1:
	sleep 10
	touch file1

file2:
	sleep 8
	touch file2

file3:
	sleep 7
	touch file3
```

If we executed `qmake` without arguments, it would behave just as the `make` command.
To make use of the SGE, we provide the `-pe` argument along with other options that set the correct paths and environment:

```terminal
$ qmake -cwd -v PATH -pe make 2 --
```

* `-cwd`: set the path to the current working directory (it is likely important when jobs are distributed among nodes that each job starts in the current directory)
* `-v PATH`: set the current environment for all jobs
* `-pe make 1-10`: create a parallel environment named make (this name is arbitrary) and allow 1 to 10 jobs to be executed in parallel
* `--`: this declares the end of the options, the command will not work without it

- http://gridscheduler.sourceforge.net/htmlman/htmlman1/qmake.html

## Solution 2: `parallel`

The GNU [parallel](https://www.gnu.org/software/parallel/) command allows parallel execution of commands.
This is also a powerful tool which is worth having a closer look at, especially because you can use it on any multicore machine, not just a computing cluster.
The basic usage is quite simple.
We will use it in conjunction with the `-sync yes` flag of the `qsub` command that will block until the job completes.
This means the call will return after the job completes successfully or fails.

### Running different scripts in parallel

In this scenario we have different scripts we want to run in parallel.
The scripts are listed below.

Here is `script1.sh`:

```bash
#!/bin/bash

#$ -j yes
#$ -cwd
#$ -V

sleep 10

touch file1
```

`script2.sh`:

```bash
#!/bin/bash

#$ -j yes
#$ -cwd
#$ -V

sleep 8

touch file2
```

`script3.sh`:

```bash
#!/bin/bash

#$ -j yes
#$ -cwd
#$ -V

sleep 7

touch file3
```

Running the scripts with `parallel` and `qsub`:

```terminal
$ parallel -j 2 qsub -sync yes ::: script1.sh script2.sh script3.sh
```

* `-j 2`: this allows for two jobs in parallel
* `qsub -sync yes`: this starts the `qsub` command, blocking the terminal
  until the job finishes.
* `::: script*.sh`: this defines the parameters (i.e., file names) for the `qsub` command

To execute the commands only if all the output files do not exist, you can
test for the existence like this:

```terminal
$ (test -f file1 && test -f file2 && test -f file3) || \
parallel -j 2 qsub -sync yes ::: script1.sh script2.sh script3.sh
```

Please note that `snakemake` does a much better job of checking which
files already exist. Especially for large amounts of data we recommend
leaving the job handling to `snakemake`.

### Running the same script on different data

In this scenario we have the same script but provide it with different data.
Here is our script `script.sh`, which takes two arguments:

```bash
#!/bin/bash

#$ -j yes
#$ -cwd
#$ -V

sleep $1

touch $2
```

To run the script with different arguments, using `parallel` and `qsub`:

```terminal
$ parallel --link -j 2 qsub -sync yes script.sh ::: 10 8 7 ::: file1 file2 file3
```

* `--link`: This refers to the two parameter lists that are provided to `parallel` for it to give (in pairs) to the script.
  The values for the script arguments are given as lists, each preceeded with `:::` (`::: 10 8 7 ::: file1 file2 file3`).
  If the `--link` isn't given, `parallel` would instead use all possible combinations from the two lists as arguments to the script.

To execute the command only for output files that don't already exist, you can test for the existence like this:

```terminal
$ parallel --link -j 2 'test -f {2} || qsub -sync yes script.sh {1} {2}' ::: 10 8 7 ::: file1 file2 file3
```

Once again, note that `snakemake` can do a much better job of checking which output files already exist (including considering their creation times relative to other dependencies).
Especially for large amounts of data we recommend leaving the job handling to `snakemake`.

https://www.gnu.org/software/parallel/

## Going On

- :arrow_right: [Working Interactively](Manual-Job-Management-Working-Interactively)
- :arrow_left: [Writing and Submitting Job Scripts](Job-Management/Writing-and-Submitting-Job-Scripts)
- :arrow_up: [Table of Contents](home)
