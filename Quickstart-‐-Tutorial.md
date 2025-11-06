# Getting Started

## Logging into S3DF

### `ssh` Interface

First, use `ssh` to connect your local machine to an `S3DF` login node

For a user named `gampixer`, open a terminal (or your favorite `ssh` client a la `PuTTY`) and connect to a login node:

> `ssh gampixer@s3df.slac.stanford.edu`

This places you on a login node.  These nodes can be used for some light computing tasks, file management, or text editing, but you should not launch demanding computing tasks on these nodes.  Instead, use [SLURM](https://slurm.schedmd.com/overview.html) to request a compute node for some period of time.  First, we need to connect to a dispatch node.  These are named by group, so you may start by trying to use the `neutrino` group's nodes:

> `ssh neutrino`

This will place you into a new terminal environment.  This may not seem obvious at first, but you may now notice that the hostname of the machine has changed from something like `sdflogin001` to something like `sdfiana005`.  Now that we're on a dispatch node, we can request some time on a compute node.  An example that one might use for running gampix software on S3DF is:

> `/opt/slurm/slurm-curr/bin/srun -p turing --account mli:gampix --gpus 1 --mem-per-cpu=10G --ntasks-1 --cpus-per-task=8 --pty /bin/bash`

These first steps are needed for a few reasons, including

* bigger and pre-defined resources (to ensure that we don't step on each other's toes)
* specialized hardware (large memory, GPUs, etc.)
* accounting (each request assigns a partition [mli] and an account [gampix])

Now, you should be in a terminal environment with access to the requested resources, but the software available to you at this step is relatively minimal.  To make use of some packages like ROOT or torch, we should now load a virtual environment.  There are many approaches to virtualization, and you should use your favorite one.  The most common tool for this, and the one with most support for S3DF users is `singularity` (`Apptainer`).  To load a singularity image as an interactive environment, try:

> `singularity exec --nv -B /sdf,/lscratch [image] $SHELL`

Where [image] points to the location on disk of a singularity image file.  One such file which works well for this software is `/sdf/group/neutrino/images/larcv2_ub22.04-cuda12.1-pytorch2.2.1-larndsim.sif`.  This will once again place you into a new environment in an interactive terminal session.  You will now have access to some useful pieces of pre-compiled software, and you're ready to start producing some data for study!

### Notebook Interface

## Generating a Sample with `edep-sim` and `MPV/MPR`

## [Optional] Convert `edep-sim` output to HDF5

## Detector Simulation Using GamPIXpy

`python batch_sim.py /sdf/data/neutrino/yuntse/lartpc_rd/gampix/g4/rad/fullgeoanatruth-vd-reduced_g4_00.h5  -o /sdf/data/neutrino/dougl215/gampixpy/rad/rad_fullgeoanatruth-vd-reduced_g4_00_2Mhz_full_timefix_blahblahblah.h5 -r ../gampixpy/readout_config/GAMPixD_vertex_tagging.yaml -d ./far_detector_vd.yaml -n 3`

## Analysis of Simulation Output

### Provided Tools

### Other Useful Tools