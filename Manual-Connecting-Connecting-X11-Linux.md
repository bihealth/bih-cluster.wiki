**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Running graphical(X11) application with Linux/MacOS

Please note that running more complex Java applications, such as IGV may be not very effective, because of the connection speed. In most cases you can run them on your local workstation, by mounting them via SSHFS. Mounting  SSHFS on Linux/MacOS is described here:

- [Connecting via SSH with Unix](Manual-Connecting-Connecting-via-SSH-Unix)

**In case you need to run GUI application inside cluster, you can follow these steps:**

Connect to one of the login nodes using X11 forwarding:

```
# ssh -XC jcichy_m@med-login2
```

Once you get a login prompt, you can use `qlogin` command to open X11 session to cluster node:

```
# qlogin
```

And finally you can start your X11 application(this is just an example of running Visual Terminal):
```
# xterm
```

After a while Visual Terminal should start:

![](figures/xterm_linux.png)
