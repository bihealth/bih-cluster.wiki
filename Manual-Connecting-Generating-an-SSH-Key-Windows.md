**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Generating an SSH Key in Windows

## Pre-Requisites

For generating and maintaining an SSH key in Windows, please install putty, puttygen and pageant.
We recommend to install the whole putty package that comprises all of those tools (and some more):

* Navigate to https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* In box with the title **Package files**, find the **MSI ('Windows Installer')** header.
* Download the installer file (`.msi`) that matches your system (probably 64 bit).
* When downloaded, double-click the installer file and follow the installation routine.

### Alternative for BIH Account Owners

If you have access to the [BIH VDI](https://view.bihealth.org) (requires BIH account), and you want to work from there, you have Putty, pageant and puttygen preinstalled.

## Generate the Key

Find and launch puttygen:

![](figures/puttygen.png)

In the section **Parameters** make sure to set the following properties:

* **Type of key to generate:** `RSA` (this is the `SSH-2` protocol)
* **Number of bits in a generated key:** `4096`

If all is set, hit the **Generate** button.

![](figures/puttygen_gen_start.png)

During generation, move the mouse cursor around in the blank area.

![](figures/puttygen_gen_gen.png)

When finished, make sure to protect your generated key with a passphrase.
Save the private and public key. The private key will be stored in putty
format (`.ppk`).

![](figures/puttygen_gen_save.png)

## Make Key available to the System :warning: Do this on every login!

Find and launch pageant:

![](figures/pageant.png)

In your taskbar a new icon will appear:

![](figures/pageant_task.png)

Right click the item and click **View keys**:

![](figures/pageant_task2.png)

Click **Add Key** and select your previously generated key:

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
