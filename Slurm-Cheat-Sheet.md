⚠️ Slurm is currently in testing stage only. We are working on improving the documentation. You are very welcome to contribute! ⚠️ 

This page contains assorted Slurm commands and Bash snippets that should be helpful.

**`man` pages!**

```bash
$ man sinfo
$ man scontrol
$ man squeue
# etc...
```

interactive sessions

```bash
med-login1:~$ srun --pty bash
med0740:~$ echo "Hello World"
med0740:~$ exit
```

batch submission

```bash
med-login1:~$ sbatch script.sh
Submitted batch job 2
med-login1:~$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
                27     debug script.s holtgrem  R       0:06      1 med0703
```

**listing nodes**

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

**queue states**

```bash
$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
$ squeue -u holtgrem_c
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
```

**node resources**

```bash
$ sinfo -o "%20N  %10c  %10m  %25f  %10G "
```

**additional resources such as GPUs**

```bash
$ sinfo -o "%N %G"
```
