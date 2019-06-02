The following instructions illustrate the steps for installing a non-release fork of Ceph (such as Skyhook) on a CloudLab instance. The examples use a 1osd image (skyhook-ub18bio-g5-1osd`).

0. Spin up a CloudLab Ubuntu 18 instance.
1. On all nodes (from `~`):
```
# from ~ on all nodes :
sudo apt-get update
sudo apt-get install tmux
sudo apt-get install vim
```
2. On all nodes (from `~`), change the hostnames.
e.g. on `client0`:
```
# from client0:~
sudo hostname client0
HOSTNAME=client0
```
e.g. on `osd0`:
```
# from osd0:~
sudo hostname osd0
HOSTNAME=osd0
```
3. On all nodes (from `~`), simplify `/etc/hosts` with node identifiers.
```
# from ~ on all nodes :
sudo vi /etc/hosts
```
example contents for 1osd cluster:
```
127.0.0.1       localhost
10.10.1.2       client0
10.10.1.1       osd0
```
4. On all nodes (from `~`), copy your <u><b>PRIVATE</b></u> CloudLab ssh key into `.ssh/id_rsa`
```
# from ~ on all nodes :
vi .ssh/id_rsa
chmod 0600 .ssh/id_rsa
```
5. Copy the following files into `~` on `client0` and create a nodes.txt file with all the node identifiers for the cluster:
```
# from client0:~
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
cp /proj/skyhook-PG0/projscripts/mount-sd* . ;
cp /proj/skyhook-PG0/projscripts/cluster_setup_copy_ssh_keys.sh  . ;
cp /proj/skyhook-PG0/projscripts/zap-sd* . ;
echo client0 >> nodes.txt ;
echo osd0 >> nodes.txt ;
```
6. Setup the cluster ssh.
```
# from client0:~
sh cluster_setup_copy_ssh_keys.sh
```
7. Format the 500GB SSD drive. This is important because ceph forks are ~30GB in size and therefore cannot fit on the default partition on CloudLab nodes. The sd* label will be different, depending upon your CloudLab node hardware. Use `lsblk` to determine the label for your 500GB SSD drive. For the `c220g5` nodes in this example, the SSD is on `/dev/sda4`. <br>
Run the format script for the appropriate drive.
```
# from client0:~
sh format-sda4.sh # pass in your user name (e.g. sh format-sda4.sh kat)
```
8. Go to the newly formatted drive and clone skyhook-ceph for later.
```
# from client0:~
cd /mnt/sda4
git clone https://github.com/uccross/skyhook-ceph.git
```
9. Go back to `~` and install `ceph-deploy`
```
cd ~
# from client0:~
sudo apt-get -f install ;
sudo apt-get install -y python-virtualenv ;
mkdir cluster ;
cd cluster ;
virtualenv env ;
env/bin/pip install ceph-deploy==1.5.38 ; # the release closest after luminous
```
10. Install ceph-luminous on ALL nodes in the cluster.
```
# from client0:~/cluster
env/bin/ceph-deploy install --release=luminous client0 osd0
```
11. The above command pulls and installs the latest stable release of luminous on the specified nodes in the cluster.<br>
THIS DOES NOT REFLECT THE CODE IN YOUR FORK/BRANCH!<br>
Installing your special copy of Ceph requires selectively replacing/installing files from a deb distribution of your fork/branch in the appropriate locations on your cluster AFTER performing a clean luminous install.<br>
<br>
In the general case, you will have to:<br>
i. know which lib*.so files encompass your code changes from vanilla Ceph<br>
ii. know which daemon binaries are effected by your code changes<br>
iii. generate the deb files for your fork/branch with `dpkg` (see //link)<br>
iv. copy the deb files somewhere in your CloudLab cluster instance<br>
v. extract the specific `lib*.so.1.0.0` and daemon binary files you're in<br>
vi. examine the locations of the corresponding files in the luminous install for appropriate paths<br>
vii. copy the `lib*.so.1.0.0` and binary files in the appropriate locations.<br>
<br>
For simplicity, let's assume your fork/branch represents a clean cls extension of vanilla Ceph (e.g. Skyhook). Then you will search your deb files for the `libcls_<extension name>.so.1.0.0` encompassing the changes and the `ceph-osd` binary and copy the files to the appropriate locations in the installation hierarchy created by the vanilla Ceph luminous install. For Skyhook, the cls extension is in tabular, so we'll be looking for `libcls_tabular.so.1.0.0`.

12. First, figure out which deb files contain `ceph-osd` and `libcls_tabular.so.1.0.0` using the `search.sh` script in the shared `projscripts/` directory.
```
# from client0:
cd <path to your deb files on this cloudlab instance>
cp /proj/skyhook-PG0/projscripts/search.sh .
sh search.sh ceph-osd
```
example:
```
kat@osd0:/proj/skyhook-PG0/cephbits/katbits-ub18$ ls
ceph_12.2.7-1_amd64.deb                  librgw2-dbg_12.2.7-1_amd64.deb
ceph-base_12.2.7-1_amd64.deb             librgw-dev_12.2.7-1_amd64.deb
ceph-base-dbg_12.2.7-1_amd64.deb         python3-ceph-argparse_12.2.7-1_amd64.deb
ceph-common_12.2.7-1_amd64.deb           python3-cephfs_12.2.7-1_amd64.deb
ceph-common-dbg_12.2.7-1_amd64.deb       python3-cephfs-dbg_12.2.7-1_amd64.deb
ceph-fuse_12.2.7-1_amd64.deb             python3-rados_12.2.7-1_amd64.deb
ceph-fuse-dbg_12.2.7-1_amd64.deb         python3-rados-dbg_12.2.7-1_amd64.deb
ceph-mds_12.2.7-1_amd64.deb              python3-rbd_12.2.7-1_amd64.deb
ceph-mds-dbg_12.2.7-1_amd64.deb          python3-rbd-dbg_12.2.7-1_amd64.deb
ceph-mgr_12.2.7-1_amd64.deb              python3-rgw_12.2.7-1_amd64.deb
ceph-mgr-dbg_12.2.7-1_amd64.deb          python3-rgw-dbg_12.2.7-1_amd64.deb
ceph-mon_12.2.7-1_amd64.deb              python-ceph_12.2.7-1_amd64.deb
ceph-mon-dbg_12.2.7-1_amd64.deb          python-cephfs_12.2.7-1_amd64.deb
ceph-osd_12.2.7-1_amd64.deb              python-cephfs-dbg_12.2.7-1_amd64.deb
ceph-osd-dbg_12.2.7-1_amd64.deb          python-rados_12.2.7-1_amd64.deb
ceph-resource-agents_12.2.7-1_amd64.deb  python-rados-dbg_12.2.7-1_amd64.deb
ceph-test_12.2.7-1_amd64.deb             python-rbd_12.2.7-1_amd64.deb
ceph-test-dbg_12.2.7-1_amd64.deb         python-rbd-dbg_12.2.7-1_amd64.deb
libcephfs2_12.2.7-1_amd64.deb            python-rgw_12.2.7-1_amd64.deb
libcephfs2-dbg_12.2.7-1_amd64.deb        python-rgw-dbg_12.2.7-1_amd64.deb
libcephfs-dev_12.2.7-1_amd64.deb         radosgw_12.2.7-1_amd64.deb
libcephfs-java_12.2.7-1_all.deb          radosgw-dbg_12.2.7-1_amd64.deb
libcephfs-jni_12.2.7-1_amd64.deb         rados-objclass-dev_12.2.7-1_amd64.deb
librados2_12.2.7-1_amd64.deb             rbd-fuse_12.2.7-1_amd64.deb
librados2-dbg_12.2.7-1_amd64.deb         rbd-fuse-dbg_12.2.7-1_amd64.deb
librados-dev_12.2.7-1_amd64.deb          rbd-mirror_12.2.7-1_amd64.deb
libradosstriper1_12.2.7-1_amd64.deb      rbd-mirror-dbg_12.2.7-1_amd64.deb
libradosstriper1-dbg_12.2.7-1_amd64.deb  rbd-nbd_12.2.7-1_amd64.deb
libradosstriper-dev_12.2.7-1_amd64.deb   rbd-nbd-dbg_12.2.7-1_amd64.deb
librbd1_12.2.7-1_amd64.deb               remove-local-deb-pkgs-via-dpkg.sh
librbd1-dbg_12.2.7-1_amd64.deb           search.sh
librbd-dev_12.2.7-1_amd64.deb
librgw2_12.2.7-1_amd64.deb
kat@osd0:/proj/skyhook-PG0/cephbits/katbits-ub18$ sh search.sh ceph-osd
$1 is NOT empty
using search string 'ceph-osd'
checking in ceph-base-dbg_12.2.7-1_amd64.deb:
checking in ceph-base_12.2.7-1_amd64.deb:
checking in ceph-common-dbg_12.2.7-1_amd64.deb:
checking in ceph-common_12.2.7-1_amd64.deb:
checking in ceph-fuse-dbg_12.2.7-1_amd64.deb:
checking in ceph-fuse_12.2.7-1_amd64.deb:
checking in ceph-mds-dbg_12.2.7-1_amd64.deb:
checking in ceph-mds_12.2.7-1_amd64.deb:
checking in ceph-mgr-dbg_12.2.7-1_amd64.deb:
checking in ceph-mgr_12.2.7-1_amd64.deb:
checking in ceph-mon-dbg_12.2.7-1_amd64.deb:
checking in ceph-mon_12.2.7-1_amd64.deb:
checking in ceph-osd-dbg_12.2.7-1_amd64.deb:
drwxr-xr-x root/root         0 2018-07-16 11:00 ./usr/share/doc/ceph-osd-dbg/
-rw-r--r-- root/root      2696 2018-07-16 11:00 ./usr/share/doc/ceph-osd-dbg/changelog.Debian.gz
-rw-r--r-- root/root      6142 2018-07-16 11:00 ./usr/share/doc/ceph-osd-dbg/copyright
checking in ceph-osd_12.2.7-1_amd64.deb:
-rw-r--r-- root/root       639 2018-07-16 11:00 ./etc/init/ceph-osd-all-starter.conf
-rw-r--r-- root/root       113 2018-07-16 11:00 ./etc/init/ceph-osd-all.conf
-rw-r--r-- root/root       722 2018-07-16 11:00 ./etc/init/ceph-osd.conf
-rw-r--r-- root/root        49 2018-07-16 11:00 ./etc/sysctl.d/30-ceph-osd.conf
-rw-r--r-- root/root       181 2018-07-16 11:00 ./lib/systemd/system/ceph-osd.target
-rw-r--r-- root/root       711 2018-07-16 11:00 ./lib/systemd/system/ceph-osd@.service
-rw-r--r-- root/root      9038 2018-07-16 11:00 ./lib/udev/rules.d/95-ceph-osd.rules
-rwxr-xr-x root/root  19631048 2018-07-16 11:00 ./usr/bin/ceph-osd
-rwxr-xr-x root/root   4149008 2018-07-16 11:00 ./usr/bin/ceph-osdomap-tool
-rwxr-xr-x root/root      1251 2018-07-16 11:00 ./usr/lib/ceph/ceph-osd-prestart.sh
drwxr-xr-x root/root         0 2018-07-16 11:00 ./usr/share/doc/ceph-osd/
-rw-r--r-- root/root      2696 2018-07-16 11:00 ./usr/share/doc/ceph-osd/changelog.Debian.gz
-rw-r--r-- root/root      6142 2018-07-16 11:00 ./usr/share/doc/ceph-osd/copyright
-rw-r--r-- root/root      1830 2018-07-16 11:00 ./usr/share/man/man8/ceph-osd.8.gz
checking in ceph-resource-agents_12.2.7-1_amd64.deb:
checking in ceph-test-dbg_12.2.7-1_amd64.deb:
checking in ceph-test_12.2.7-1_amd64.deb:
checking in ceph_12.2.7-1_amd64.deb:
checking in libcephfs-dev_12.2.7-1_amd64.deb:
checking in libcephfs-java_12.2.7-1_all.deb:
checking in libcephfs-jni_12.2.7-1_amd64.deb:
checking in libcephfs2-dbg_12.2.7-1_amd64.deb:
checking in libcephfs2_12.2.7-1_amd64.deb:
checking in librados-dev_12.2.7-1_amd64.deb:
checking in librados2-dbg_12.2.7-1_amd64.deb:
checking in librados2_12.2.7-1_amd64.deb:
checking in libradosstriper-dev_12.2.7-1_amd64.deb:
checking in libradosstriper1-dbg_12.2.7-1_amd64.deb:
checking in libradosstriper1_12.2.7-1_amd64.deb:
checking in librbd-dev_12.2.7-1_amd64.deb:
checking in librbd1-dbg_12.2.7-1_amd64.deb:
checking in librbd1_12.2.7-1_amd64.deb:
checking in librgw-dev_12.2.7-1_amd64.deb:
checking in librgw2-dbg_12.2.7-1_amd64.deb:
checking in librgw2_12.2.7-1_amd64.deb:
checking in python-ceph_12.2.7-1_amd64.deb:
checking in python-cephfs-dbg_12.2.7-1_amd64.deb:
checking in python-cephfs_12.2.7-1_amd64.deb:
checking in python-rados-dbg_12.2.7-1_amd64.deb:
checking in python-rados_12.2.7-1_amd64.deb:
checking in python-rbd-dbg_12.2.7-1_amd64.deb:
checking in python-rbd_12.2.7-1_amd64.deb:
checking in python-rgw-dbg_12.2.7-1_amd64.deb:
checking in python-rgw_12.2.7-1_amd64.deb:
checking in python3-ceph-argparse_12.2.7-1_amd64.deb:
checking in python3-cephfs-dbg_12.2.7-1_amd64.deb:
checking in python3-cephfs_12.2.7-1_amd64.deb:
checking in python3-rados-dbg_12.2.7-1_amd64.deb:
checking in python3-rados_12.2.7-1_amd64.deb:
checking in python3-rbd-dbg_12.2.7-1_amd64.deb:
checking in python3-rbd_12.2.7-1_amd64.deb:
checking in python3-rgw-dbg_12.2.7-1_amd64.deb:
checking in python3-rgw_12.2.7-1_amd64.deb:
checking in rados-objclass-dev_12.2.7-1_amd64.deb:
checking in radosgw-dbg_12.2.7-1_amd64.deb:
checking in radosgw_12.2.7-1_amd64.deb:
checking in rbd-fuse-dbg_12.2.7-1_amd64.deb:
checking in rbd-fuse_12.2.7-1_amd64.deb:
checking in rbd-mirror-dbg_12.2.7-1_amd64.deb:
checking in rbd-mirror_12.2.7-1_amd64.deb:
checking in rbd-nbd-dbg_12.2.7-1_amd64.deb:
checking in rbd-nbd_12.2.7-1_amd64.deb:
kat@osd0:/proj/skyhook-PG0/cephbits/katbits-ub18$