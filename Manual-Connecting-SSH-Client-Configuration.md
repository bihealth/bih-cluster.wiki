**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# SSH Client Configuration

This document describes how to comfortably perform an SSH connection to the cluster.
The details of configurating the SSH key agent are a bit terse, but you will have good success searching for SSH client configuration on Google.

## Creating SSH Configuration

Add the following lines to your `~/.ssh/config` file for more comfortable access to the cluster.
Replace `MDC_USER_NAME` with your MDC user name.

```
Host bihcluster
    ForwardAgent yes
    ForwardX11 yes
    HostName med-login1.bihealth.org
    User MDC_USER_NAME
    RequestTTY yes

Host bihcluster2
    ForwardAgent yes
    ForwardX11 yes
    HostName med-login2.bihealth.org
    User MDC_USER_NAME
    RequestTTY yes

Host bihcluster3
    ForwardAgent yes
    ForwardX11 yes
    HostName med-login3.bihealth.org
    User MDC_USER_NAME
    RequestTTY yes
```

Now, you can do type the following (and you don't have to remember the IP of the login node any more).

```
$ ssh bihcluster
```

You can also chain the commands to directly execute `qrsh` after your SSH connection.

```
$ ssh bihcluster qrsh
...
med0123 $
```

The configuration work for you inside CUBI or MDC.
If you are located anywhere else, you can use the following `~/.ssh/config` lines.

```
Host mdcjail
    ForwardAgent yes
    ForwardX11 yes
    HostName ssh1.mdc-berlin.de
    User MDC_USER_NAME
    RequestTTY yes
```

Now, do

```
# ssh mdcjail ssh -A -t -l MDC_USER med-login<X>
```

* `<X>` can be either `1` or `2`

## Going On

- :arrow_right: [From Login to Compute Node](Manual-Connecting-From-Login-to-Compute-Node)
- :arrow_left: [Connecting via SSH](Manual-Connecting/Connecting via SSH)
- :arrow_up: [Table of Contents](home)
