Skyhook development and testing can be done directly on your own machine (linux/ubuntu), using our VM, or docker container.  Instructions for each are below.  Development and testing requires about 30GB of disk space.


# Linux desktop instructions

*  To use your own Linux machine, please go directly to the [[Build]] wiki page.  We currently use Ubuntu 18.04 LTS, previous Ubuntu versions (14.04 in particular) may no longer work due to Skyhook's additional library dependencies.  Other linux versions have not been tested, but a recent release from major distribution [supported by Ceph](https://docs.ceph.com/docs/jewel/start/os-recommendations/) is likely to work fine.


# VM Instructions  (Virtual Box or VMWare)  
This is not necessarily recommended due to resources required and other configuration concerns, preferably use [Docker](#docker-instructions) as below.  We have found the VM requires at least 4 cores and 4GB available RAM.

1. On your machine's bios, enable intel/amd virtual execution extensions (for intel these are called VT-x and VT-d).  
1. Install [VirtualBox](https://www.virtualbox.org) or VMWare 
<!--
1. Download our Skyhook-ceph development VM  (11GB) as a single .ova file.
      *  `wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdev-20190220a.ova`
1. Virtual Box tools->import the ova file, using the default settings.  You can verify the VM settings via settings button->system.  
1. Start/run the VM: user=dev pass=skyhookdev, please change to custom password after you login.
-->
1.  Create a new Ubuntu 18.04 LTS image, and start it.  You can create any user you like, the user just needs sudo.
* `mkdir -p /home/<username>/repos`
* `cd /home/<username>/repos`
1.  Goto the [[Build]] wiki page and continue from there, then you can execute the test queries on [[Run test queries]] page.


# Docker instructions  

1.  Install [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
1.  On your host machine, create a dir path for your the skyhook-ceph source code. Note this path requires about 30 GB of storage space to build skyhook-ceph. The source files will be stored there on your host machine but visible for compile within the container by using the -v docker command below.  The container will need write access to this dir on your local machine, this is not normally a problem with docker on a local linux machine but if having trouble saving files to the host machine on Mac or Windows it may need [some configuration](https://docs.docker.com/storage/volumes/).
      * `mkdir -p /home/jp/repos/skyhook`  
1. Start the container, note absolute paths are required
      * `docker run -ti -v /path/on/my/local/machine:/maps/to/some/path/inside/container ubuntu:18.04`
      * `docker run -ti -v /home/jp/repos/skyhook:/usr/local/repos/skyhook ubuntu:18.04`
         * Note your chosen path in the container will be created automatically if it does not exist.
1. Now the container should be running and you should be at a root prompt e.g., root@container_id
      * `cd /usr/local/repos/skyhook`
1. You can now detach from the running container `ctrl-p  ctrl-q`, and run `docker ps -a` and should see your container is up and running, note the container_id
      * Reattach to the running container `docker attach container_id`
      * Do not type `exit` in the container unless you really want to kill it, else just leave it running.
1.  Now you can follow directions on the [[Build]] wiki page, then you can execute the test queries on [[Run test queries]] page.
1. Some useful docker commands
      * show all running containers `docker container ls`
      * exit from inside a running container and terminate it `exit`   
      * detach from running container `crtl-p ctrl-q`
      * show all containers and their current status `docker ps -a`
      * attach to running container `docker attach <container_id>`
      * stop a running container `docker stop <container id>`
      * show all images stored locally `docker images -a`

*Thanks to Mark Seibel for help with testing these.