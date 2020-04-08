**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Connecting via SSH

This document describes how to connect to the cluster via SSH.

## Notes before you start

* There are two login nodes, `med-login1` and `med-login2`. There are two for
redundancy reasons. Please do not perform big file transfers or an `sshfs`
mount via the login nodes. For this purpose, we have `med-transfer1` and
`med-transfer2`.

## Prerequisites

* You have filled out the forms you received from hpc-gatekeeper@bihealth.de
* Based on the forms, hpc-gatekeeper has granted you access to the cluster.
* You must have a valid Charite or MDC username. The username for accessing the cluster is composed of your username at your primary organization (Charite/MDC) and a suffix:
  - Charite user: `<Charite username>_c`, e.g. `doej_c`
  - MDC user: `<MDC username>_m`, e.g. `jdoe_m`
* Have a SSH key [generated and submitted](Manual-Connecting-Generating-an-SSH-Key)


> - **Please Note that the cluster login is independent of access to the MDC jail node ssh1.mdc-berlin.de.**
>     - **Access to the cluster is granted by BIH HPC IT through hpc-gatekeeper@bihealth.de**
>     - **Access to the MDC jail node is managed by MDC IT**

Depending on your operating system, use the following guides:

- :arrow_right: Connecting via SSH on
  - [Linux/Mac Os X](Manual-Connecting-Connecting-via-SSH-Unix)
  - [Windows](Manual-Connecting-Connecting-via-SSH-Windows)

## Going On

- :arrow_left:
  - [Generating an SSH Key (Linux)](Manual-Connecting-Generating-an-SSH-Key-Linux)
  - [Generating an SSH Key (Windows)](Manual-Connecting-Generating-an-SSH-Key-Windows)
- :arrow_up: [Table of Contents](home)
