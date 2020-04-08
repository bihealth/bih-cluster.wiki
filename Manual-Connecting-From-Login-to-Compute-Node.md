**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# From Login to Compute Node

The login nodes are not to be used for computation but only for connecting to the cluster. For this, you should use the `qrsh` command.

:warning: Although also available, please don't use the `qlogin` command since it might not run stable.

## Base Usage

```terminal
med-login<X> $ qrsh
Last login: Thu Aug  4 14:56:30 2016 from med-login<X>
med0101 $
```

* `X`: please look at the [front page](home) for the current med-login

## Connecting to a Specific Host

The `qrsh` command accepts similar commands as `qsub`.
Thus, you can try connecting to a specific host with `-l hostname=XXX`.

```terminal
med-login<X> $ qrsh -l hostname=med0101
Last login: Wed Jul 20 14:55:10 2016 from med-login<X>
med0101 $
```

- `X`: please look at the [front page](home) for the current med-login
- :exclamation: Note that there only is a certain number of slots for interactive jobs available on each node, thus this might fail.

## Connecting with Specified Resources

It might be that your interactive session kills a command with unclear error message such as `segmentation fault`. A solution can be to increase the memory that is set as default when you login to a node:

```terminal
$ qrsh -l h_vmem=30g
```

:warning: Please note that we encourage you to submit jobs using `qsub`.

## Connecting to a GPU node

There is one node on the cluster that has two GPU processors. They are Nvidia Tesla K20xm GPU's. If you are an authorized user of this node, you can request to login with `-l gpu=#` where `#` is the number of GPU's you need to use (1 or 2). If a GPU is available, you will be given access to the node. The same syntax and restrictions apply to qsub when submitting jobs.

## Going On

- :arrow_left: [SSH Client Configuration](Manual-Connecting-SSH-Client-Configuration)
- :arrow_up: [Table of Contents](home)
