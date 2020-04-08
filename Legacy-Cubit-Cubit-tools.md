**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Cubit Tools - Conda Edition

In this version of cubit, we provide you with a miniconda installation and
two pre-defined environments. The installations are central, but you can define
your own environments.

As with the old installation, we rely on environment modules. But in this version
the module load command loads a whole conda installation + pre-defined environment.

If you are running your own conda installation, you don't need to use cubit conda.
It is only available once you loaded it via environment modules.

## Change module path (BETA)

While we didn't ship this cubit version, you have to activate it by changing
the module file to point to this new cubit installation. You can do so by
typing:

```terminal
$ module purge
$ module unuse /fast/projects/cubit/current/tools/easybuild/modules/all
$ module use /fast/projects/cubit/modules
```

This can also be added to your `~/.bashrc` if you plan to use it in your
every day work.

## Load cubit

The miniconda installation is not directly available when you log into the
cluster. This has the advantage that if you want to fiddle around with your
own conda installation that there are not interferences. To load the
miniconda installation the pre-defined environments, use:

```terminal
$ module load cubit/17.07_conda-4.3
```

From here on the default environment is activated. It runs on Python 3.5.
To get a list of all the installed modules, use:

```terminal
$ conda list
```

To get an overview of all available environments, type:

```terminal
$ conda info --envs
```

## Change environment

The default environment runs on Python 3.5. If you want to have a Python 2.7
environment just type:

```terminal
$ source activate py27
```

The list of installed tools changed slightly, because not all tools are
compatible with Python 2.7. On the other hand some other tools are installed
that are not compatible with Python 3.5. To deactivate the environment again,
use:

```terminal
$ source deactivate py27
```

## Create your own environment

With the default installations we already provide the mostly used tools for
bioinformatic analysis. If you need your own installations, create your own
environment:

```terminal
$ conda create --name myenv
$ source activate myenv
```

You can then use conda to install your required software packages, e.g.:

```terminal
$ conda install bwa
```

## Cloning an environment :warning:

An alternative is to clone the pre-defined environments, e.g.:

```terminal
$ conda create --name cloneenv --clone root
```

:warning: Please note that this will take some time and will bring an overhead of packages you might not need.

## Static Data

When you load the conda cubit version with `module load`, an environment variable `$STATICDATA` is set that points to the corresponding static data directory, e.g.:

```terminal
$ bwa mem $STATICDATA/precomputed/BWA/0.7.15/GRCh37/hs37d5/hs37d5.fa reads.fq.gz
```

```terminal
$ tree -L 1 $STATICDATA
/fast/projects/cubit/17.07_conda-4.3/static_data
├── annotation
├── app_support
├── db
├── exome_panel
├── exon_list
├── incoming
├── log
├── precomputed
├── reference
├── scripts
└── tmp
```

## Fallback

To fall back to the old cubit installation, simply issue the following commands:

```terminal
$ module purge
$ module unuse /fast/projects/cubit/modules
$ module use /fast/projects/cubit/current/tools/easybuild/modules/all
```

Please don't forget to remove the entries for switching to the new cubit version from your `.bashrc` if you added them.