**IMPORTANT: experimental, do not use yet.**

The BIH hpc4research cluster is currently moving to use [https://slurm.schedmd.com/](Slurm) instead of SGE for scheduling over the next three months.
The main reason is the much better resource management support in Slurm (in particular for GPUs).

The migration plan is as follows:

- **March 7, 2020 (test stage)**:
  Slurm will provide 16 CPU and 3 GPU nodes (with 4 Tesla V100 each), and two high memory nodes, the remaining nodes are available in SGE.
  We ask users to look into scheduling with Slurm.
- **March 31, 2020 (intermediate stage)**:
  Half of the nodes will be migrated to the Slurm cluster (~100), all high memory and GPU nodes will be moved to Slurm.
  New users are advised to use not learn SGE any more but directly use Slurm.
  Support for SGE is limited to bug fixing only (documentation and tips are phased out).
- **May 31, 2020 (sunsetting SGE)**:
  All but 16 nodes will remain in the SGE cluster.
- **June 31, 2020 (the end)**:
  SGE has reached its end of life on hpc4research.

## SGE & Slurm Commands (Rosetta Stone)

| User Command | SGE | Slurm |
|:------------:|-----|-------|
| remote login | qrsh/qlogin | srun --pty bash |
| run interactively | N/A | srun --tpy program |
| submit job | qsub script.sh | sbatch script.sh |
| delete job | qdel job-id | scancel job-id |
| job status by job id | qstat -u '*' [-j job-id] | squeue job-id |
| job status by user | qstat -u user | squeue -u user |
| hold job | qhold job-id | scontrol hold job-id |
| release job | qrls job-id | scontrol release job-id |
| queue list | qconf -sql | sqeueue |
| node list | qhost | sinfo -N / scontrol show nodes |
| cluster status | qhost -q | sinfo |
| show node resources | N/A | sinfo "%n %G" |
| **job specification** | **SGE** | **SLURM** |
| script directive marker | #$ | #SBATCH |
| (run in queue) | -q queue | -p queue |
| allocated nodes | N/A | -N min[-max]
| allocate cores | -pe smp count | -n count |
| limit running time | -l h_rt=time | -t days-hh:mm:s |
| redirectd stdout | -o file | -o file |
| redirect stderr | -e file | -e file |
| combine stdout/stderr | -j yes | -o without -e |
| copy environment | -V | --export=ALL|NONE|variables |
| email notification | -m abe | --mail-type=events |
| send email to | -M email | --mail-user=email |
| job name | -N name | --job-name=name |
| restart job | -r yes/no | --requeue/--no-requeue |
| working directory | -wd path | --workdir |
| run exclusively | -l exclusive | --exclusive/--shared |
| allocate memory | -l h_vmem=size | --mem=mem or --mem-per-cpu=mem |
| wait for job | -hold_jid jid | --depend state:job |
| run in queues | -P project | --wckey=project |
| select target host | -l hostname=host1|host1 | --nodelist=nodes and/or --exclude |
| allocate GPU | -l gpu=1 | --gres=gpu:tesla:count |

## Quickstart

**Create an interactive bash session** (`srun` will run bash in real-time, `-pty` makes `stdout` and `stderr` to your current session).

```bash
med-login1:~$ srun -pty bash
med0740:~$ echo "Hello World"
med0740:~$ exit
med-login1:~$
```

**Create an interactive R session on the cluster** (assuming conda is active and the environment `my-r` is created, e.g., with `conda create -n my-r r`).

```bash
med-login1:~$ conda activate my-r
med-login1:~$ srun --pty R
R version 3.6.2 (2019-12-12) -- "Dark and Stormy Night"
Copyright (C) 2019 The R Foundation for Statistical Computing
[...]
Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.


> Sys.info()["nodename"]
 nodename
"med0740"
> q()
Save workspace image? [y/n/c]: 
med-login1:~$
```

**Create an interactive iPython session** on the cluster (assuming conda is active and the environment `my-python` is created, e.g., with `conda create -n my-python python=3 ipython`).

```bash
med-login1:~$ conda activate my-python
med-login1:~$ srun --pty ipython
Python 3.8.2 | packaged by conda-forge | (default, Mar  5 2020, 17:11:00)
Type 'copyright', 'credits' or 'license' for more information
IPython 7.13.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: import socket; socket.gethostname()
Out[1]: 'med0740'

In [2]: exit
med-login1:~$ 
```

**Allocate 4 cores (default is 1 core), and a **total** of 4GB of RAM per node** (alternatively use `--mem-per-cpu` to set RAM per CPU); `sbatch` accepts the same argument.

```bash
med-login1:~$ srun --cpus-per-task=4 --mem=4G --pty bash
med0740:~$ export | grep SLURM_CPUS_ON_NODE
4
med0740:~$ your-parallel-script 4
```

**Submit an R script to the cluster in batch mode** (`sbatch` schedules the job for later execution).

```bash
med-login1:~$ cat >job-script.sh <<"EOF"
#!/bin/bash
echo "Hello, I'm running on $(hostname) and it's $(date)"
EOF
med-login1:~$ sbatch job-script.sh
Submitted batch job 7
med-login1:~$ cat slurm-7.out
Hello, I'm running on med0740 and it's Fri Mar  6 07:36:42 CET 2020
med-login1:~$
```

More documentation is available on the SLURM website:

- [sbatch](https://slurm.schedmd.com/sbatch.html)
- [srun](https://slurm.schedmd.com/srun.html)

# SLURM Cheat Sheet


Rosetta Stone of Workload Managers

- https://slurm.schedmd.com/rosetta.html

Help:

- https://hpcc.usc.edu/support/documentation/slurm/

Codes:

- Job Status Codes https://slurm.schedmd.com/squeue.html#lbAG
- Job Reason Codes https://slurm.schedmd.com/squeue.html#lbAF

Also, there's man pages:

```bash
$ man sinfo
$ man scontrol
$ man squeue
# etc...
```

## Very First Steps

Grab an interactive session:

```bash
$ salloc
```

## First Steps

Have a look at the available nodes

```bash
$ sinfo -N
NODELIST   NODES PARTITION STATE
med0740        1    debug* idle
med0741        1    debug* down*
med0742        1    debug* down*

$ scontrol show nodes
NodeName=med0740 Arch=x86_64 CoresPerSocket=8 
   CPUAlloc=0 CPUTot=32 CPULoad=0.06
   AvailableFeatures=(null)
[...]

$ scontrol show nodes med0740
NodeName=med0740 Arch=x86_64 CoresPerSocket=8 
   CPUAlloc=0 CPUTot=32 CPULoad=0.06
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=(null)
   NodeAddr=med0740 NodeHostName=med0740 Version=20.02.0
   OS=Linux 3.10.0-1062.12.1.el7.x86_64 #1 SMP Tue Feb 4 23:02:59 UTC 2020 
   RealMemory=1 AllocMem=0 FreeMem=174388 Sockets=2 Boards=1
   State=IDLE ThreadsPerCore=2 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=debug 
   BootTime=2020-03-05T00:54:15 SlurmdStartTime=2020-03-05T16:23:25
   CfgTRES=cpu=32,mem=1M,billing=32
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s
```

Have a look at the current queue state

```bash
$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
$ squeue -u holtgrem_c
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
```

Create your first job script

```bash
$ cat >/tmp/script.sh <<"EOF"
#!/bin/bash
date
hostname
echo 'Hello World!'
>&2 echo 'Hello stderr!'
EOF
$ bash /tmp/script.sh
Thu Mar  5 16:40:47 CET 2020
med0740
Hello World!
Hello stderr!
```

Submit your first script

```bash
$ sbatch /tmp/script.sh
Submitted batch job 3
$ squeue --job 3
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON) 
                 3     debug script.s holtgrem PD       0:00      1 (BeginTime) 

```

In case that our job is pending, let's see why

```bash
$ scontrol -d show job 3 | grep -i pending
   JobState=PENDING Reason=BeginTime Dependency=(null)
```

We can cancel our job

```bash
scancel 3
```

Inspect the job in the queue

```bash
$ squeue --job 3
$ squeue -u holtgrem_c
```

Hold our job for execution ...

```bash
$ scontrol hold 3
```

... and continue again ...

```
$ scontrol release 3
```

Listing node features:

- https://ask.cyberinfrastructure.org/t/how-do-i-get-the-list-of-features-and-resources-of-each-node-in-slurm/201

```bash
$ sinfo -o "%20N  %10c  %10m  %25f  %10G "
```

show GPUs

```bash
$ sinfo -o "%N %G"
```

- useful commands documented for SGE
- allocating single GPU, script shows available, tensor flow hello world
- allocating two GPUs, script shows available, tensor flow hellow world
- demonstrate that cgroups work properly
- allocation of RAM
- show that only one GPU is used
- describe old and new machines

### NOTES

```bash
(base) [ramkem_c@med-login1 ~]$ srun --pty --gres=gpu:tesla:2 bash
(base) [ramkem_c@med0303 ~]$ export | grep -i gpu
declare -x GPU_DEVICE_ORDINAL="2,3"
declare -x SLURM_STEP_GPUS="2,3"


(cycleGAN_1.0) [ramkem_c@med0303 ~]$ nvidia-smi 
Fri Mar  6 11:10:08 2020       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 440.33.01    Driver Version: 440.33.01    CUDA Version: 10.2     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla V100-SXM2...  Off  | 00000000:18:00.0 Off |                    0 |
| N/A   62C    P0   246W / 300W |  16604MiB / 32510MiB |     99%      Default |
+-------------------------------+----------------------+----------------------+
|   1  Tesla V100-SXM2...  Off  | 00000000:3B:00.0 Off |                    0 |
| N/A   61C    P0   270W / 300W |  16604MiB / 32510MiB |    100%      Default |
+-------------------------------+----------------------+----------------------+
|   2  Tesla V100-SXM2...  Off  | 00000000:86:00.0 Off |                    0 |
| N/A   39C    P0    55W / 300W |      0MiB / 32510MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
|   3  Tesla V100-SXM2...  Off  | 00000000:AF:00.0 Off |                    0 |
| N/A   44C    P0    60W / 300W |      0MiB / 32510MiB |      4%      Default |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0     43461      C   python                                     16593MiB |
|    1     43373      C   python                                     16593MiB |
+-----------------------------------------------------------------------------+

(base) [ramkem_c@med-login1 ~]$ srun --pty --gres=gpu:tesla:2 bash
(base) [ramkem_c@med0303 ~]$ export | grep -i gpu
declare -x GPU_DEVICE_ORDINAL="2,3"
declare -x SLURM_STEP_GPUS="2,3"
(base) [ramkem_c@med0303 ~]$ python -c 'import torch; print(torch.cuda.is_available())'
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'torch'
(base) [ramkem_c@med0303 ~]$ conda activate cycleGAN_1.0
(cycleGAN_1.0) [ramkem_c@med0303 ~]$ python -c 'import torch; print(torch.cuda.is_available())'
True
(cycleGAN_1.0) [ramkem_c@med0303 ~]$ python -c 'import torch; print(torch.rand(2,3).cuda())'
tensor([[0.2538, 0.5131, 0.8980],
        [0.4935, 0.6342, 0.1863]], device='cuda:0')


```