**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Cubit Tools: Using Environment Modules

:warning: DEPRECATED :zzz:

**This part will describe how to access the tools (and why you have to do it
this way).**
 scientific computing and especially reproducible research the user wants to
access a certain version of a tool, given by the paper whose results he wants
to reproduce. This can be a tedious task and managing the tools and different
versions can get confusing easily. This is the point where environment modules
come in handy.

The main purpose of environment modules is to make different versions of one
specific software available for the users, such that they can independently and
easily load different versions of the tools with a simple command.

The following commands will get you going:

| Description            | Command                              |
|------------------------|--------------------------------------|
| List available modules | `module avail`                       |
| List loaded modules    | `module list`                        |
| Load module            | `module load MODULENAME[/VERSION]`   |
| Unload module          | `module unload MODULENAME[/VERSION]` |
| Unload everything      | `module purge`                       |
| Switch versions        | `module switch MODULENAME/VERSION`   |

For more information we refer to the environment modules documentation at
http://modules.sourceforge.net/man/module.html

#### Example

Listing all loaded modules:
```
$ module list
  No Modulefiles Currently Loaded.
```

Listing all available modules:
```
$ module avail

----------------------- /fast/projects/cubit/current/tools/easybuild/modules/all -----------------------
Autoconf/2.69-GCC-4.9.2                       netMHC/3.4a-foss-2015a-Python-2.7.9
Automake/1.15-GCC-4.9.2                       netMHC/4.0a-foss-2015a-Python-2.7.9
BCFtools/1.2-foss-2015a                       netMHCcons/1.1a-foss-2015a-Python-2.7.9
BCFtools/1.3.1-foss-2015a                     netMHCpan/2.8a-foss-2015a-Python-2.7.9
bcl2fastq/1.8.4-GCC-4.4.7                     numactl/2.0.10-GCC-4.9.2
bedops/v2.4.14                                numexpr/2.2.2-foss-2015a-Python-2.7.9
BEDTools/2.24.0-foss-2015a                    numpy/1.9.2-foss-2015a-Python-2.7.9
Biopython/1.61-foss-2015a-Python-2.7.9        Oncotator/v1.5.1.0-foss-2015a-Python-2.7.9
BLAST/2.2.26-Linux_x86_64                     Oncotator/v1.8.0.0-foss-2015a-Python-2.7.9
BLAST+/2.2.30-foss-2015a-Python-2.7.9         OpenBLAS/0.2.13-GCC-4.9.2-LAPACK-3.5.0
Blat/36x1                                     OpenMPI/1.8.4-GCC-4.9.2
Boost/1.44.0-GCC-4.4.7                        OptiType/v1.0-cubi20150701-foss-2015a-Python-2.7.9
Boost/1.57.0-foss-2015a-Python-2.7.9          OptiType/v1.1-cubi20151125-foss-2015a-Python-2.7.9
...
```

Loading a module normally requires the version number. It is possible to load
it without giving the version number, but it is not always clear which version
will be loaded:
```
$ module load BWA/0.7.12-foss-2015a
$ bwa

Program: bwa (alignment via Burrows-Wheeler transformation)
Version: 0.7.12-r1039
Contact: Heng Li <lh3@sanger.ac.uk>
```

Listing all loaded modules files will give BWA and the according toolchain that
will be loaded automatically:
```
$ module list
Currently Loaded Modulefiles:
  1) GCC/4.9.2                                7) FFTW/3.3.4-gompi-2015a
  2) numactl/2.0.10-GCC-4.9.2                 8) ScaLAPACK/2.0.2-gompi-2015a-OpenBLAS-0.2.13-LAPACK-3.5.0
  3) hwloc/1.10.0-GCC-4.9.2                   9) foss/2015a
  4) OpenMPI/1.8.4-GCC-4.9.2                 10) zlib/1.2.8-foss-2015a
  5) OpenBLAS/0.2.13-GCC-4.9.2-LAPACK-3.5.0  11) BWA/0.7.12-foss-2015a
  6) gompi/2015a
```

Unload module. Unfortunately it does not unload all dependencies, so the
toolchain modules are still loaded. They would need to be unloaded all by hand.

```
$ module unload BWA
$ module list
Currently Loaded Modulefiles:
  1) GCC/4.9.2                                6) gompi/2015a
  2) numactl/2.0.10-GCC-4.9.2                 7) FFTW/3.3.4-gompi-2015a
  3) hwloc/1.10.0-GCC-4.9.2                   8) ScaLAPACK/2.0.2-gompi-2015a-OpenBLAS-0.2.13-LAPACK-3.5.0
  4) OpenMPI/1.8.4-GCC-4.9.2                  9) foss/2015a
  5) OpenBLAS/0.2.13-GCC-4.9.2-LAPACK-3.5.0  10) zlib/1.2.8-foss-2015a
```

To unload everything at once, we recommend to use the `purge` command:

```
$ module purge
$ module list
No Modulefiles Currently Loaded.
```

## Navigation

- :arrow_left: [Introduction](Cubit-Introduction)
- :arrow_right: [Tools: Available Software](Cubit-Tools-Available-Software)
- :arrow_up: [Table of Contents](home#-cubit-preinstalled-programs-and-data)