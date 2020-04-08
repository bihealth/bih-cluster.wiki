**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Mount cluster in Windows

## Pre-Requisites

This tutorial assumes that you have
- [generated, submitted and loaded the SSH key](Manual-Connecting-Generating-an-SSH-Key-Windows) OR
- [converted and loaded the SSH key from Linux to Windows](Manual-Connecting-Converting-an-SSH-Key-Linux-to-Windows)
- installed [win-sshfs](https://github.com/Foreveryone-cz/win-sshfs/releases) (select the `.msi` file)

### Alternative for BIH Account Owners

If you have access to the [BIH VDI](https://view.bihealth.org) (requires BIH account),
and you want to work from there, you have win-sshfs preinstalled.

## Mount the Cluster

Find the icon:

![](figures/winsshfs_icon.png)

An icon will be added to your taskbar:

![](figures/winsshfs_task.png)

A window should open. If not, right click the taskbar icon and select `Show
Manager`.  Click `Add` in the window.

![](figures/winsshfs_1.png)

Fill out the marked fields:

- **Drive Name:**
Name that will show up in the windows explorer
- **Host:**
choose `med-transfer1.bihealth.org` or `med-transfer2.bihealth.org`
- **Username:**
Your cluster username
- **Authentication method:**
`Pageant`
- **Directory:**
Cluster directory that will be mounted

Then click `Save` and then `Mount`:

![](figures/winsshfs_2.png)

Open the explorer. A new drive with the name you gave should show up:

![](figures/winsshfs_3.png)

Finished!
