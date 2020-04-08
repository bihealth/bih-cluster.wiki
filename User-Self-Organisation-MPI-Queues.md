**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


## MPI (Message Passing Interface) Queues

There is no technical restriction for using the [MPI queues](How-To-Build-Run-OpenMPI-Programs).
However, you have to register informally with hpc-gatekeeper before using the queus and you have to refresh that registration every 6 months.
We trust that our users are grown-ups and are able to arrange for fair usage without administration intervention.

The purpose of the MPI queues is to run software that does not scale well enough on multi-core/multi-threading.
While the cluster exists for computing (and not sitting idly ;), please ensure that you are employing "fair use", behave comparatively, and don't prevent anyone else from doing their work.

> :warning: **Using the MPI queus without prior arrangement with hpc-gatekeeper, not being reachable via email or phone within one working day while blocking the node, or other uncooperative behaviour can lead to HPC administration killing your jobs.**

If you want to use the high `mpi` project and queues, please send an email to hpc-gatekeeper@bihealth.de with the following information:

- For how long do you want to have access?
  Please limit yourself to up to 6 months per request, you can extend the request afterwards with the same process.
- How frequently do you need the nodes, for how long at a time?
- Do you plan to do more interactive work (e.g., using `ipython`) or using batch jobs?
- What kind of work do you plan to do (e.g., numerical computations, simulations, ...)

At the moment, all requests will be granted by hpc-gatekeeper.

## Going On

- :arrow_up: [Table of Contents](home)
