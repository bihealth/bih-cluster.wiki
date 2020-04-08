**This wiki is deprecated. [Please head over to the new documentation site](https://bihealth.github.io/bih-cluster/)**


# BIH Cluster Wiki

This is the BIH Cluster Wiki documenting the usage of the BIH cluster.
This wiki is created and maintained by [**CUBI**, the Core Unit Bioinformatics of the BIH](https://cubi.bihealth.org), who also maintain the bioinformatics data collection `cubit` on the BIH cluster (contributions to both are very welcome).

> :bulb: You can directly go here through [cluster-wiki.bihealth.org](http://cluster-wiki.bihealth.org)

**Usage Acknowledgement**

- Acknowledge usage of the cluster in your manuscript as *"Computation has been performed on the HPC for Research cluster of the Berlin Institute of Health"*.
- Please add your publications using the cluster to [this list](Miscellaneous-Publication-List).

## :wrench: Maintenance

[See here](Maintenance-Windows) for status/progress and the next planned maintenance windows.
We will notify you one or two weeks in advance of any maintenance (except for emergencies).

## :athletic_shoe:  Getting started

You are a new cluster user and just want to get started?
Please read the following document for the bare essentials.

* [:exclamation: For the Impatient  :exclamation:](Getting-Started-For-the-Impatient)

## :hospital: Getting Help

- **If you have technical issues with the cluster:**
  Open a ticket in our helpdesk by sending a mail to [hpc-helpdesk@bihealth.de](mailto:hpc-helpdesk@bihealth.de).
  You can then follow your ticket on [https://helpdesk.bihealth.org/](https://helpdesk.bihealth.org/) (only accessible from Charite or MDC network).
  Requests coming from bihealth and Charite addresses will be connected with the corresponding AD account, i.e., you can log into the website with your AD credentials.
  Sending the request from other addresses will create an account in the ticket system for you.
    - **Please Read:** [How To: Write a good ticket](How-To-Write-a-Good-Ticket)
- **If you have questions regarding the usage:**
  Users help other users on the mailing list [bih-cluster@charite.de](mailto:bih-cluster@charite.de).
  You will get a reply quickly there, as all of IT and CUBI are subscribed together with all users.

## :mortar_board:  Cluster Tutorial

We then recommend you continue with these tutorials:

* [First Steps - Episode 0](Tutorial-First-Steps-Episode-0)
* [First Steps - Episode 1](Tutorial-First-Steps-Episode-1)
* [First Steps - Episode 2](Tutorial-First-Steps-Episode-2)
* [First Steps - Episode 3](Tutorial-First-Steps-Episode-3)
* [First Steps - Episode 4](Tutorial-First-Steps-Episode-4)

## :book: Cluster Manual

### Connecting

* [Cluster Nodes and Volumes](Manual-Connecting-Cluster-Nodes-and-Volumes)
* Generating an SSH Key
    * [... with Linux/Mac OS X](Manual-Connecting-Generating-an-SSH-Key-Linux)
    * [... with Windows](Manual-Connecting-Generating-an-SSH-Key-Windows)
    * [Converting an SSH key from Linux to Windows](Manual-Connecting-Converting-an-SSH-Key-Linux-to-Windows)
    * [Submitting an SSH Key to MDC](Manual-Connecting-Submitting-an-SSH-Key-to-MDC)
    * [Submitting an SSH Key to Charite](Manual-Connecting-Submitting-an-SSH-Key-to-Charite)
* [Connecting via SSH](Manual-Connecting-Connecting-via-SSH)
    * [... with Linux/Mac OS X](Manual-Connecting-Connecting-via-SSH-Unix)
    * [... with Windows](Manual-Connecting-Connecting-via-SSH-Windows)
    * [... mount with Windows](Manual-Connecting/Mount-Cluster-from-Windows)
* [SSH Client Configuration](Manual-Connecting-SSH-Client-Configuration)
* [From Login to Compute Node](Manual-Connecting-From-Login-to-Compute-Node)
* Running graphical applications:
    * [... with Linux/Mac OS X](Manual-Connecting-Connecting-X11-Linux)
    * [... with Windows](Manual-Connecting-Connecting-X11-Windows)
* [External Access for Charite Users](Manual-Connecting-External-Access-for-Charite-Users)
* [External Access for MDC Users](Manual-Connecting-External-Access-for-MDC-Users)
* [Debugging Connection Problems](Manual-Connecting/Debugging-Connection-Problems)

### Storage and Volumes

* [Storage Locations](Manual-Storage-Storage-Locations)
* [Accessing Snapshots](Manual-Storage-Accessing-Snapshots-Backups)
* [Querying Storage Usage and Quotas](Manual-Storage-Querying-Storage-Usage-and-Quotas)

### Job Management

* [General Job Management](Manual-Job-Management-General-Job-Management)
* [On Cluster Queues](Manual-Job-Management-On-Cluster-Queues)
* [Job Resource Management](Manual-Job-Management-Job-Resource-Management) (:arrow_left: make sure to read this, if you read anything here at all)
* [Writing and Submitting Job Scripts](Manual-Job-Management-Writing-and-Submitting-Job-Scripts)
* [Control Job Script Submitting](Manual-Job-Management-Control-Job-Script-Submission)
* [Working Interactively](Manual-Job-Management-Working-Interactively)

**Slurm will be the cluster scheduler of the future.**

⚠️ Slurm is currently in testing stage only. We are working on improving the documentation. You are very welcome to contribute! ⚠️ 

* Slurm
  * [Slurm Overview](Slurm-Overview)
  * [Slurm Quickstart](Slurm-Quickstart)
  * [Slurm Rosetta Stone (Slurm vs. SGE)](Slurm-Rosetta-Stone)
  * [Slurm Cheat Sheet](Slurm-Cheat-Sheet)
  * [Slurm and Job Scripts](Slurm-and-Job-Scripts)
  * [Slurm and Snakemake](Slurm-and-Snakemake)

### Software Management

* [Administration-Provided Software](Manual-Software-Management-Administration-Provided-Software)
* [Software-Installation with Conda](Manual-Software-Management-Software-Installation-with-Conda)

### Static Data

* [Static Data](Manual-Static-Data-home)
* [Reference Sequences](Manual-Static-Data-Reference-Sequences)
* [Precomputed Index Files](Manual-Static-Data-Precomputed-Index-Files)
* [Annotations](Manual-Static-Data-Annotations)
* [Databases](Manual-Static-Data-Databases)
* [Exon Lists](Manual-Static-Data-Exon-Lists)
* [Exome/Panels](Manual-Static-Data-Exomes-Panels)
* [Application Support](Manual-Static-Data-Application-Support)

### Useful Tips

* [File Transfer to/from the Outside World](Manual-Useful-Tips-File-Transfer-With-Outside)
* [Connecting to NATed Hosts Using Reverse SSH Tunnels](Manual-Useful-Tips-Reverse-SSH-Tunnels)
* [Working with Screen](Manual-Useful-Tips-Working-with-Screen)
* [Tricks for your `.bashrc`](Manual-Useful-Tips-Tricks-for-your-Bashrc)
* [Frequently Asked Questions](Manual-Useful-Tips-Frequently-Asked-Questions)
* [Temporary Files](Manual-Useful-Tips-Temporary-Files)
* [Misc Tips](Manual-Useful-Tips-Misc-Tips)

### How-Tos

* [How-To: Build and Run OpenMPI Programs](How-To-Build-Run-OpenMPI-Programs)
* [How-To: Configure Snakemake with DRMAA Correctly](How-To-Configure-Snakemake-With-DRMAA)
* [How-To: Connect to GPU Nodes](How-To-Connect-to-GPU-Nodes)
* [How-To: Connect to High-Memory Node](How-To-Connect-to-High-Memory-Nodes)
* [How-To: Perform Complex/Custom Scientific Software Installations (Gromacs)](How-To-Perform-Complex-Custom-Scientific-Software-Installations-Gromacs)
* [How-To: Running Jupyter](How-To-Run-Jupyter)
* [How-To: Run Illumina Demultiplexing](How-To-Run-Illumina-Demultiplexing)
* [How-To: Run Keras models Multi-GPU threaded](How-To/Run-Keras-models-Multi-GPU-threaded)
* [How-To: Setup TensorFlow](How-To-Setup-TensorFlow)
* [How-To: Use BIH HPC IT File Exchange](How-To-Use-BIH-HPC-IT-File-Exchange)
* [How-To: Use Matlab](How-To-Use-Matlab)
* [How-To: Run Cell Ranger](How-To-Run-CellRanger)

### External Resources

* [Resources Elsewhere on the Internet](External-Resources-Internet-Manuals)

## Best Practices

* [General Software Craftmanship Best Practices](Best-Practices-General-Software-Craftmanship )
* [Project Structure Best Practices](Best-Practices-Project-Structure)

## :mega: Meetings and Mailing Lists

There are the following technical/methodological meetings and mailing lists in Berlin:

- *Bioinformatics Social Meeting and Mailing List*
  A bimonthly meeting of PhDs and Post-Docs in Bioinformatics/Computational Biology/Biostatistics/... of Berlin.
  Location is HU Campus Nord, Berlin-Mitte.
  - [Mailing list](https://lists.fu-berlin.de/listinfo/compbio-social) for announcements, technical, methods discussion, ...
  - [Website](https://berlinbioinf.wordpress.com/)
- *Methods in Bioinformatics and Statistics*
  A monthly meeting on the last tuesday of each month organized by Max Planck Institute for Infection Biology.
  Location is Charite Campus Mitte, Berlin-Mitte.
  Organizer Contact: [Joanna Zyla](mailto:zyla@mpiib-berlin.mpg.de)

### :beers: Cluster User Meetings

* [September 2018](User-Meetings-Meeting-2018)
* [September 2017](User-Meetings-Meeting-2017)
* [October 2016](User-Meetings-Meeting-2016)

## :busts_in_silhouette: User Self-Organisation

- [User Self-Organisation for GPU Nodes](User-Self-Organisation-GPU-Nodes)
- [User Self-Organisation for High-Memory Nodes](User-Self-Organisation-High-Memory-Nodes)
- [User Self-Organisation for MATLAB](User-Self-Organisation-MATLAB)
- [User Self-Organisation for MPI Queues](User-Self-Organisation-MPI-Queues)

## :star2: Miscellaneous

- [Publication List](Miscellaneous-Publication-List)

## :envelope: Contacts

- Users help users on the mailing list [bih-cluster@charite.de](mailto:bih-cluster@charite.de).
  You will get a reply quickly here as all of IT and CUBI are subscribed together with all users.
- To contact the administrator of the cluster directly:
  -  [:email: HPC helpdesk](mailto:hpc-helpdesk@bihealth.de)

## :construction_worker:  Administrativa

* [Template First Email to New Cluster User](Templates-New-Cluster-User)
