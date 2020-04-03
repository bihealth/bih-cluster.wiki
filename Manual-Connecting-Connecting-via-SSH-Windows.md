# Connecting via SSH on Windows

## Pre-Requisites

This tutorial assumes that you have [generated and submitted the SSH key](Manual-Connecting-Generating-an-SSH-Key-Windows).
Alternatively, use your `id_rsa` file generated in Linux and install MobaXterm.
This is a software that allows you to connect to an SSH server, much like putty, but also mainains your SSH key.

* Navigate to https://mobaxterm.mobatek.net/download-home-edition.html
* Download either the Portable edition (blue button lefthand-side, if you have no admin rights, e.g. as Charite user) or the Installer edition (green button righthand-side).
* Install or unpack MobaXterm and start the software. As a Charite user, please cancel any firewall warnings that pop up.

## Connecting from within MDC/Charite Network

Click on `Session`.

![](figures/mobaxterm_connect1.png)

Click on `SSH`.

![](figures/mobaxterm_connect2.png)

In **Basic SSH settings**, enter a hostname (`med-loginX.bihealth.org`, where `X` is 1 or 2), check **Specify username** and enter your username in the textfield.
Select the tab **Advanced SSH settings**, check **Use private key** and select your private SSH key file (possible choices described with the next to figures).

![](figures/mobaxterm_connect3.png)

Select the `id_rsa` file generated in Linux OR

![](figures/mobaxterm_connect3a.png)

select the `id_rsa.ppk` file generated in Windows with MobaXterm.

![](figures/mobaxterm_connect3b.png)

Afterwards hit the **OK** button and MobaXterm will connect.

![](figures/mobaxterm_connect4.png)

The session will be stored automatically and you can establish new connections later on, or also multiple ones at the same time, if you like.

## Connecting via MDC Jail Node

* This requires an active MDC account!

1. Additional to the steps above, click on the tab `Network settings`.
2. Check **Connect through SSH gateway (jump host)** and in the text field **Gateway SSH server** enter `ssh1.mdc-berlin.de` and in the field **User** your MDC username.
3. Check **Use private key** and select the SSH key that you uploaded to the MDC persdb (this might differ from your cluster key!).
4. Click **OK**

![](figures/mobaxterm_connect5.png)

## Going On

- :arrow_right: [Comfortable SSH Client Configuration](Manual-Connecting-SSH-Client-Configuration)
- :arrow_left: [Connecting via SSH](Manual-Connecting-Connecting-via-SSH)
- :arrow_up: [Table of Contents](home)
