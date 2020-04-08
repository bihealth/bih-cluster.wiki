**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# General Job Management

## Querying the job system

### `qstat`

Without any arguments, `qstat` prints the currently running and queued jobs.
Details about the job states are available in `qstat`, the most common ones are running (`r`), queued (`q`), waiting (`w`) on hold (`h`) and error (`E`).

```terminal
$ qstat
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID
-----------------------------------------------------------------------------------------------------------------
   2856 0.50500 QLOGIN     mholtgr      r     09/02/2015 09:19:45 all.q@med0223.hpc.bihealth.de      1        
   2875 0.50823 bam2fastq. mholtgr      r     09/02/2015 10:39:15 all.q@med0220.hpc.bihealth.de      2        
   2884 0.50500 QLOGIN     mholtgr      r     09/02/2015 11:00:01 all.q@med0219.hpc.bihealth.de      1        
   2918 0.50500 snake_job. mholtgr      r     09/02/2015 11:03:46 all.q@med0226.hpc.bihealth.de      1        
   2919 0.50500 snakejob.d mholtgr      r     09/02/2015 11:04:01 all.q@med0226.hpc.bihealth.de      1        
...
   2966 0.60500 snakejob.n mholtgr      r     09/02/2015 11:27:16 all.q@med0232.hpc.bihealth.de     32        
   2967 0.60500 snakejob.m mholtgr      r     09/02/2015 11:37:01 all.q@med0215.hpc.bihealth.de     32        
   2968 0.60500 snakejob.m mholtgr      qw    09/02/2015 11:26:57                                   32        
   2969 0.60500 snakejob.l mholtgr      qw    09/02/2015 11:36:57                                   32        

```

The argument `-j` can be used to query for details for a specific job

```terminal
$ qstat -j 2856
==============================================================
job_number:                 2856
submission_time:            Wed Sep  2 09:19:45 2015
owner:                      mholtgr
uid:                        22933
group:                      mholtgr
gid:                        22933
sge_o_home:                 /home/mholtgr
sge_o_log_name:             mholtgr
sge_o_path:                 /opt/sge/bin:/opt/sge/bin/lx-amd64:/usr/local/bin:/usr/bin
sge_o_shell:                /bin/bash
sge_o_workdir:              /home/mholtgr
sge_o_host:                 med-login<X>
account:                    sge
stderr_path_list:           NONE:NONE:/dev/null
mail_list:                  mholtgr@med-login2.hpc.bihealth.de
notify:                     FALSE
job_name:                   QLOGIN
stdout_path_list:           NONE:NONE:/dev/null
jobshare:                   0
restart:                    n
env_list:                   TERM=xterm,QRSH_PORT=med-login<X>.hpc.bihealth.de:55665
binding:                    NONE
job_type:                   immediate
usage         1:            cpu=03:39:16, mem=38088.18447 GB s, io=373.94494 GB, vmem=N/A, maxvmem=4.271G
binding       1:            NONE
scheduling info:            (Collecting of scheduler job information is turned off)
```

### `qhost`

The command `qhost` gives information about the cluster's hosts.
You should note that the `LOAD` value is not very reliable.

```terminal
$ qhost
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
filesrv                 -               -    -    -    -     -       -       -       -       -
med0201                 lx-amd64       32    2   16   32     -  125.7G       -    4.0G       -
med0202                 lx-amd64       32    2   16   32  0.01  125.7G    5.3G    4.0G     0.0
...
med0215                 lx-amd64       32    2   16   32 29.54  125.7G    8.7G    4.0G     0.0
med0217                 lx-amd64       32    2   16   32  1.37  125.7G    8.3G    4.0G   74.7M
med0218                 lx-amd64       32    2   16   32  1.56  125.7G    8.0G    4.0G   23.7M
...
```

You can get an overview of the running hosts using `qhost -j`

```terminal
$ qhost -j | grep -v SLAVE
HOSTNAME                ARCH         NCPU NSOC NCOR NTHR  LOAD  MEMTOT  MEMUSE  SWAPTO  SWAPUS
----------------------------------------------------------------------------------------------
global                  -               -    -    -    -     -       -       -       -       -
filesrv                 -               -    -    -    -     -       -       -       -       -
med0201                 lx-amd64       32    2   16   32     -  125.7G       -    4.0G       -
med0202                 lx-amd64       32    2   16   32  0.01  125.7G    5.3G    4.0G     0.0
med0203                 lx-amd64       32    2   16   32  0.03  125.7G    5.3G    4.0G     0.0
...
   job-ID  prior   name       user         state submit/start at     queue      master ja-task-ID
   ----------------------------------------------------------------------------------------------
      2967 0.60500 snakejob.m mholtgr      r     09/02/2015 11:37:01 all.q@med0 MASTER        
med0217                 lx-amd64       32    2   16   32  1.39  125.7G    8.3G    4.0G   74.7M
      2932 0.60500 snakejob.l mholtgr      r     09/02/2015 11:04:01 all.q@med0 MASTER        
med0218                 lx-amd64       32    2   16   32  1.51  125.7G    8.1G    4.0G   23.7M
      2937 0.60500 snakejob.l mholtgr      r     09/02/2015 11:04:01 all.q@med0 MASTER        
med0219                 lx-amd64       32    2   16   32  4.58  125.7G    6.2G    4.0G     0.0
      2884 0.50500 QLOGIN     mholtgr      r     09/02/2015 11:00:01 all.q@med0 MASTER        
      2926 0.50500 snakejob.d mholtgr      r     09/02/2015 11:04:01 all.q@med0 MASTER        
      2933 0.50500 snakejob.d mholtgr      r     09/02/2015 11:04:01 all.q@med0 MASTER        
      2941 0.50500 snakejob.d mholtgr      r     09/02/2015 11:04:02 all.q@med0 MASTER        
      2946 0.50500 snakejob.d mholtgr      r     09/02/2015 11:04:03 all.q@med0 MASTER        
...
```

## Updating Submitted Jobs

### `qalter`

In the case that you want to change job propertie (such as the length of the job duration), you can use `qalter` for this.

```terminal
$ qalter -l h_rt=200:00:00 2967
```

However, note the following restriction in the SGE 8.1.3pre manual:

> An option specified with qalter completely replaces any parameters previously specified for the job by that option, e.g. if the job has a resource requirement corresponding to -l h_rt=3600,h_vmem=2G, then after a qalter -l h_rt=7200, the resource  requirement is simply h_rt=7200; it is not currently possible to override one or more values.

## Further Reading

For a different take on this, you can also try Altuna's tutorial:

- http://bioinformatics.mdc-berlin.de/intro2UnixandSGE/sun_grid_engine_for_beginners/README.html

Array jobs are explained here:

- http://wiki.gridengine.info/wiki/index.php/Simple-Job-Array-Howto

## Going On

- :arrow_right: [On Cluster Queues](Manual-Job-Management-On-Cluster-Queues)
- :arrow_up: [Table of Contents](home)
