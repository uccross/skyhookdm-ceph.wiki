Directions to clone and build. Tested on clean install of 64-bit Ubuntu 14.04 with cmake added (current versions: gcc 4.8.4 and cmake 2.8.12.2).  NOTE: requires at least 30GB disk space to build.  First build takes about 25 minutes on recent 12 core machine.  

`sudo apt-get update`

`sudo apt-get install cmake`

`git clone https://github.com/uccross/skyhook-ceph.git`

`cd skyhook-ceph`

`git branch -a`

`git checkout skyhook-luminous`

`# verify branch`

`git branch -a`

`git submodule update --init --recursive`

`sudo ./install-deps.sh;`

`./do_cmake.sh;`

`cd build;`

`# BUILD ceph with skyhook methods`

`cd build;`

`# to compile tabular changes only`

`make cls_tabular;`

`make;`    

`# NOTE: add -jN to compile with N cores`
