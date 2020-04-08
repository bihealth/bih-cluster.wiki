**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# User Self-Organisation for MATLAB

>>>
:bulb:
Note that [GNU Octave](https://www.gnu.org/software/octave/) is an Open Source alternative to Matlab.
While both packages are not 100% compatible, Octave is an alternative that does not require any license management.
Further, you can [easily install it yourself using Conda](Manual-Software-Management-Software-Installation-with-Conda).
:bulb:
>>>

>>>
**Want to use the Matlab GUI?**
Make sure you understand X forwarding as outline [in this FAQ entry](Manual-Useful-Tips-Frequently-Asked-Questions#how-can-i-access-graphical-user-interfaces-such-as-for-matlab-on-the-cluster).
:bulb: In particular, you will need extra software on Windows! :bulb:
>>>

## MATLAB

There is no technical restriction for using MATLAB nodes.
However, you have to register informally with hpc-gatekeeper before using the node and you have to refresh that registration every 6 months.
We trust that our users are grown-ups and are able to arrange for fair usage without administration intervention.

>>>
:warning:
**Before using matlab, you have to request a license by passing `-l license_matlab_r2016b=1` to your `qrsh`, `qlogin` or `qsub` job.**
**Failure to do so can lead to other user's jobs crashing because license are not available.**
**Violations of this rule can lead to HPC administration killing your jobs.**
>>>

>>>
:warning:
**Using the MATLAB license without prior arrangement with hpc-gatekeeper, not being reachable via email or phone within one working day while blocking the liencense or other uncooperative behaviour can lead to HPC administration killing your jobs.**
>>>

1. If you want to use the MATLAB license, please send an email to hpc-gatekeeper@bihealth.de with the following information:
    - For how long do you want to have access?
      Please limit yourself to up to 6 months per request, you can extend the request afterwards with the same process.
    - How frequently do you need the license, for how long at a time?
    - Do you plan to do more interactive work or using batch jobs?
2. At the moment, all requests will be granted by hpc-gatekeeper.
3. Use the MATLAB license by following the instructions [How To: Use MATLAB](How-To-Use-Matlab)
4. **Be nice and cooperative with other users, e.g., ask arrange sharing of the node via email and phone.**

## Going On

- :arrow_up: [Table of Contents](home)
