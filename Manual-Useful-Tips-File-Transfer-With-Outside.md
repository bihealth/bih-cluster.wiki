**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# File Transfer with the Outside World

This article gives information on file transfer with the outside world.

:warning: When copying data privacy-sensitive data, make sure to follow the appropriate policies.

## On Cluster Nodes

The cluster nodes have access to the internet via HTTP, HTTPS, FTP, and SFTP.
Thus the following all work.

```terminal
$ wget http://www.example.com
$ wget https://www.example.com
$ wget ftp://www.example.com
$ scp example.com:path/to/file .
```

## Workstations with Direct Network Cluster Access

If you can directly connect to the login node from your workstation, things are simple.
You can simply use `scp` for copying files between your machine and the cluster.
The following assumes that you follow our [SSH Client Configuration](Manual-Connecting-SSH-Client-Configuration) guide for easy access.

```terminal
$ scp local/path/to/file bihcluster:cluster/path/to/file
```

## Going through the MDC Jail Node

If you do *not* have direct access, you first have to setup an [SSH tunnel](https://duckduckgo.com/?q=ssh+tunnel+scp).

First, open a terminal, and issue the following command:

```terminal
$ ssh -L 8420:med-login<X>.bihealth.org:22 ${MDC_USER}@ssh1.mdc-berlin.de
```

* `<X>` can be either `1` or `2`.

Notes:

- `ssh1.mdc-berlin.de` is the name of the MDC jail node which is available internet-wide
- `${MDC_USER}` is your MDC/BIH cluster user name

This now makes the port `8420` on your `localhost` forward to the cluster login node on port `22` through the MDC jail node.
You can now use `localhost:8420` as if you were connected directly to the cluster.

In a second terminal, you can now do the following:

```terminal
$ scp -P 8420 -l ${MDC_USER} local/path/to/file localhost:cluster/path/to/file
```

Similarly, you can copy files from the cluster using

```terminal
$ scp -P 8420 -l ${MDC_USER} localhost:cluster/path/to/file local/path/to/file
```

Or (as recommended) use rsync

```terminal
$ rsync -auvPe "ssh -p 8420" ${MDC_USER}@localhost:/some/path .
```

:information_source: The MDC jail node is quite flaky :unamused: and slow :snail: in our experience.
If your transfer is stalling, try cancelling the connection and reconnecting.

## Going On

- :arrow_up: [Table of Contents](home)
