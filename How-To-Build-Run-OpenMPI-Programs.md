**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# How-To: Build and Run OpenMPI Program

This article describes how to build an run an OpenMPI program.
We will build a simple C program that uses the OpenMPI message passing interface and run it in parallel.
You should be able to go from here with other languages and more complex programs.
We will use a simple Makefile for building the software.

## Prerequisites

Please see [User Self Organisation MPI Queues](User-Self-Organisation-MPI-Queues) for registering for usign the MPI queues.

## Loading OpenMPI Environment

First, load the OpenMPI package.

```terminal
# module load openmpi/3.1.0-0
```

Then, check that the installation works

```terminal
#  ompi_info  | head
                 Package: Open MPI holtgrem_c@med0750 Distribution
                Open MPI: 3.1.0
  Open MPI repo revision: v3.1.0
   Open MPI release date: May 07, 2018
                Open RTE: 3.1.0
  Open RTE repo revision: v3.1.0
   Open RTE release date: May 07, 2018
                    OPAL: 3.1.0
      OPAL repo revision: v3.1.0
       OPAL release date: May 07, 2018
```

## Building the example

Next, clone the OpenMPI example project from Gitlab.

```terminal
# git clone git@gitlab.com:bihealth/openmpi_example.git
# cd openmpi_example/src
```

`Makefile`

```Makefile
.PHONY: default clean

# configure compilers
CC=mpicc
CXX=mpicxx
# configure flags
CCFLAGS += $(shell mpicc --showme:compile)
LDFLAGS += $(shell mpicc --showme:link)

default: openmpi_example

openmpi_example: openmpi_example.o

clean:
	rm -f openmpi_example.o openmpi_example
```

`openmpi_example.c`

```c++
#include <stdio.h>
#include <mpi.h>

int main(int argc, char** argv) {
    // Initialize the MPI environment
    MPI_Init(NULL, NULL);

    // Get the number of processes
    int world_size;
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);

    // Get the rank of the process
    int world_rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &world_rank);

    // Get the name of the processor
    char processor_name[MPI_MAX_PROCESSOR_NAME];
    int name_len;
    MPI_Get_processor_name(processor_name, &name_len);

    // Print off a hello world message
    printf("Hello world from processor %s, rank %d"
           " out of %d processors\n",
           processor_name, world_rank, world_size);

    // Finalize the MPI environment.
    MPI_Finalize();

    return 0;
}
```

`run_mpi.sh`

```shell
#!/bin/bash

# Example job script for (single-threaded) MPI programs.

# Generic arguments

# Job name
#$ -N openmpi_example
# Stay in the current directory
#$ -cwd
# Merge stderr and stdout
#$ -j y
# Maximal running time of 10 min
#$ -l h_rt=00:10:00
# Allocate 1GB of memory **per slot/process**
#$ -l h_vmem=1G
# Write logs to directory "sge_log"
#$ -o sge_log
# Use bash as the shell (instead of the default "/bin/sh")
#$ -S /bin/bash

# MPI-specific parameters

# Use "mpi" project for getting access to the parallel environment
# for running MPI programs.
#$ -P mpi

# Run in the "mpi" parallel environment for MPI-parallel programs
# that don't use multi-threading within the individual processes.
#$ -pe mpi 64

# Load the OpenMPI environment module to get the runtime environment.
module load openmpi/3.1.0-0

# Fix TMPDIR to TMP temporary directory assigned by SGE. This is
# important so local communication does not go through the GPFS
# file system /fast.
export TMPDIR=$TMP

# Launch the program.
mpirun -np 64 ./openmpi_example
```

The next step is building the software

```terminal
# make
mpicc    -c -o openmpi_example.o openmpi_example.c
mpicc -Wl,-rpath -Wl,LIBDIR -L/fast/users/holtgrem_c/local/lib -fexceptions -pthread -Wl,-rpath -Wl,/opt/local/openmpi-3.1.0-0/lib -Wl,--enable-new-dtags -L/opt/local/openmpi-3.1.0-0/lib -lmpi  openmpi_example.o   -o openmpi_example
# ls -lh
total 24K
-rw-rw---- 1 holtgrem_c hpc-ag-cubi  277 May 15 15:35 Makefile
-rwxrwx--- 1 holtgrem_c hpc-ag-cubi 8.6K May 15 15:39 openmpi_example
-rw-rw---- 1 holtgrem_c hpc-ag-cubi  760 May 15 15:35 openmpi_example.c
-rw-rw---- 1 holtgrem_c hpc-ag-cubi 2.1K May 15 15:39 openmpi_example.o
```

