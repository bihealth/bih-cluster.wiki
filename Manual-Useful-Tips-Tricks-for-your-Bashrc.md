**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# Tricks for your `.bashrc`

## A more verbose `qstat`

You can append the following to your `~/.bashrc`for a version of `qstat` that does not truncate the job identifier line any more.

```bash
# Function qstat2() -----------------------------------------------------------
#
# Print output similar to qstat but do not truncate the "name" column.

qstat2()
{
    {
        echo -e "job-ID\tprior\tname\tuser\tstate\tsubmit/start at\tqueue\tslots\tja-task-ID"
        qstat -xml "$@" \
        | tr '\n' ' ' \
        | sed 's#<job_list[^>]*>#\n#g' \
        | sed 's#<[^>]*>##g' \
        | grep " "  \
        | sed 's/^ \+//g' \
        | sed -e 's/ \+/\t/g'
    } \
    | column -t -s $'\t'
}

export -f qstat2
```

## Auto-Execute Code only on Compute Nodes

- You should define a `TMPDIR` on `/fast` instead of using `/tmp` on the compute nodes (that is quite small).
- Make your software installation available by default. This is optional but convenient.

```bash
# Compute Node Only Initialization -----------------------------------------------------------

case "${HOSTNAME}" in
    med-login*)
        ;;
    *)
        # Define path for temporary directories, don't forget to cleanup!
        # Also, this will only work after /fast is available.
        export TMPDIR=/fast/users/$USER/scratch/tmp

        # Make your installed software available with every qrsh login.
        # This assumes that you have a conda installation set up as described
        # in the wiki. Adjust the path accordingly.
        export PATH=$HOME/scratch/miniconda/bin:$PATH

        # Your code goes here
        ;;
esac
```

## Going On

- :arrow_up: [Table of Contents](home)
