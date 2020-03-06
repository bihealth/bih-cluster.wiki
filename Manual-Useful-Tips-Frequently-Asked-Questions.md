Table of Contents
=================

* [Frequently Asked Questions](#frequently-asked-questions)
    * [What is this Wiki?](#what-is-this-wiki)
    * [Where can I get help](#where-can-i-get-help)
    * [I'd like to learn more about SGE](#id-like-to-learn-more-about-sge)
    * [What is the difference between MAX and BIH cluster? What is their relation?](#what-is-the-difference-between-max-and-bih-cluster-what-is-their-relation)
      * [Administriva](#administriva)
      * [Hardware and Systems](#hardware-and-systems)
      * [Bioinformatics Software](#bioinformatics-software)
    * [Resizing my terminal breaks long bash lines/top/vim. What's this?](#resizing-my-terminal-breaks-long-bash-linestopvim-whats-this)
    * [My SSH sessions break with "`packet_write_wait: Connection to XXX : Broken pipe`". How can I fix this?](#my-ssh-sessions-break-with-packet_write_wait-connection-to-xxx-broken-pipe-how-can-i-fix-this)
    * [My job terminated before being done. What happened?](#my-job-terminated-before-being-done-what-happened)
    * [How can I create a new project?](#how-can-i-create-a-new-project)
    * [I have a problem with my SSH key, help!](#i-have-a-problem-with-my-ssh-key-help)
    * [I have a problem with logging into the cluster, help!](#i-have-a-problem-with-logging-into-the-cluster-help)
    * [I cannot create PNGs in R](#i-cannot-create-pngs-in-r)
    * [My jobs don't get scheduled](#my-jobs-dont-get-scheduled)
    * [My jobs don't run in the queue I expect](#my-jobs-dont-run-in-the-queue-i-expect)
    * [My jobs get killed after four hours](#my-jobs-get-killed-after-four-hours)
    * [I'm getting "no suitable queues" errors](#im-getting-no-suitable-queues-errors)
    * [How can I mount a network volume from elsewhere on the cluster?](#how-can-i-mount-a-network-volume-from-elsewhere-on-the-cluster)
    * [Why can I not mount a network volume from elsewhere on the cluster?](#why-can-i-not-mount-a-network-volume-from-elsewhere-on-the-cluster)
    * [How can I then access the files from my workstation/server?](#how-can-i-then-access-the-files-from-my-workstation-server)
    * [How can I circumvent "invalid instruction" (signal 4) errors?](#how-can-i-circumvent-invalid-instruction-signal-4-errors)
    * [Where should my (Mini)conda install go?](#where-should-my-miniconda-install-go)
    * [I have problems connecting to the GPU node! What's wrong?](#i-have-problems-connecting-to-the-gpu-node-whats-wrong)
    * [How can I access graphical user interfaces (such as for Matlab) on the cluster?](#how-can-i-access-graphical-user-interfaces-such-as-for-matlab-on-the-cluster)

# Frequently Asked Questions

## What is this Wiki?

This is the BIH cluster documentation that was created and is maintained by [CUBI, the Core Unit Bioinformatics of the BIH].
The aim is to gather the information for using the cluster efficiently and helping common issues andproblems.

## Where can I get help

- First, contact [bih-cluster@charite.de](mailto:bih-cluster@charite.de) with your question.
  Here, administrators, CUBI, and other users alike are subscribed and can answer your question.
- For problems while connecting and logging in, please contact [helpdesk@mdc-berlin.de](mailto:helpdesk@mdc-berlin.de).

## I'd like to learn more about SGE

- You can use `man sge_intro` on the cluster for reading the SGE man pages.
- See [Resources Elsewhere on the Interent](External-Resources-Internet-Manuals)

## What is the difference between MAX and BIH cluster? What is their relation?

### Administriva

- The BIH cluster is the cluster of the Berlin Institute of Health (BIH) and is located in Buch and operated by MDC IT.
  MDC IT performs the administration for the BIH and the BIH cluster uses the authentication (user/password/groups) infrastructure of the MDC.
  Thus you have to get an MDC account for using the BIH cluster.
  Systems support can be requested from helpdesk@mdc-berlin.de as for the MAX cluster.
- The MAX cluster is the cluster of the Max Delbrueck Center (MDC) in Buch.
  This cluster is used by the researchers at MDC and integrates a lot of infrastructure of the MDC.

Request for both systems are handled separately, depending on the user's affiliation with research/service groups.

### Hardware and Systems

- Both clusters consist of similar hardware for the compute nodes and both feature a DDN system at different number of nodes and different storage volume.
- Both clusters run CentOS and provide the SGE queueing system.
- The BIH cluster has a significantly faster internal network (40GB/s optical).

### Bioinformatics Software

- On the BIH cluster, users can install their own bioinformatics software in their user directory.
- On the MAX cluster, users can also install their own software or use [software provided by Altuna Akalin's group at MDC](http://bioinformatics.mdc-berlin.de/resources.html#other-it-services).

## Resizing my terminal breaks long bash lines/top/vim. What's this?

You probably used `qlogin` for connecting from the login node to a compute node.
Don't do this.
Use `qrsh` instead.

## My SSH sessions break with "`packet_write_wait: Connection to XXX : Broken pipe`". How can I fix this?

Try to put the following line at the top of your `~/.ssh/config`.

```
ServerAliveInterval 30
```

This will make `ssh` send an empty network package to the server.
This will prevent network hardware from thinking your connection is unused/broken and terminating it.

If the problem persists, please report it to hpc-helpdesk@bihealth.de.

## My job terminated before being done. What happened?

You can use `qacct -j $JOBID` for looking at the reason for job termination.
See below for an example into the `failed` line.

```
failed       37  : qmaster enforced h_rt, h_cpu, or h_vmem limit
```

Here, the job was killed as it was killed as it ran longer than allowed by `h_rt`.
We can infer this from being run ~20 hours, the time given in the `category` line as `h_rt` in minutes (72,000 minutes = 20h).
Also, the memory usage was quite low.

```terminal
$ qacct -j 1197897
==============================================================
qname        all.q               
hostname     med0233             
group        mholtgr_usr         
owner        mholtgr             
project      NONE                
department   defaultdepartment   
jobname      snakejob.wgs_sv_singletons_filter.255.sh
jobnumber    1197897             
taskid       undefined
account      sge                 
priority     0                   
qsub_time    Mon Aug 15 07:48:30 2016
start_time   Mon Aug 15 07:48:42 2016
end_time     Tue Aug 16 03:48:43 2016
granted_pe   smp                 
slots        1                   
failed       37  : qmaster enforced h_rt, h_cpu, or h_vmem limit
exit_status  0                   
ru_wallclock 72001s
ru_utime     0.004s
ru_stime     0.013s
ru_maxrss    5.578KB
ru_ixrss     0.000B
ru_ismrss    0.000B
ru_idrss     0.000B
ru_isrss     0.000B
ru_minflt    769                 
ru_majflt    0                   
ru_nswap     0                   
ru_inblock   0                   
ru_oublock   168                 
ru_msgsnd    0                   
ru_msgrcv    0                   
ru_nsignals  0                   
ru_nvcsw     112                 
ru_nivcsw    5                   
cpu          72218.560s
mem          5.061KGBs
io           23.171GB
iow          0.000s
maxvmem      153.520MB
arid         undefined
ar_sub_time  undefined
category     -U bih-hpc-cubi -l h_rt=72000,h_vmem=10.00g -pe smp 1
```

## How can I create a new project?

You can create a project if you are either a group leader of an AG or a delegate of an AG.

In this case, please send an email to hpc-admin@bihealth.de and request a new project.

Please read the [User Management Documentation](bihealth/bih_cluster/blob/master/Administrative/User_Management.md) for more details.

## I have a problem with my SSH key, help!

Please contact [MDC Helpdesk](mailto:helpdesk@mdc-berlin.de) for help.
CUBI is also only a user on the BIH cluster and has no access to the user, password, or SSH keys registries.

## I have a problem with logging into the cluster, help!

See ["I have a problem with my SSH key, help!"](#i-have-a-problem-with-my-ssh-key-help)

## I cannot create PNGs in R

For using the `png` method, you need to have an X11 session running.
This might be the case if you logged into a cluster node using `qrsh` if configured correctly but is not the case if you submitted a bash job.
The solution is to use `xvfb-run` (xvfb = X11 virtual frame-buffer).

Here is the content of an example script:

```terminal
$ cat img.R 
#!/usr/bin/env Rscript

png('cars.png')
cars <- c(1, 3, 6, 4, 9)
plot(cars)
dev.off()
```

Here, it fails without X11:

```terminal
$ ./img.R 
Error in .External2(C_X11, paste("png::", filename, sep = ""), g$width,  : 
  unable to start device PNG
Calls: png
In addition: Warning message:
In png("cars.png") : unable to open connection to X11 display ''
Execution halted
```

Here, it works with  `xvfb-run`:

```terminal
$ xvfb-run ./img.R 
null device 
          1 
$ ls
cars.png  foo.png  img.R  Rplots.pdf
```

## My jobs don't get scheduled

Most likely, you are requesting more resources than available to the SGE project that your job assigned to.

**Call `qstat -j JOB_ID` to see information about scheduling.**

```terminal 
$ qstat -j 199833
scheduling info:            (-l h_rt=28800) cannot run in queue "all.q" because of cluster queue
                            (no project) does not have the correct project to run in cluster queue "critical.q"
                            (no project) does not have the correct project to run in cluster queue "long.q"
                            (no project) does not have the correct project to run in cluster queue "medium.q"
                            (no project) does not have the correct project to run in cluster queue "control.q"
```

You can solve this by

- assigning your job to a project that can fulfill the resource requirements, and/or
- lowering the running time and/or resource requirements.

## My jobs don't run in the queue I expect

The scheduling behaviour of SGE can sometimes be counter-intuitive.
It is very important to understand that SGE queues are where jobs run and not where they wait.
Also, projects only **allow** access to a queue but do not force a job into this queue.

For resolving this, go through the following points:

- Re-read the [Caveats section of On Cluster Queues](Manual-Job-Management-On-Cluster-Queues#Caveats).
- As best practice, use `-l h_rt=${time as HH:MM:SS}`, `-l h_vmem=${num}GB`, `-pe smp ${CORES}` for specifying your job's requirements.
  Use `-P ${project}` for selecting the priority by SGE project, or none if you are fine with the `all.q` queue.
  Make sure that the selected SGE project allows for your jobs' requiremetns.
  The scheduler will then find an appropriate slot for you (this part is currently, as of September 4, 2017, still subject to fine-tuning).
- You can force jobs into a queue, e.g., by using `-q medium.q` or `-q long.q`.
  However, you will not benefit from the `all.q` with its huge number of available slots  if you have short jobs.
- Send an email to hpc-helpdesk@bihealth.de with further questions if you still cannot resolve it.

## My jobs get killed after four hours

This is probably answered by the answer to [My jobs don't run in the queue I expect](#my-jobs-dont-run-in-the-queue-i-expect).

## I'm getting "no suitable queues" errors

If you are using DRMAA (e.g., via Snakemake) then you might see the following in your log files:

```
drmaa.errors.DeniedByDrmException: code 17: error: no suitable queues
```

This is most probably caused by (a) your job requesting resources that are (b) not available through the SGE project/queue you are requesting.
For example, jobs running for more than 4 hours have to be explicitely scheduled in a project allowing for such running times (e.g., the `medium` project).

Make sure to put `"-P medium"` into you the `--drmaa` parameter of your Snakemake call.

In addition or instead of this, you can make your jobs shorter such that you can specify `-l h_rt=04:00:00` and you can benefit from the high core count availalbe to `all.q`.

## How can I mount a network volume from elsewhere on the cluster?

You cannot.

## Why can I not mount a network volume from elsewhere on the cluster?

For performance and stability reasons.
Network volumes are notorious for degrading performance, depending on the used protocol, even stability.

## How can I then access the files from my workstation/server?

You can transfer files to the cluster through Rsync over SSH or through SFTP to the `med-transfer1` or `med-transfer2` node.

**Do not transfer files through the login nodes.**
Large file transfers through the login nodes can cause performance degradation for the users with interactive SSH connections.

## How can I circumvent "invalid instruction" (signal 4) errors?

Make sure that software is compiled with "sandy bridge" optimizations and no later one.
E.g., use the `-march=sandybridge` argument to the GCC/LLVM compiler executables.

If you absolutely need it, there are some boxes with more recent processors in the cluster (e.g., Haswell architecture).
Look at the `/proc/cpuinfo` files for details.

## Where should my (Mini)conda install go?

As conda installations are big and contain many files, they should go into your `work` directory.
**E.g., `/fast/users/$USER/work/miniconda` is appropriate.**

## I have problems connecting to the GPU node! What's wrong?

Also comes in the flavour **'Your "qrsh" request could not be scheduled, try again later. Help!**.

Please check whether there might be other jobs waiting in front of you!

```
#  qstat -q gpu.q -u '*'
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID
-----------------------------------------------------------------------------------------------------------------
3106636 0.50000 snakejob.t schubacm_c   r     07/09/2019 01:52:26 gpu.q@med0405                      1       
7772511 0.00000 cleftdyn_r wneuber_m    qw    06/04/2019 12:55:01                                   16       
7772513 0.00000 cleftdyn_r wneuber_m    qw    06/04/2019 12:56:30                                   32       
3106637 0.00000 snakejob.t schubacm_c   qw    07/08/2019 13:12:15                                    1       
3106638 0.00000 snakejob.t schubacm_c   qw    07/08/2019 13:12:15                                    1       
3106639 0.00000 snakejob.t schubacm_c   qw    07/08/2019 13:19:54                                    1       
```

To make an interactive job wait until it can start, you can use

```
# qsub -now no
```

## How can I access graphical user interfaces (such as for Matlab) on the cluster?

1. First of all, you will need an X(11) server on your local machine (see [Wikipedia: X Window System](https://en.wikipedia.org/wiki/X_Window_System).
  This server offers a "graphical surface" that the programs on the cluster can then paint on.
2. You need to make sure that the programs running on the cluster can access this graphical surface.
    - Generally, you need to connect to the login nodes with X forwarding.
      Refer to the manual of your SSH client on how to do this (`-X` for Linux/Mac `ssh`
    - As you should not run compute-intensive programs on the login node, connect to a cluster node with X forwarding.
      With SGE, this is done using `qlogin` (instead of `qrsh`).

Also see:

- [Running graphical(X11) applications on Windows](https://gitlab.com/bihealth/bih_cluster/wikis/Manual-Connecting-Connecting-X11-Windows)
- [Running graphical(X11) applications on Linux](Manual-Connecting-Connecting-X11-Linux)

## Going On

- :arrow_up: [Table of Contents](home)
