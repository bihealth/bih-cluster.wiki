# How-To: Connect to High-memory Nodes

## Prequisites

You have to register with [hpc-gatekeeper@bihealth.de](mailto:hpc-gatekeeper@bihealth.de) for requesting access.
Register on [User Self Organisation High-Memory Nodes](User-Self-Organisation-High-Memory-Nodes) after registering with hpc-gatekeeper.

Afterwards, you can connect to the High-Memory using the `highmem` SGE project (see below).

## How-To

In the cluster there are four High-memory used which can be used:

```
[jcichy_m@med-login2 ~]$ qconf -shgrp "@highmem"
group_name @highmem
hostlist med0401 med0402 med0403 med0404
```

To connect to one of them, use the below command from login node:
```
[jcichy_m@med-login2 ~]$ qrsh -P highmem  -now no
[jcichy_m@med0403 ~]$
```
You can also pick one of the hostnames:

```
# qrsh -P highmem -l hostname=med0401 -now no
[jcichy_m@med0401 ~]#

```

After successfull login, you can see that you are in "highmem" queue:

```
# qstat -u jcichy_m
job-ID  prior   name       user         state submit/start at     queue                          slots ja-task-ID
-----------------------------------------------------------------------------------------------------------------
4908835 0.50000 QRLOGIN    jcichy_m     r     02/21/2018 10:55:30 highmem.q@med0401                  1

```
## Going On

- :arrow_up: [Table of Contents](home)
