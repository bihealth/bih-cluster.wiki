**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Running graphical(X11) applications on Windows

Please note that running more complex Java applications, such as IGV may be not very effective, because of the connection speed. In most cases you can run them on your local workstation, by mounting them via SSHFS. Mounting  SSHFS on Windows is described here:
- [Mount Cluster from Windows](Manual-Connecting-Mount-cluster-from-windows)

**In case you need to run GUI application inside cluster, you can follow these steps:**


Download, and install free version of MobaXterm:
- https://mobaxterm.mobatek.net/download.html

Start MobaXterm, it should automatically fetch your saved Putty sessions as you can see on screen below:

![](figures/mobaxterm_main.png)

Connect to one of the login nodes, by double-click on saved profile, and then use `qlogin` command to start X11 session to one of the nodes:

![](figures/mobaxterm_login.png)

Finally, start X11 aplication(below example of starting Visual Terminal):

![](figures/mobaxterm_xterm.png)
