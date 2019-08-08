Directions to clone and build. Tested on clean install of 64-bit Ubuntu 14.04 with cmake added (current versions: gcc 4.8.4 and cmake 2.8.12.2).  NOTE: requires at least 30GB disk space to build.  First build takes about 25 minutes on 3.2GHz 12 core machine.  

***

`sudo apt-get update;`

`sudo apt-get install cmake git gnupg -y;`

`git clone https://github.com/uccross/skyhook-ceph.git;`

`cd skyhook-ceph;`

***

`#` Checkout latest and verify branch before running submodule update.

`git pull`

`git checkout skyhook-luminous;`

`git branch -a;`

`git submodule update --init --recursive;`

`sudo ./install-deps.sh;`

`./do_cmake.sh;`

***

`#` BUILD Ceph with Skyhook
`cd build;`

`make -jN cls_tabular run-query fbwriter ceph_test_skyhook_query;`  

`#` NOTE: add -jN to create n jobs i.e., if you have 12 cores use -j12 to compile with 12 cores

`#` NOTE: this takes about 4 min with 3.2 GHz 12 core CPU

`#` NOTE: just make cls_tabular only during dev to save time

***
`#` STOP a previously running virtual cluster (if needed)

`../src/stop.sh;`

`#` START a virtual Ceph cluster for testing/development if needed.

`make -jN vstart;`

`#` NOTE: this takes about 9 min with 3.2 GHz 12 core CPU

`../src/stop.sh;`

`../src/vstart.sh -d -n -x;`

***
`#` This will show a cluster status url at the end such as:

`# dashboard urls: http://abc.123.xy.z:41000/`

`#` Similar cluster status info:

`bin/rados df`

