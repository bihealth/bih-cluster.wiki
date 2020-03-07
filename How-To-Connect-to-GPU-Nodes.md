The cluster has four nodes with four Tesla V100 GPUs each: `med030[1-4]`.
Three of them (`med0301`, `med0303`, and `med0304`) are already available in Slurm, the remaining one will be added in March 2020.

Connecting to a node with GPUs is easy.
You simply request a GPU using the `-p gpu --gres=gpu:tesla:COUNT` argument to `srun` and `batch`.
This will place your job in the `gpu` partition (which is where the GPU nodes live) and allocate a number of `COUNT` GPUs to your job.

> **Make sure to read the FAQ entry "[I have problems connecting to the GPU node! What's wrong?](Manual-Useful-Tips-Frequently-Asked-Questions#i-have-problems-connecting-to-the-gpu-node-whats-wrong)".**

## Preparation

We will setup a miniconda installation with `pytorch` testing the GPU.
If you already have this setup then you can skip this step

```bash
med-login1:~$ srun --pty bash
med0703:~$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
med0703:~$ bash Miniconda3-latest-Linux-x86_64.sh -b -p ~/miniconda3
med0703:~$ source ~/miniconda3/bin/activate
med0703:~$ conda create -y -n gpu-test python=3 pytorch
med0703:~$ conda activate gpu-test
med0703:~$ python -c 'import torch; print(torch.cuda.is_available())'
False
med0703:~$ exit
med-login1:~$
```

The `False` shows that CUDA is not available on the node but that is to be expected.
We're only warming up!

## Allocating GPUs

Let us now allocate a GPU.
The Slurm schedule will properly allocate GPUs for you and setup the environment variable that tell CUDA which devices are available.
The following dry run shows these environment variables (and that they are not available on the login node).

```bash
med-login1:~$ export | grep CUDA_VISIBLE_DEVICES
med-login1:~$ srun -p gpu --gres=gpu:tesla:1 --pty bash
med0303:~$ export | grep CUDA_VISIBLE_DEVICES
declare -x CUDA_VISIBLE_DEVICES="0"
med0303:~$ exit
med-login1:~$ srun -p gpu --gres=gpu:tesla:2 --pty bash
med0303:~$ export | grep CUDA_VISIBLE_DEVICES
declare -x CUDA_VISIBLE_DEVICES="0,1"
```

You can see that you can also reserve multiple GPUs.
If we were to open two concurrent connections (e.g., in a `screen`) to the same node when allocating one GPU each, the allocated GPUs would be non-overlapping.
Note that any two jobs are isolated using Linux cgroups ("container" technology 🚀) so you cannot accidentally use a GPU of another job.

Now to the somewhat boring part where we show that CUDA actually works.

```bash

```

## Prequisites

You have to register with [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de) for requesting access.
Afterwards, you can connect to the GPU nodes as shown above.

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


## Fair Share / Fair Use

**Note that allocating a GPU makes it unavailble for everyone else.**
**There is currently no restriction in place on the GPU nodes, so please behave nicely and cooperatively.**
If you see someone blocking the GPU nodes for long time, then first find out who it is.
You can type `getent passwd USER_NAME` on any cluster node to see the email address (and work phone number if added) of the user.
Send a friendly email to the other user, most likely they blocked the node accidentally.
If you cannot resolve the issue (e.g., the user is not reachable) then please contact hpc-helpdes@bihealth.de with your issue.

## Going On

- :arrow_up: [Table of Contents](home)
