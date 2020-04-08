**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Connecting via SSH on Windows

## Pre-Requisites

This tutorial assumes that you have
- [generated, submitted and loaded the SSH key](Manual-Connecting-Generating-an-SSH-Key-Windows) OR
- [converted and loaded the SSH key from Linux to Windows](Manual-Connecting-Converting-an-SSH-Key-Linux-to-Windows)

:warning: Note that having the key loaded into pageant is essential from this point on.

## Connecting from within MDC/Charite Network

Find and launch PuTTY:

![](figures/putty_launch.png)

Enter a hostname (`med-loginX.bihealth.org`, where `X` is 1 or 2)
and a nice name for your session to store:

![](figures/putty_config1.png)

Find **Connection/Data** in the left-hand menu and enter your username:

![](figures/putty_config2.png)

Go back to **Session**, click **Save** and then **Open**.
You can recall a saved session later on with **Load**.

![](figures/putty_config3.png)

If a security alert pops up, accept it with **Yes**:

![](figures/putty_connect.png)

On success you should be able to see the command line:

![](figures/putty_console.png)

## Connecting via MDC Jail Node

* This requires an active MDC account!

Find and launch PuTTY:

![](figures/putty_launch.png)

Enter as host name the MDC jail node `ssh1.mdc-berlin.de`:

![](figures/putty_jail_1.png)

Find **Connection/Data** in the left-hand menu and enter your MDC username:

![](figures/putty_jail_2.png)

Find **Connection/SSH** in the left-hand menu and enter the command to be
executed once you log in to the jail node: `ssh -A -t cluster_user@med-loginX.bihealth.org`,
where `X` can be `1` or `2`:

![](figures/putty_jail_3.png)

Open **Connection/SSH** in the left-hand menu and find **Auth**. Check **Allow agent forwarding**:

![](figures/putty_jail_4.png)

Find **Session** again, save the session under a fancy name and click **Open**:

![](figures/putty_jail_5.png)

## Going On

- :arrow_right: [Comfortable SSH Client Configuration](Manual-Connecting-SSH-Client-Configuration)
- :arrow_left: [Connecting via SSH](Manual-Connecting-Connecting-via-SSH)
- :arrow_up: [Table of Contents](home)
