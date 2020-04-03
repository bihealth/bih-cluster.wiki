# Mount cluster in Windows

## Pre-Requisites

This tutorial assumes that you have
- [generated and submitted the SSH key](Manual-Connecting-Generating-an-SSH-Key-Windows)
- installed [win-sshfs](https://github.com/Foreveryone-cz/win-sshfs/releases) (select the `.msi` file) (already available in the [BIH VDI](https://view.bihealth.org))

## Mount the Cluster

Start the WinSSHFS software. The logo of the software is a yellow puff fish and should look like this:

![](figures/winsshfs_1.png)

Once started, there is no notification, but an icon will appear in your taskbar.
Right-click on that taskbar icon and select `ShowManager`.

![](figures/winsshfs_2.png)

The main WinSSHFS window will appear.
Click `Add` to start the configuration of a new connection.

![](figures/winsshfs_3.png)

Fill out the marked fields (more information below) and then click first `Save` and then `Mount`.

![](figures/winsshfs_4.png)

- **Drive Name:**
Name that will show up in the windows explorer
- **Host:**
choose `med-transfer1.bihealth.org` or `med-transfer2.bihealth.org`
- **Username:**
Your cluster username
- **Authentication method:**
`PrivateKey`
- **PrivateKey:**
Select your `id_rsa` file (not a `id_rsa.ppk` file!)
- **Directory:**
Cluster directory that will be mounted

After a few seconds, the icons should change as follows (don't click unmount unless you want to close this session!):

![](figures/winsshfs_5.png)

Open the Windows Explorer. A new drive with the name you gave should show up:

![](figures/winsshfs_6.png)

To unmount this session, right-click the taskbar icon and select `Unmount` and your session name:

![](figures/winsshfs_7.png)

Finished!