The software will run outside of the MPI environment -- but in a single process only, of course.

```shell
# ./openmpi_example 
Hello world from processor med0750, rank 0 out of 1 processors
```

## Running OpenMPI Software

All of the arguments are already in the `run_mpi.sh` script.

```
# qsub run_mpi.sh
```

Explanation of the OpenMPI-specific arguments

- `-P mpi`: run in the `mpi` project, this gives access to the the `mpi` and `mpi.*` parallel environments.
- `-pe mpi 64`: run in `mpi` parallel environment (allowing multi-process, distributed memory computing) using 64 slots, one thread per process.

Let's look at the result.

It is safe to ignore the warning on `There is at least non-excluded one OpenFabrics device found`.
This points to the not yet installed Infiniband drivers on some nodes.

```
# $ cat sge_log/openmpi_example.o*
Warning: Permanently added '[med0608]:33420,[172.16.57.8]:33420' (ECDSA) to the list of known hosts.
--------------------------------------------------------------------------
WARNING: There is at least non-excluded one OpenFabrics device found,
but there are no active ports detected (or Open MPI was unable to use
them).  This is most certainly not what you wanted.  Check your
cables, subnet manager configuration, etc.  The openib BTL will be
ignored for this job.

  Local host: med0257
--------------------------------------------------------------------------
Hello world from processor med0251, rank 0 out of 64 processors
Hello world from processor med0506, rank 8 out of 64 processors
Hello world from processor med0514, rank 30 out of 64 processors
Hello world from processor med0504, rank 38 out of 64 processors
Hello world from processor med0512, rank 62 out of 64 processors
Hello world from processor med0501, rank 47 out of 64 processors
Hello world from processor med0113, rank 31 out of 64 processors
Hello world from processor med0513, rank 20 out of 64 processors
Hello world from processor med0502, rank 17 out of 64 processors
Hello world from processor med0246, rank 60 out of 64 processors
Hello world from processor med0119, rank 54 out of 64 processors
Hello world from processor med0227, rank 26 out of 64 processors
Hello world from processor med0210, rank 40 out of 64 processors
Hello world from processor med0120, rank 48 out of 64 processors
Hello world from processor med0117, rank 22 out of 64 processors
Hello world from processor med0254, rank 19 out of 64 processors
Hello world from processor med0223, rank 44 out of 64 processors
Hello world from processor med0256, rank 4 out of 64 processors
Hello world from processor med0217, rank 11 out of 64 processors
Hello world from processor med0122, rank 14 out of 64 processors
Hello world from processor med0106, rank 18 out of 64 processors
Hello world from processor med0127, rank 61 out of 64 processors
Hello world from processor med0107, rank 13 out of 64 processors
Hello world from processor med0202, rank 15 out of 64 processors
Hello world from processor med0230, rank 2 out of 64 processors
Hello world from processor med0243, rank 52 out of 64 processors
Hello world from processor med0216, rank 46 out of 64 processors
Hello world from processor med0204, rank 36 out of 64 processors
Hello world from processor med0110, rank 57 out of 64 processors
Hello world from processor med0211, rank 42 out of 64 processors
Hello world from processor med0228, rank 5 out of 64 processors
Hello world from processor med0247, rank 58 out of 64 processors
Hello world from processor med0114, rank 12 out of 64 processors
Hello world from processor med0237, rank 49 out of 64 processors
Hello world from processor med0259, rank 10 out of 64 processors
Hello world from processor med0201, rank 51 out of 64 processors
Hello world from processor med0124, rank 35 out of 64 processors
Hello world from processor med0229, rank 34 out of 64 processors
Hello world from processor med0213, rank 63 out of 64 processors
Hello world from processor med0615, rank 28 out of 64 processors
Hello world from processor med0203, rank 41 out of 64 processors
Hello world from processor med0242, rank 45 out of 64 processors
Hello world from processor med0215, rank 24 out of 64 processors
Hello world from processor med0241, rank 33 out of 64 processors
Hello world from processor med0226, rank 55 out of 64 processors
Hello world from processor med0257, rank 6 out of 64 processors
Hello world from processor med0239, rank 50 out of 64 processors
Hello world from processor med0252, rank 53 out of 64 processors
Hello world from processor med0603, rank 32 out of 64 processors
Hello world from processor med0601, rank 29 out of 64 processors
Hello world from processor med0612, rank 39 out of 64 processors
Hello world from processor med0608, rank 37 out of 64 processors
Hello world from processor med0136, rank 9 out of 64 processors
Hello world from processor med0134, rank 43 out of 64 processors
Hello world from processor med0709, rank 23 out of 64 processors
Hello world from processor med0728, rank 59 out of 64 processors
Hello world from processor med0160, rank 25 out of 64 processors
Hello world from processor med0708, rank 3 out of 64 processors
Hello world from processor med0250, rank 56 out of 64 processors
Hello world from processor med0221, rank 16 out of 64 processors
Hello world from processor med0233, rank 21 out of 64 processors
Hello world from processor med0258, rank 7 out of 64 processors
Hello world from processor med0214, rank 1 out of 64 processors
Hello world from processor med0263, rank 27 out of 64 processors
[med0251:17110] 9 more processes have sent help message help-mpi-btl-openib.txt / no active ports found
[med0251:17110] Set MCA parameter "orte_base_help_aggregate" to 0 to see all help / error messages
```

