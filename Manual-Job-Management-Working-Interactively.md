**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Working Interactively

>>>
:exclamation: 
NB that interactive session are terminated after 14 days.
Also see [Interactive Sessions in On Cluster Queues](Manual-Job-Management-On-Cluster-Queues#interactive-session).
:exclamation: 
>>>

## Default

Working interactively on the command line is comparable to starting a job on the cluster that instantly executes a bash. Hence you need to request resources for interactive work the same way as with submitted jobs. By default interactive sessions get granted one slot and 1GB RAM, i.e. `-pe smp 1 -l h_vmem=1G`. Especially, for Java VM the RAM quota is not sufficient and you need to request more RAM as described in the next section.

## Custom

We strongly recommend you to use [job script](Manual-Job-Management-Writing-and-Submitting-Job-Scripts) for large-scale data processing as this makes things more reproducible.
There are some situations when you will want to use interactive jobs with larger CPU and memory requirements.
For example, you might need a lot of memory for your R session that will not run on your desktop or you might just need to perform a one-off computation using STAR which is known for being memory hungry.

This document describes how to run jobs with considerable memory or CPU requirement interactively.

### Connecting to a Node with Resource Requirements

```terminal
$ qrsh -now no -pe smp 4 -l h_vmem=3g
Last login: Wed May 18 10:24:59 2016 from med-login1
$ R
R version 3.2.4 (2016-03-10) -- "Very Secure Dishes"
[...]
```

This will create a new remote session and reserve four cores (or "slots" in SGE-speak) with 3 GB of RAM each (= 12 GB of RAM).
The second command then launches an R session.
The `-now no` argument enables the scheduling in an "interactive" SGE queue and allows us to give the memory requirements. 

>
Be aware that interactive sessions with resource requirements by default are scheduled in `all.q` and hence terminate after 4 hours. If you require more compute time, explicitly schedule your session accordingly with option `-P <medium|long>` to use the `long.q` or `medium.q` queue.

>
Note that starting large jobs after a plain `qrsh` is not a good idea as your requirements might collide with another user.
This violates the current fair use policy on the cluster.
>

### Directly Starting R on a Cluster Node

```terminal
$ qrsh -now no -pe smp 4 -l h_vmem=3g 'R --no-save'
R version 3.2.4 (2016-03-10) -- "Very Secure Dishes"
[...]
```

## Going On

- :arrow_left: [Control Job Script Submitting](Manual-Job-Management/Control-Job-Script-Submitting)
- :arrow_up: [Table of Contents](home)
