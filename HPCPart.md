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

#### Access the running container
It is a little tricky to access the running container. CWRU HPC provides a similar tutorial for [Jupyter notebook](https://sites.google.com/a/case.edu/hpcc/installed-software/ides/jupyter), which is similar to our usage.
1. From the interactive mode inside the GPU node, get the <ip-address>
```
hostname -i
```
2. Open a new terminal and create a tunnel to the QA Singularity container using SSH
```
ssh -N -L 5555:<ip-address>:5555 <caseID>@rider.case.edu
```
3. Open a web browser from your PC and navigate to *http://localhost:5555*

*Note:* This command will forward port 5555 from the computer to port 5555 of the container, where our flask server is running as specified in the [config.ini](https://github.com/choosehappy/QuickAnnotator/blob/main/config/config.ini#L6). If this port is occupied on your machine, for example by another user or process, you will need to change {port_number} in the config.ini.

### Docker Container Usage
This part serves as a supplementary material for the Docker Tutorial in Readme.md file. User should notice the difference between *docker run* and *docker start*:
1. *Run*: create a new container of an image, and execute the container. You can create N clones of the same image. The command is: *docker run IMAGE_ID* and **not** *docker run CONTAINER_ID*
2. *Start*: Launch a container previously stopped. For example, if you had stopped a database with the command *docker stop CONTAINER_ID*, you can relaunch the same container with the command *docker start CONTAINER_ID*, and the data and settings will be the same.

We received messages that some user *'loss'* their data after *re-run* the QA image. This is because they are actually creating another container (copy) of the QA image and assigned different *CONTAINER_ID*.

User could check all images available by `docker images` and list all running containers by `docker ps`. The user could look up an exited container ID by `docker ps -a`.