## Running Hybrid Software (MPI+Multithreading)

In some cases, you want to mix multithreading (e.g., via OpenMP) with MPI to run one process with multiple threads that then can communicate via shared memory.
Note that OpenMPI will let processes on the same node communicate via shared memory anyway, so this might not be necessary in all cases.

The file `run_hybrid.sh` shows how to run an MPI job with 8 threads each.

> **Note well that memory is allocated on a per-slot (thus per-thread) base!**

`run_hybrid.sh`

```
#!/bin/bash

# Example job script for multi-threaded MPI programs, sometimes
# called "hybrid" MPI computing.

# Generic arguments

# Job name
#$ -N openmpi_example
# Stay in the current directory
#$ -cwd
# Merge stderr and stdout
#$ -j y
# Maximal running time of 10 min
#$ -l h_rt=00:10:00
# Allocate 1GB of memory **per slot/thread**
#$ -l h_vmem=1G
# Write logs to directory "sge_log"
#$ -o sge_log
# Use bash as the shell (instead of the default "/bin/sh")
#$ -S /bin/bash

# MPI-specific parameters

# Use "mpi" project for getting access to the parallel environment
# for running MPI programs.
#$ -P mpi

# Run in "mpi.8" parallel environment that allocates 8 threads on
# each node.  We allocate 64 slots, such that we will get 8 slots
# on 8 nodes each (8 * 8 = 64 threads in total).
#
# Note that the "-npernode" argument is very important in the
# "mpirun" call below.
#$ -pe mpi.8 64

# Load the OpenMPI environment module to get the runtime environment.
module load openmpi/3.1.0-0

# Fix TMPDIR to TMP temporary directory assigned by SGE. This is
# important so local communication does not go through the GPFS
# file system /fast.
export TMPDIR=$TMP

# Launch the program.
mpirun -npernode 1 -np 8 ./openmpi_example
```

Here is what changed from the job script from above for single-threaded programs:

- We allocate 64 slots in the parallel environment `mpi.8`.
  This will allocate slots in chunks of 8 (thus running on 64 / 8 = 8 hosts).
- Each slot will get 1 GB of RAM, thus 8 GB of RAM per host.
- We launch the job with `mpirun -npernode 1 -np 8`, thus launching 8 MPI processes, and only 1 per host.

Let's look at the log output:

```terminal
# cat sge_log/openmpi_example.o*
Hello world from processor med0135, rank 0 out of 8 processors
Hello world from processor med0613, rank 2 out of 8 processors
Hello world from processor med0738, rank 6 out of 8 processors
Hello world from processor med0722, rank 5 out of 8 processors
Hello world from processor med0703, rank 4 out of 8 processors
Hello world from processor med0602, rank 1 out of 8 processors
Hello world from processor med0630, rank 3 out of 8 processors
Hello world from processor med0745, rank 7 out of 8 processors
```

Each process can now launch 8 threads (e.g., by defining `export OMP_NUM_THREADS=8` before the program call).

If you want to use a different number of threads per process, use the parallel environments `mpi` for one thread and `mpi.X` for `X` threads (`X > 1`).

```terminal
# qconf -spl | grep mpi
mpi
mpi.16
mpi.2
mpi.4
mpi.8
```

- :arrow_up: [Table of Contents](home)
