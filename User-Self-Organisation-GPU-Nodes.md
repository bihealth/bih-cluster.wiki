**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


## GPU Node Rules

There is no technical restriction for using the GPU nodes.
However, you have to register informally with hpc-gatekeeper before using the node and you have to refresh that registration every 6 months.
We trust that our users are grown-ups and are able to arrange for fair usage without administration intervention.

> :warning: **Using the GPU node without prior arrangement with hpc-gatekeeper, not being reachable via email or phone within one working day while blocking the node, or other uncooperative behaviour can lead to HPC administration killing your jobs.**

> **Make sure to read the FAQ entry "[I have problems connecting to the GPU node! What's wrong?](Manual-Useful-Tips-Frequently-Asked-Questions#i-have-problems-connecting-to-the-gpu-node-whats-wrong)".**

1. If you want to use the GPU node, please send an email to hpc-gatekeeper@bihealth.de with the following information:
    - For how long do you want to have access?
      Please limit yourself to up to 6 months per request, you can extend the request afterwards with the same process.
    - How frequently do you need the GPU node, for how long at a time?
    - Do you plan to do more interactive work (e.g., using `ipython`) or using batch jobs?
2. At the moment, all requests will be granted by hpc-gatekeeper.
3. Use the GPU node by following the instructions [How To: Connect to GPU Nodes](How-To-Connect-to-GPU-Nodes)
4. **Be nice and cooperative with other users, e.g., ask arrange sharing of the node via email and phone.**
   Type `getent passwd USER_NAME` on the cluster to see user's contact details.

## Going On

- :arrow_up: [Table of Contents](home)