**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Converting an SSH Key from Linux to Windows

## Pre-Requisites

For generating and maintaining an SSH key in Windows, please install putty,
puttygen and pageant. We recommend to install the whole putty package that
comprises all of those tools (and some more):

* Navigate to https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* In box with the title **Package files**, find the **MSI ('Windows Installer')** header.
* Download the installer file (`.msi`) that matches your system (probably 64 bit).
* When downloaded, double-click the installer file and follow the installation routine.

### Alternative for BIH Account Owners

If you have access to the [BIH VDI](https://view.bihealth.org) (requires BIH account),
and you want to work from there, you have Putty, pageant and puttygen preinstalled.

## Convert an SSH Key to Putty format

Search for puttygen and launch it:

![](figures/puttygen.png)

Click `Load` and select your `id_rsa` key:

![](figures/puttygen_load.png)

Enter the password you used during key generation to unlock it:

![](figures/puttygen_pass.png)

Upon success you should get a result like this:

![](figures/puttygen_success.png)

Click `Save private key` and save the key in putty format:

![](figures/puttygen_save.png)

Afterwards, you can close the program now.

### Load Key to SSH Agent :warning: Do this on every Login!

Find and launch `pageant`:

![](figures/pageant.png)

In your taskbar a new icon will appear:

![](figures/pageant_task.png)

Right click the item and click `View keys`:

![](figures/pageant_task2.png)

Click `Add Key` and select your previously generated key:

![](figures/pageant_addkey.png)

Your key should be listed now:

![](figures/pageant_added.png)

You can close the window now, the agent will keep running in background.
:warning: You need to make this step for every new login to your windows
session.

## Submitting an SSH Key as Charite User

* [Submitting an SSH Key to Charite](Manual-Connecting-Submitting-an-SSH-Key-to-Charite)

## Submitting an SSH Key as MDC User

* [Submitting an SSH Key to MDC](Manual-Connecting-Submitting-an-SSH-Key-to-MDC)

## Going On

- :arrow_right: [Connecting via SSH](Manual-Connecting-Connecting-via-SSH)
- :arrow_left: [Cluster Nodes and Volumes](Manual-Connecting-Cluster-Nodes-and-Volumes)
- :arrow_up: [Table of Contents](home)
