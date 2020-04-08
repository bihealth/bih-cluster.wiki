**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


The following table shows SGE commands and their corresponding Slurm equivalents.

| User Command | SGE | Slurm |
|:------------:|-----|-------|
| remote login | `qrsh/qlogin` | `srun --pty bash` |
| run interactively | N/A | `srun --tpy program` |
| submit job | `qsub script.sh` | `sbatch script.sh` |
| delete job | `qdel job-id` | `scancel job-id` |
| job status by job id | `qstat -u '*' [-j job-id]` | `squeue job-id` |
| job status by user | `qstat -u user` | `squeue -u user` |
| hold job | `qhold job-id` | `scontrol hold job-id` |
| release job | `qrls job-id` | `scontrol release job-id` |
| queue list | `qconf -sql` | `sqeueue` |
| node list | `qhost` | `sinfo -N` OR `scontrol show nodes` |
| cluster status | `qhost -q` | `sinfo` |
| show node resources | N/A | `sinfo "%n %G"` |
| **job specification** | **SGE** | **SLURM** |
| script directive marker | `#$` | `#SBATCH` |
| (run in queue) | `-q queue` | `-p queue` |
| allocated nodes | N/A | `-N min[-max]` |
| allocate cores | `-pe smp count` | `-n count` |
| limit running time | `-l h_rt=time` | `-t days-hh:mm:s` |
| redirectd stdout | `-o file` | `-o file` |
| redirect stderr | `-e file` | `-e file` |
| combine stdout/stderr | `-j yes` | `-o without -e` |
| copy environment | `-V` | `--export=ALL\|NONE\|variables` |
| email notification | `-m abe` | `--mail-type=events` |
| send email to | `-M email` | `--mail-user=email` |
| job name | `-N name` | `--job-name=name` |
| restart job | `-r yes|no` | `--requeue|--no-requeue` |
| working directory | `-wd path` | `--workdir` |
| run exclusively | `-l exclusive` | `--exclusive` OR `--shared` |
| allocate memory | `-l h_vmem=size` | `--mem=mem` OR `--mem-per-cpu=mem` |
| wait for job | `-hold_jid jid` | `--depend state:job` |
| run in queues | `-P project` | `--wckey=project` |
| select target host | `-l hostname=host1\|host1` | `--nodelist=nodes` AND/OR `--exclude` |
| allocate GPU | `-l gpu=1` | `--gres=gpu:tesla:count` |
