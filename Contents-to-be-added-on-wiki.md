### Docker Container Usage
This part serves as a supplementary material for the Docker Tutorial in Readme.md file. User should notice the difference between *docker run* and *docker start*:
1. *Run*: create a new container of an image, and execute the container. You can create N clones of the same image. The command is: *docker run IMAGE_ID* and **not** *docker run CONTAINER_ID*
2. *Start*: Launch a container previously stopped. For example, if you had stopped a database with the command *docker stop CONTAINER_ID*, you can relaunch the same container with the command *docker start CONTAINER_ID*, and the data and settings will be the same.

We received messages that some user *'loss'* their data after *re-run* the QA image. This is because they are actually creating another container (copy) of the QA image and assigned different *CONTAINER_ID*.

User could check all images available by `docker images` and list all running containers by `docker ps`. The user could look up an exited container ID by `docker ps -a`.

### Remove dangling images
Most users will user QA's docker image on a server, so it is important to clean unused images because insufficient quota is one of the most common erros. 

Docker images consist of multiple layers. Dangling images are layers that have no relationship to any tagged images. They no longer serve a purpose and consume disk space. They can be located by adding the filter flag, *-f* with a value of *dangling=true* to the docker images command. When you’re sure you want to delete them, you can use the docker image prune command:

User can list the images by
```
    docker images -f dangling=true
```
User can remove the images by
```
    docker image prune
```



### Singularity Cache
To make downloading images for build and pull faster and less redundant, Singularity uses a caching strategy. By default, Singularity will create a set of folders in your *$HOME* directory for docker layers, Cloud library images, and metadata.
```
    $HOME/.singularity/cache/library
    $HOME/.singularity/cache/oci
    $HOME/.singularity/cache/oci-tmp
```
One of the most common errors happening during singularity building is *Disk Quota Exceeded*. The user should first check cache with
```
    singularity cache list
```
It’s worth noting that by running the following command: (with no flags)
```
    singularity cache clean
```
By default will just clean the blob cache, but if you do:
```
    singularity cache clean --all
``` 