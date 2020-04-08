**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


## High Memory Node Rules

There is no technical restriction for using the high memory nodes.
However, you have to register informally with hpc-gatekeeper before using the node and you have to refresh that registration every 6 months.
We trust that our users are grown-ups and are able to arrange for fair usage without administration intervention.

Note that the purpose of the high memory nodes is to run jobs that don't run on the remainder of the cluster.
As the normal cluster nodes have 126-189GB of RAM each, we expect many jobs to fit on the (plenty) cluster nodes and these don't have to run on the (few and sparse) high memory nodes.

> :warning: **Using the high memory nodes without prior arrangement with hpc-gatekeeper, not being reachable via email or phone within one working day while blocking the node, or other uncooperative behaviour can lead to HPC administration killing your jobs.**

1. If you want to use the high memory nodes, please send an email to hpc-gatekeeper@bihealth.de with the following information:
    - For how long do you want to have access?
      Please limit yourself to up to 6 months per request, you can extend the request afterwards with the same process.
    - How frequently do you need the nodes, for how long at a time?
    - Do you plan to do more interactive work (e.g., using `ipython`) or using batch jobs?
    - What kind of work do you plan to do (e.g., assembly, running R scripts that don't run on the usual nodes)
2. At the moment, all requests will be granted by hpc-gatekeeper.
3. Use the high-memory node by following the instructions [How-To: Connect to High-Memory Node](How-To-Connect-to-High-Memory-Nodes)
4. **Be nice and cooperative with other users, e.g., ask arrange sharing of the node via email and phone.**
   Type `getent passwd USER_NAME` on the cluster to see user's contact details.

## Going On

- :arrow_up: [Table of Contents](home)
