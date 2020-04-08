**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Connecting via SSH on Unix

This guide describes the connection using Linux.

## Activating your Key in the SSH Key Agent

Activate the key (if this is your first SSH key then it will be enabled by default) by making sure `ssh-agent` runs in the background

```
# eval "$(ssh-agent -s)"
```

and adding the key

```
# ssh-add
```

or if you created another key, specify the file name, e.g. `~/.ssh/mdc_id_rsa`

```
# ssh-add ~/.ssh/mdc_id_rsa
```

### MacOS

If you run into problems that your key is not accepted when connecting from MacOS,
please use:

```
# ssh-add -K
```

## Connect to the cluster

If you are within **CUBI**, **Charite** or the **MDC**, then one of the
following commands should work now (`<USERNAME>` is the cluster username
[composed of your institutes username and the appendix](Manual-Connecting-Connecting-via-SSH#prerequisites)). This will connect you to the login node.

```
# ssh -A -t -l <USERNAME> med-login<X>.bihealth.org
```

* `<X>` can be either `1` or `2`
* Use `med-login<X>` instead of `med-transfer<X>.bihealth.org` for file transfers!
* :exclamation: **Do not perform any computation on the login nodes**

### Connecting from outside of MDC network (for MDC Users only)

- :exclamation: Caution:

If you are `outside` of MDC or CUBI  then use the following two commands to
first connect from your client to the SSH gateway (`ssh1` aka `jail1`) and then
connect to the login node. Charite users have no possibility to connect from outside.
Note that for logging into the jail, the `<MDC_USER>` is required.

Make sure to add your key, otherwise the forwarding does not work:

```
$ ssh-add
```

Connect to the hop-node:

```
$ ssh -A -t -l <MDC_USER> ssh1.mdc-berlin.de
...
jail1 $ ssh -A -t -l <USERNAME> med-login<X>.bihealth.org
```

* `<X>` can be either `1` or `2`

On the cluster, the following brings you to a cluster node where you can
compute as much as the node can chew.

```
med-login<X> $ qrsh
```

## Connecting with another computer/laptop

If you need to connect to the cluster from another computer than the one
that contains the SSH keys that you submitted for the cluster login, you
have two possibilities.

1. Generate another SSH key pair and submit the public part as described
   beforehand.
2. Copy your _private_ part of the SSH key (`~/.ssh/id_rsa`) to the second
   computer into the same location. :exclamation: **Do not leave the key
   on any USB stick. Delete it after file transfer. This is a sensible part
   of data. Make sure that the files are only readable for you.**

```
$ cd ~/.ssh
$ chmod g-rwx id_rsa*
$ ssh-add  id_rsa
```

## File System mount via sshfs

```
$ sshfs -o follow_symlinks -l <USERNAME>@med-transfer<X>.bihealth.org:/ <MOUNTPOINT>
```

* `<X>` can be either `1` or `2`
* `med-transfer<X>:/` follows the structure `<host>:<directory>`; in our case it refers to the cluster root folder but can be any path available to you on the cluster and gives the folder that will be mounted.
* `<MOUNTPOINT>` must be an empty but existing and readable directory on your
local computer
* __Note:__ you need to have a tunnel open already. Refer to the [File Transfer to/from the Outside World](Manual-Useful-Tips-File-Transfer-With-Outside) page.

On MacOS, make sure you have both OSXFUSE and SSHFS installed. You can get both from here: https://osxfuse.github.io/ or the most recent version via Homebrew:
```
$ brew cask install osxfuse; brew install sshfs; brew link --overwrite sshfs
```
The last command is optional and unlinks any pre-existing links to older versions of sshfs.
Now you can run
```
$ sshfs -o follow_symlinks <USERNAME>@med-transfer<X>.bihealth.org:<directory_relative_to_Cluster_root> <MOUNTPOINT> -o volname=<BIH-FOLDER> -o allow_other,noapplexattr,noappledouble
```
 
## Going On

- :arrow_right: [Comfortable SSH Client Configuration](Manuel-Connecting/SSH-Client-Configuration)
- :arrow_left: [Connecting via SSH](Manuel-Connecting/Connecting-via-SSH)
- :arrow_up: [Table of Contents](home)
