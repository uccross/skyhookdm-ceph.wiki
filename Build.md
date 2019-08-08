Directions to clone and build. Tested on clean install of 64-bit Ubuntu 14.04 with cmake added (current versions: gcc 4.8.4 and cmake 2.8.12.2).  NOTE: requires at least 30GB disk space to build.  First build takes about 25 minutes on 3.2GHz 12 core machine.  

## Install dependencies and clone repo

`sudo apt-get update;`

`sudo apt-get install wget cmake git gnupg -y;`

`git clone https://github.com/uccross/skyhook-ceph.git;`

`cd skyhook-ceph;`

***

## Checkout latest and verify branch before running submodule update.

`git pull`

`git checkout skyhook-luminous;`

`git branch -a;`

`git submodule update --init --recursive;`

`sudo ./install-deps.sh;`

`./do_cmake.sh;`



## BUILD Ceph with Skyhook

`cd build;`

`make -jN cls_tabular run-query fbwriter ceph_test_skyhook_query;`  
   * NOTE: add -jN to create n jobs i.e., if you have 12 cores use -j12 to compile with 12 cores
   * NOTE: this takes about 4 min with 3.2 GHz 12 core CPU
   * NOTE: just make cls_tabular only during dev to save time


`make -jN vstart;`

   * NOTE: this takes about 9 min with 3.2 GHz 12 core CPU

* STOP and restart a virtual cluster for testing

`../src/stop.sh;`
`MGR=1 MDS=0 MON=1  OSD=3  ../src/vstart.sh -d -n -x`

   * NOTE: anytime you recompile you should stop/start the virtual cluster again.

## Get running cluster information
* vstart will show a cluster status url at the end such as `dashboard urls: http://abc.123.xy.z:41000/`

* Similar cluster status info via cmd line: `bin/rados df`

## Run some test queries
You can now go to the [[Run test queries]] page.

