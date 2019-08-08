Skyhook development and testing can be done directly on your own machine (linux/ubuntu), using our VM, or docker container.  Instructions for each are below.  Development and testing requires about 30GB of disk space.

***
[Linux desktop/laptop instructions](#desktop-instructions)
***

*  To use your own Linux machine, please go directly to the [[Build]] wiki page to clone and compile onto your machine, then you can [[Run test queries]].


***
[VM instructions](#vm-instructions)
***
*  VM instructions (requires 2 cores and 4GB available RAM)
    1. On your machine's bios, enable intel/amd virtual execution extensions (for intel these are called VT-x and VT-d)
    2. Install VirtualBox 
    3. Download our Skyhook-ceph development VM  (11GB)
        *  `wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdev-20190220a.ova`
    4. Virtual Box tools->import the ova file, using the default settings.  You can verify the VM settings via settings button->system.  
    5. Start/run the VM: user=dev pass=skyhookdev, please change to custom password after you login.
    6. `cd ~/repos/skyhook-ceph/build`
    7.  `git pull` # to get the latest code
    8. `make`
    9. Stop/start a virtual Ceph cluster, this should always be done from the build dir.
        * `make vstart; ../src/stop.sh; ../src/vstart.sh -d -n -x;`
    10. Now you can [[Run test queries]], and stop the virtual cluster when done.

***
[Docker instructions](#docker-instructions)
***

* Docker instructions
    1.  Install [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
    1.  On your host machine, create a dir path for your the skyhook-ceph source code. Note this path requires about 30 GB of storage space to build skyhook-ceph. The source files will be stored here on your host machine but visible for compile within the container by using the -v docker command below.
        * `mkdir -p /home/jp/repos/skyhook`  
    1. Start the container, note absolute paths are required
        * `docker run -ti -v /path/on/my/local/machine:/maps/to/some/path/inside/container ubuntu:18.04`
        * `docker run -ti -v /home/jp/repos/skyhook:/usr/local/repos/skyhook ubuntu:18.04`
    1. Now you should be inside the container at a root prompt e.g., root@container_id
        * `cd /usr/local/repos/skyhook`
    1. You can now detach from the running container `ctrl-p  ctrl-q`, and run `docker ps -a` and should see your container is up and running, note the container_id
        * Reattach to the running container `docker attach container_id`
        * Do not type `exit` in the container unless you really want to kill it, else just leave it running.
    1.  Now you can follow directions on the [[Build]] wiki page, then you can execute the test queries on [[Run test queries]] page.

* Some useful docker commands
        * exit from inside a running container and terminate it `exit`
        
        * detach from running container `crtl-p ctrl-q`

        * show the running containers `docker ps -a`

        * attach to running container `docker attach <container id>`

        * stop a running container `docker stop <container id>`

        * show all images stored locally `docker images -a`


*Thanks to Mark Seibel for help with testing these.