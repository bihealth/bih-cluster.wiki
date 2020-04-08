**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Cubit Tools: Packrat

:warning: DEPRECATED :zzz:

The R package management is encapsulated from the normal software installation
process. Since the installation of R packages underlies mostly a dynamic
behaviour, we decided to provide a system to generate a virtual environment for
every project. For a certain project, the user can then install R packages in
the required version by him/herself. This means the installation of R packages
is left to the user and each project contains all the needed R packages. This
also means that the R packages exists multiple times in different projects.

Technically speaking, the sources for each package are fetched and installed
into the project directory. Whenever your project is shipped, the compiled
packages themselves will be removed. A person who is using your project will
automatically get the sources compiled of the packages you installed
previously.

### packrat example

On the console, first create your project dir and start R:
```
$ mkdir myproject
$ module load R
$ R
```

Currently your library path is set to somewhere where you are not allowed to install packages. Execute the following command inside R:
```
> .libPaths()
[1] "/vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library"
```

Inside R, initialize packrat in your project folder. This will install packrat
to your project such that someone who will use your project doesn't need to
install packrat himself. Also, it will create a folder named `packrat` in your
project folder. Don't be irritated by that.
```
> packrat::init("myproject") # or packrat::init() will initialize a project in the current directory
Initializing packrat project in directory:
- "/home/ostolpe/myproject"
-
- Adding these packages to packrat:
-             _      
-                 packrat   0.4.4
-
-                 Fetching sources for packrat (0.4.4) ... OK (CRAN current)
-                 Snapshot written to '/home/ostolpe/myproject/packrat/packrat.lock'
-                 Installing packrat (0.4.4) ... OK (built source)
-                 Initialization complete!
-                 Packrat mode on. Using library in directory:
-                 - "/home/ostolpe/myproject/packrat/lib"
-
```

You can also see that your library path has changed and points now to
subfolders in your project directory:
```
> .libPaths()
> [1] "/home/ostolpe/myproject/packrat/lib/x86_64-unknown-linux-gnu/3.2.0"
> [2] "/home/ostolpe/myproject/packrat/lib-ext"                           
> [3] "/home/ostolpe/myproject/packrat/lib-R"      
```

If you open another console, you can see that there appears a directory named
`packrat` with the libraries installed (`lib`, `lib-R` and `lib-ext`
directories) and also the sources added (`src` directory). `packrat.opts`
contains options for packrat and `packrat.lock` keeps track of the installed
packages:
```
$ tree myproject/
myproject/
`-- packrat
    |-- init.R
    |-- lib
    |   `-- x86_64-unknown-linux-gnu
    |       `-- 3.2.0
    |           `-- packrat
    |               |-- DESCRIPTION
    |               |-- INDEX
    |               |-- Meta
    |               |   |-- Rd.rds
    |               |   |-- hsearch.rds
    |               |   |-- links.rds
    |               |   |-- nsInfo.rds
    |               |   `-- package.rds
    |               |-- NAMESPACE
    |               |-- R
    |               |   |-- packrat
    |               |   |-- packrat.rdb
    |               |   `-- packrat.rdx
    |               |-- help
    |               |   |-- AnIndex
    |               |   |-- aliases.rds
    |               |   |-- packrat.rdb
    |               |   |-- packrat.rdx
    |               |   `-- paths.rds
    |               |-- html
    |               |   |-- 00Index.html
    |               |   `-- R.css
    |               |-- resources
    |               |   |-- init-rprofile.R
    |               |   |-- init.R
    |               |   `-- mac_r_userlib.sh
    |               `-- rstudio
    |                   `-- rstudio-protocol
    |-- lib-R
    |   |-- base -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/base
    |   |-- compiler -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/compiler
    |   |-- datasets -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/datasets
    |   |-- grDevices -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/grDevices
    |   |-- graphics -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/graphics
    |   |-- grid -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/grid
    |   |-- methods -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/methods
    |   |-- parallel -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/parallel
    |   |-- splines -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/splines
    |   |-- stats -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/stats
    |   |-- stats4 -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/stats4
    |   |-- tcltk -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/tcltk
    |   |-- tools -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/tools
    |   `-- utils -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/utils
    |-- lib-ext
    |-- packrat.lock
    |-- packrat.opts
    `-- src
        `-- packrat
            `-- packrat_0.4.4.tar.gz

29 directories, 26 files
```

Now we install the package `reshape2` (this is an example, you could also install
any other package or multiple packages):
```
> install.packages("reshape2")
Installing package into '/home/ostolpe/myproject/packrat/lib/x86_64-unknown-linux-gnu/3.2.0'
(as 'lib' is unspecified)
also installing the dependencies 'stringi', 'magrittr', 'plyr', 'stringr', 'Rcpp'

[...]

** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (reshape2)
```

You can see that the sources and libraries now have been added to your project directory:
```
$ tree -L 5 myproject/
myproject/
`-- packrat
    |-- init.R
    |-- lib
    |   `-- x86_64-unknown-linux-gnu
    |       `-- 3.2.0
    |           |-- Rcpp
    |           |-- magrittr
    |           |-- packrat
    |           |-- plyr
    |           |-- reshape2
    |           |-- stringi
    |           `-- stringr
    |-- lib-R
    |   |-- base -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/base
    |   |-- compiler -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/compiler
    |   |-- datasets -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/datasets
    |   |-- grDevices -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/grDevices
    |   |-- graphics -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/graphics
    |   |-- grid -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/grid
    |   |-- methods -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/methods
    |   |-- parallel -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/parallel
    |   |-- splines -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/splines
    |   |-- stats -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/stats
    |   |-- stats4 -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/stats4
    |   |-- tcltk -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/tcltk
    |   |-- tools -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/tools
    |   `-- utils -> /vol/local/easybuild/software/R/3.2.0-foss-2015a-bare/lib/R/library/utils
    |-- lib-ext
    |-- packrat.lock
    |-- packrat.opts
    `-- src
        |-- Rcpp
        |   `-- Rcpp_0.11.6.tar.gz
        |-- magrittr
        |   `-- magrittr_1.5.tar.gz
        |-- packrat
        |   `-- packrat_0.4.4.tar.gz
        |-- plyr
        |   `-- plyr_1.8.3.tar.gz
        |-- reshape2
        |   `-- reshape2_1.4.1.tar.gz
        |-- stringi
        |   `-- stringi_0.5-5.tar.gz
        `-- stringr
            `-- stringr_1.0.0.tar.gz

35 directories, 10 files
```

To demonstrate how packrat works, we delete our lib directories. First, quit R:
```
> quit("n")
```

Then execute this command on the terminal:
```
$ rm -rf myproject/packrat/lib myproject/packrat/lib-R myproject/packrat/lib-ext
```

Now only the sources and tracking information are left:
```
$ tree myproject
myproject
`-- packrat
    |-- init.R
    |-- packrat.lock
    |-- packrat.opts
    `-- src
        |-- Rcpp
        |   `-- Rcpp_0.11.6.tar.gz
        |-- magrittr
        |   `-- magrittr_1.5.tar.gz
        |-- packrat
        |   `-- packrat_0.4.4.tar.gz
        |-- plyr
        |   `-- plyr_1.8.3.tar.gz
        |-- reshape2
        |   `-- reshape2_1.4.1.tar.gz
        |-- stringi
        |   `-- stringi_0.5-5.tar.gz
        `-- stringr
            `-- stringr_1.0.0.tar.gz

9 directories, 10 files
```

Going into the directory and starting R will instantly install the software again:
```
$ cd myproject
$ R
Packrat is not installed in the local library -- attempting to bootstrap an installation...
> Installing packrat into project private library:
- '/home/ostolpe/myproject/packrat/lib/x86_64-unknown-linux-gnu/3.2.0'
* installing *source* package 'packrat' ...
** package 'packrat' successfully unpacked and MD5 sums checked
** R
** inst
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded
* DONE (packrat)
> Attaching packrat
> Restoring library
Installing Rcpp (0.11.6) ... OK (built source)
Installing magrittr (1.5) ... OK (built source)
Installing stringi (0.5-5) ... OK (built source)
Installing plyr (1.8.3) ... OK (built source)
Installing stringr (1.0.0) ... OK (built source)
Installing reshape2 (1.4.1) ... OK (built source)
> Packrat bootstrap successfully completed. Entering packrat mode...
> Packrat mode on. Using library in directory:
> - "/home/ostolpe/myproject/packrat/lib"
```

**This is also the procedure for a project to ship: Delete the lib* directories
as described above before shipping the project.**

This was only a small introduction but should cover most of the use-cases.
packrat has more functionality. To find out more about it, we refer to the
[documentation](https://rstudio.github.io/packrat/).

### Shipping an R project

To ship an R project which involves packrat, we recommend to make sure that the
following files and directories exist. We also tell you to delete some
directories or ignore them when you pack a tarball or push them to git.

**1. Make sure that in your project folder a folder named `packrat` exist.**

**2. Make sure that in your project folder a file named `.Rprofile` exist. It should look like this (the version number might differ):**
```
#### -- Packrat Autoloader (version 0.4.4) -- ####
source("packrat/init.R")
#### -- End Packrat Autoloader -- ####
```
**3. From the `packrat` folder, exclude/delete the `lib`, `lib-R` and `lib-ext` folder.**

**4. Make also sure that the sources are contained (in folder `packrat/src`).**

**5. Your folder structure should look like this:**
```
myproject
`-- packrat
    |-- init.R
    |-- packrat.lock
    |-- packrat.opts
    `-- src
        |-- Rcpp
        |   `-- Rcpp_0.11.6.tar.gz
        |-- magrittr
        |   `-- magrittr_1.5.tar.gz
        |-- packrat
        |   `-- packrat_0.4.4.tar.gz
        |-- plyr
        |   `-- plyr_1.8.3.tar.gz
        |-- reshape2
        |   `-- reshape2_1.4.1.tar.gz
        |-- stringi
        |   `-- stringi_0.5-5.tar.gz
        `-- stringr
            `-- stringr_1.0.0.tar.gz
```

**6. If everything is fine, you can check it into git or make a tarball from it!**

## Problems and requests

If you ran into a problem, found a bug or if you have request for a new tool or
a different version of a tool, please use our ticket system (`Issues` on the
left-hand side). For requesting a new tool, please use the following form.
**Bold fields are mandatory**, but please provide as much information as you
can to ease the installation process.

### Request form for a new tool
* **Name and version**: _yes, please_
* **Link**: _Link to where we can find the sources and installation description_
* **Description**:
  * _What is the tool doing?_
  * _Is it a library or an executable (or both)?_
  * _Do we need to register somewhere for download?_
* Installation: _Do you have any experience with the installation, some obstacles you
    experienced that we should know about?_
* Dependencies: _Are there any known dependencies to other libraries or tools?_

## Navigation

- :arrow_left: [Tools: R Packages](Cubit-Tools-R-Packages)
- :arrow_right: [Static Data](Cubit-Static-Data)
- :arrow_up: [Table of Contents](home#-cubit-preinstalled-programs-and-data)