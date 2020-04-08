**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


## External Access for MDC Users

If you are MDC user (and you don't have a Charite  account) and if you want to access the cluster from outside the MDC network, this guide will help you set up everything.

There are two ways to gain access.

### Scope of Responsibility

:warning: Providing access from outside MDC network is not the responsibility of BIH HPC IT.
If you run into problems or if you have further questions, the MDC IT is responsible for this.
Please send an email to [helpdesk@mdc-berlin.de](mailto:helpdesk@mdc-berlin.de).

## Option 1: VPN

1. First, ensure that you have VPN access.
   The VPN documentation can be found [here in the MDC intranet](https://www.mdc-berlin.info/anleitungen) below the "VPN" heading.
   Contact [helpdesk@mdc-berlin.de](mailto:helpdesk@mdc-berlin.de) for any help with this.
2. Enable the VPN connection.
3. From here, you are able to use `ssh med-login1.bihealth.org` (and of course `med-login2` etc.) as you are from within the MDC network.

## Option 2: SSH Gateway Node

MDC also provides a "SSH" hop node.
Here, you first connect to the node via SSH and then go further from there.
Please note that any question regarding this node should be addressed to [helpdesk@mdc-berlin.de](mailto:helpdesk@mdc-berlin.de).

The most important part is in properly using SSH key forwarding.
**While you can connect to the hop node with a password, you must have your SSH key registered for BIH HPC access!**

1. Ensure that your SSH key agent is running (e.g., pageant when using PuTTY on Windows).
2. Connect to the SSH hop node with `ssh -A -l jdoe ssh1.mdc-berlin.de`.
    - The important part here is to use the `-A` parameter to enable agent forwarding.
    - Here, you need to use your MDC user name, e.g. `jdoe`.
3. From there, connect to the BIH HPC with `ssh -l jdoe_m med-login1.bihealth.org`.
    - Here, you need to use your BIH HPC user name which has the suffix `_m`!

If you have any problem in steps 1 and 2 then please contact [helpdesk@mdc-berlin.de](mailto:helpdesk@mdc-berlin.de).
Only contact [hpc-helpdesk@bihealth.de](hpc-helpdesk@bihealth.de) if there is a question with step 3.