**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Reverse SSH Tunnels

Generally, outgoing SSH connections are allowed from the cluster.
However, if you want to connect back to your client and your client does not have a public IP (i.e., is behind NAT), then you can use SSH reverse tunnels.

You can read up [more about SSH reverse tunnels here](https://www.howtoforge.com/reverse-ssh-tunneling).

Here's the gist of it, opening a tunnel on port `19999` on `med-login3.bihealth.org` to your client on port `22` and then connecting back to it.

```terminal
# from your workstation
$ ssh -R 19999:localhost:22 med-login3.bihealth.org
# on med-login3
$ ssh -p 19999 localhost
```


## Going On

- :arrow_up: [Table of Contents](home)
