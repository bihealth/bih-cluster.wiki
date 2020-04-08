**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


## External Access for Charite Users

If you are Charite user (and you don't have an MDC account) and if you want to access the cluster from outside the Charite network, this guide will help you set up everything.

There are two ways to gain access.

### Scope of Responsibility

:warning: Providing access from outside Charite network is not the responsibility of BIH HPC IT.
If you run into problems or if you have further questions, the Charite IT is responsible for this.
The person in charge in the BIH IT is Mirko Thiesen. Any problems should be addressed by writing to [mirko.thiesen@bihealth.de](mirko.thiesen@bihealth.de) or [helpdesk@charite.de](helpdesk@charite.de).

### Apply for VPN (required for both alternatives)

1. First of all, you need to apply for Charite VPN access, if you haven't done so already. The form can be found in the [Charite Intranet](https://intranet.charite.de/fileadmin/user_upload/portal/service/service_06_geschaeftsbereiche/service_06_14_it/VPN-Antrag_Mitarb_Stud.pdf).

### Way 1

2. Apply also for an [extended VPN access](https://intranet.charite.de/fileadmin/user_upload/portal/service/service_06_geschaeftsbereiche/service_06_14_it/VPN-Zusatzantrag_B.pdf).
3. You can access the cluster from your computer as you would from within the Charite network.

### Way 2

2. You need to apply for extended VPN access to be able to access the BIH VDI.
   The form, partly pre-filled, can be found [here](https://intranet.charite.de/fileadmin/user_upload/portal/service/service_06_geschaeftsbereiche/service_06_14_it/VPN-Zusatzantrag_O.pdf). It is important to tick **Dienst(e)**, enter **HTTPS** and as target **view.bihealth.org**.
3. Please write to [mirko.thiesen@bihealth.de](mirko.thiesen@bihealth.de) with the request to access the [BIH VDI](https://view.bihealth.org).
4. When the access is set up, follow the instructions on [how to connect to the cluster from Windows](Manual-Connecting-Connecting-via-SSH-Windows), after logging in to the [BIH VDI](https://view.bihealth.org). Please remember to [convert your Linux SSH key](Manual-Connecting-Converting-an-SSH-Key-Linux-to-Windows) or [generate a new one in Windows](Manual-Connecting-Generating-an-SSH-Key-Windows).
