# How-To: Connect to Nodes with GPUs

Connecting to a node with GPU's is easy.
You use `-P gpu` for selecting the `gpu` SGE project that gives you access to the GPU node and `-l gpu=1` for reserving the GPU resource (and actually forces the job to go to the GPU node).
The node GPU has two GPU units but SGE cannot schedule them independently.

With `gpu=1` you do not allocate one GPU but the whole GPU node.
The currently used grid engine version does not properly support scheduling more than one job on the GPU nodes.

> **Make sure to read the FAQ entry "[I have problems connecting to the GPU node! What's wrong?](Manual-Useful-Tips-Frequently-Asked-Questions#i-have-problems-connecting-to-the-gpu-node-whats-wrong)".**

```terminal
med-login1 $ qrsh -P gpu -l gpu=1
med0405 $ module avail
[...]
---------- /opt/local/modules ----------
cuda/8.0.61 cuda/9.1.85 gcc/7.2.0-0
med0405 $ module load cuda/9.1.85
med0405 $ which nvcc
/opt/local/cuda-9.1.85-0/bin/nvcc
med0405 $ nvcc -V
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2017 NVIDIA Corporation
Built on Fri_Nov__3_21:07:56_CDT_2017
Cuda compilation tools, release 9.1, V9.1.85
```

## Prequisites

You have to register with [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de) for requesting access.
Register on [User Self Organisation GPU Nodes](User-Self-Organisation-GPU-Nodes) after registering with hpc-gatekeeper.

Afterwards, you can connect to the GPU node `med0405` using the `gpu` SGE project (see above).

## Bonus: Displaying Host-Specific Information

You can use `qhost` to display information about a host.

```terminal
$ qhost -h med0405
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
med0405                 lx-amd64       40    2   20   40  0.09  125.7G    5.6G   11.7G     0.0
```

Add `-j` to see the currently executing jobs on the specified node.

```terminal
$ qhost -j -h med0257
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
med0257                 lx-amd64       32    2   16   32  1.02  125.7G    6.0G    4.0G  362.8M
   job-ID  prior   name       user         state submit/start at     queue      master ja-task-ID
   ----------------------------------------------------------------------------------------------
   1198627 0.55500 snakejob.w mholtgr      r     08/16/2016 03:49:58 all.q@med0 MASTER
   1117331 0.55500 QLOGIN     wneuber      r     07/19/2016 11:58:42 interactiv MASTER
```

Add `-F` to see the resource list used by the scheduler.

```terminal
$ qhost -F -h med0405
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
med0405                 lx-amd64       40    2   20   40  0.08  125.7G    5.6G   11.7G     0.0
   hl:load_avg=0.080000
   hl:load_short=0.160000
   hl:load_medium=0.080000
   hl:load_long=0.060000
   hl:arch=lx-amd64
   hl:num_proc=40.000000
   hl:mem_free=120.139G
   hl:swap_free=11.719G
   hl:virtual_free=131.858G
   hl:mem_total=125.710G
   hl:swap_total=11.719G
   hl:virtual_total=137.428G
   hl:mem_used=5.571G
   hl:swap_used=0.000
   hl:virtual_used=5.571G
   hl:cpu=0.000000
   hl:m_topology=SCTTCTTCTTCTTCTTCTTCTTCTTCTTCTTSCTTCTTCTTCTTCTTCTTCTTCTTCTTCTT
   hl:m_topology_inuse=SCTTCTTCTTCTTCTTCTTCTTCTTCTTCTTSCTTCTTCTTCTTCTTCTTCTTCTTCTTCTT
   hl:m_socket=2.000000
   hl:m_core=20.000000
   hl:m_thread=40.000000
   hl:np_load_avg=0.002000
   hl:np_load_short=0.004000
   hl:np_load_medium=0.002000
   hl:np_load_long=0.001500
   hc:gpu=2.000000
```

## Going On

- :arrow_up: [Table of Contents](home)
