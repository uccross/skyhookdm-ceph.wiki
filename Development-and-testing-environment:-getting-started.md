Skyhook development and testing can be done directly on your own machine (linux/ubuntu), using our VM, or docker container.  Instructions for each are below.  Development and testing requires about 30GB of disk space.

***

*  To use your own Linux machine, please go directly to the [[Build]] wiki page to clone and compile onto your machine, then you can [[Run test queries]].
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
* Docker instructions
    1.  Install [docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
    2.  On your host machine, create this dir path (or any path you like) `mkdir -p /home/<you>/repos/docker1`  the source files will be stored here on your host machine but visible for compile within the container.
    3. Start the container, will start as root user, note the absolute path is required
        * `docker run -ti -v /home/<you>/repos/docker1:/home/dev/repos/docker1 jlefevre/skyhookdev:latest`
    4. `su dev` (pass=skyhookdev, please change to custom password)
    5. `cd ~/repos/docker1/skyhook-ceph/build`
    6.  `git pull` # to get the latest code
    7. `make`
    8. Stop/start a virtual Ceph cluster, this should always be done from the build dir.
        * `make vstart; ../src/stop.sh; ../src/vstart.sh -d -n -x;`
    9. Now you can [[Run test queries]], and stop the virtual cluster when done.
    10. Some useful docker commands
        * detach from running container `crtl-p ctrl-q`
        * show the running containers `docker ps -a`
        * attach to running container `docker attach <container id>`
        * stop a running container `docker stop <container id>`
        * show all images stored locally `docker images -a`

*Thanks to Mark Seibel for help with testing these.
