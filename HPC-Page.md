## HPC QA Usage

### Singularity Usage on HPC 
High-performance computing (HPC) is the ability to process data and perform complex calculations at high speeds. However, it does add extra complex when running Singularity on HPC. Here, we are providing a supporting tutorial for running Singularity on CWRU HPC. This should be similarly applied on other HPCs.

#### Request a GPU node
User need to request a GPU node on CWRU HPC first. The computation resources available could be found [here](https://sites.google.com/a/case.edu/hpcc/servers-and-storage/cluster-resources).
``` 
srun -p gpu -N 1 -n 10 -C gpu2080 --gres=gpu:1 --mem=4gb --pty bash
```
Users could adjust the amount of computation power that they require for training.
#### Load proper module 
Users need to load *Singularity* and *Cuda* for using QA Singularity on CWRU HPC.
```
module load singularity
module load cuda/{$version}
```

#### Remote Build
Having the *fakeroot* privilege available on the shared cluster will require additional configuration setup and security. Most HPC machines are not ready to implement *fakeroot* privilege for all users. 

In general, users want to build containers on the Remote Builder, when they don’t have root access on a Linux machine or want to host their containers on the cloud. Therefore, we are providing a tutorial for building singularity image with *--remote*, which does not require *fakeroot* privileges:
1. Users need to sign up for Sylabs.io, [here](https://sylabs.io/). 
2. Generate the token file associated with your Sylabs and store it under Quick Annotator's directory. (E.g. the token file is saved as *QA_token*)
3. User could remote login with (Note: QA_token needs to be put under the directory for login)
```
    export SINGULARITY_DOCKER_USERNAME=-------
    export SINGULARITY_DOCKER_PASSWORD=------- 
    singularity remote login --tokenfile QA_token
```
4. To build SIF of QA, run either: `singularity build --remote --force /mnt/data/home/$CaseID/singularityQA10.sif cuda_10/Singularity10` 
   or
   `singularity build --remote --force /mnt/data/home/$CaseID/singularityQA11.sif cuda_11/Singularity11` from the *QuickAnnotator* folder.

Note: user could check their remote library [here](https://cloud.sylabs.io/builder)

#### Access the running container
It is a little tricky to access the running container. CWRU HPC provides a similar tutorial for [Jupyter notebook](https://sites.google.com/a/case.edu/hpcc/installed-software/ides/jupyter), which is similar to our usage.
1. From the interactive mode inside the GPU node, get the <ip-address>
```
hostname -i
```
2. Open a *new* terminal and create a tunnel to the QA Singularity container using SSH
```
ssh -N -L 5555:<ip-address>:5555 <caseID>@rider.case.edu
```
3. Open a web browser from your PC and navigate to *http://localhost:5555*

*Note:* This command will forward port 5555 from the computer to port 5555 of the container, where our flask server is running as specified in the [config.ini](https://github.com/choosehappy/QuickAnnotator/blob/main/config/config.ini#L6). If this port is occupied on your machine, for example by another user or process, you will need to change {port_number} in the config.ini.

