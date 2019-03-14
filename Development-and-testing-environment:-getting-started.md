Skyhook development and testing can be done on your own Linux-machine, using our VM, or docker container below.  

***


1. Linux machine, please go directly to the [[Build]] wiki page.
1. VM instructions, requires 2 cores and 4GB available RAM
    1. On your machine's bios, enable intel/amd virtual execution extensions (for intel these are called VT-x and VT-d)
    2. Install VirtualBox 
    3. Download our Skyhook-ceph development VM  (11GB)
        *  `wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdev-20190220a.ova`
    4. Virtual Box tools->import the ova file, using the default settings.  You can verify the VM settings via settings button->system.  
    5. Start/run the VM: user=dev pass=skyhookdev, please change to custom password after you login.
    6. Compile Ceph with Skyhook: `cd ~/repos/skyhook-ceph/build; make;`
    7. Stop/start a virtual Ceph cluster, this should always be done from the build dir.
        * `make vstart; ../src/stop.sh; ../src/vstart.sh -d -n -x;`


1. Docker instructions