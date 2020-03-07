```bash
med-login1:~$ srun -pty bash
med0740:~$ echo "Hello World"
med0740:~$ exit
med-login1:~$
```

The BIH hpc4research cluster is currently moving to use [https://slurm.schedmd.com/](Slurm) instead of SGE for scheduling over the next three months.
The main reason is the much better resource management support in Slurm (in particular for GPUs).

The migration plan is as follows:

- **March 7, 2020 (test stage)**:
  Slurm will provide 16 CPU and 3 GPU nodes (with 4 Tesla V100 each), and two high memory nodes, the remaining nodes are available in SGE.
  We ask users to look into scheduling with Slurm.
- **March 31, 2020 (intermediate stage)**:
  Half of the nodes will be migrated to the Slurm cluster (~100), all high memory and GPU nodes will be moved to Slurm.
  New users are advised to use not learn SGE any more but directly use Slurm.
  Support for SGE is limited to bug fixing only (documentation and tips are phased out).
- **May 31, 2020 (sunsetting SGE)**:
  All but 16 nodes will remain in the SGE cluster.
- **June 31, 2020 (the end)**:
  SGE has reached its end of life on hpc4research.

### Slurm-Related Pages

- [Quickstart](Slurm-Quickstart)
- [Rosetta Stone (SGE vs. Slurm)](Slurm-Rosetta-Stone)
- [Cheat Sheet](Slurm-Cheat-Sheet)

More documentation is available on the Slurm website:

- Official documentation
   - [sbatch](https://slurm.schedmd.com/sbatch.html)
   - [srun](https://slurm.schedmd.com/srun.html)
   - [squeue](https://slurm.schedmd.com/squeue.html)
   - [job status codes](https://slurm.schedmd.com/squeue.html#lbAG)
   - [job reason codes](https://slurm.schedmd.com/squeue.html#lbAF)
- Helpful pages for clusters elsewhere
   - [University of Southern California](https://hpcc.usc.edu/support/documentation/slurm/)
