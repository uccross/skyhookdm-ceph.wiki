The following instructions illustrate the steps for installing a non-release fork of Ceph (such as Skyhook) on a CloudLab instance. The examples use a 1osd image (skyhook-ub18bio-g5-1osd`).

0. Spin up a CloudLab Ubuntu 18 instance.
1. On all nodes (from `~`):
```
# from ~ on all nodes :
sudo apt-get update ;
sudo apt-get install tmux ;
sudo apt-get install vim ;
```
2. On all nodes (from `~`), change the hostnames.
e.g. on `client0`:
```
# from client0:~
sudo hostname client0 ;
HOSTNAME=client0 ;
```
e.g. on `osd0`:
```
# from osd0:~
sudo hostname osd0 ;
HOSTNAME=osd0 ;
```
3. On all nodes (from `~`), simplify `/etc/hosts` with node identifiers.
```
# from ~ on all nodes :
sudo vi /etc/hosts ;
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
vi .ssh/id_rsa ;
chmod 0600 .ssh/id_rsa ;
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
sh cluster_setup_copy_ssh_keys.sh ;
```
7. Format the 500GB SSD drive. This is important because ceph forks are ~30GB in size and therefore cannot fit on the default partition on CloudLab nodes. The sd* label will be different, depending upon your CloudLab node hardware. Use `lsblk` to determine the label for your 500GB SSD drive. For the `c220g5` nodes in this example, the SSD is on `/dev/sda4`. <br>
Run the format script for the appropriate drive.
```
# from client0:~
sh format-sda4.sh ; # pass in your user name (e.g. sh format-sda4.sh kat)
```
8. Go to the newly formatted drive and clone skyhook-ceph for later.
```
# from client0:~
cd /mnt/sda4 ;
git clone https://github.com/uccross/skyhook-ceph.git ;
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
env/bin/ceph-deploy install --release=luminous client0 osd0 ;
```
11. The above command pulls and installs the latest stable release of luminous on the specified nodes in the cluster.<br>
THIS DOES NOT REFLECT THE CODE IN YOUR FORK/BRANCH!<br>
Installing your special copy of Ceph requires selectively replacing/installing files from a deb distribution of your fork/branch in the appropriate locations on your cluster AFTER performing a clean luminous install.<br>
<br>
In the general case, you will have to:<br>
i. know which lib*.so files encompass your code changes from vanilla Ceph<br>
ii. know which daemon binaries are effected by your code changes<br>
iii. generate the deb files for your fork/branch with `dpkg` (see [Building Deb Files for Cloudlab Installs][https://github.com/uccross/skyhook-ceph/wiki/*Building-Deb-Files-for-Cloudlab-Installs-(updated-Spring-2019)])<br>
iv. copy the deb files somewhere in your CloudLab cluster instance<br>
v. extract the specific `lib*.so.1.0.0` and daemon binary files you're in<br>
vi. examine the locations of the corresponding files in the luminous install for appropriate paths<br>
vii. copy the `lib*.so.1.0.0` and binary files in the appropriate locations.<br>
<br>
For simplicity, let's assume your fork/branch represents a clean cls extension of vanilla Ceph (e.g. Skyhook). Then you will search your deb files for the `libcls_<extension name>.so.1.0.0` encompassing the changes and the `ceph-osd` binary and copy the files to the appropriate locations in the installation hierarchy created by the vanilla Ceph luminous install. For Skyhook, the cls extension is in tabular, so we'll be looking for `libcls_tabular.so.1.0.0`.

12. First, figure out which deb files contain `ceph-osd` and `libcls_tabular.so.1.0.0` using the `search.sh` script in the shared `projscripts/` directory.
```
# from client0:
cd <path to your deb files on this cloudlab instance> ;
cp /proj/skyhook-PG0/projscripts/search.sh . ;
sh search.sh ceph-osd ;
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
```
so, `ceph-osd_12.2.7-1_amd64.deb` contains the `ceph-osd` binary in `./usr/bin`

13. Do the same search for `libcls_tabular`
```
kat@osd0:/proj/skyhook-PG0/cephbits/katbits-ub18$ sh search.sh libcls_tabular
$1 is NOT empty
using search string 'libcls_tabular'
checking in ceph-base-dbg_12.2.7-1_amd64.deb:
checking in ceph-base_12.2.7-1_amd64.deb:
-rw-r--r-- root/root    617808 2018-07-16 11:00 ./usr/lib/rados-classes/libcls_tabular.so.1.0.0
lrwxrwxrwx root/root         0 2018-07-16 11:00 ./usr/lib/rados-classes/libcls_tabular.so -> libcls_tabular.so.1
lrwxrwxrwx root/root         0 2018-07-16 11:00 ./usr/lib/rados-classes/libcls_tabular.so.1 -> libcls_tabular.so.1.0.0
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
checking in ceph-osd_12.2.7-1_amd64.deb:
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
```
so, the files relevant for `tabular` are in `ceph-base_12.2.7-1_amd64.deb`.

14. Next, figure out where `ceph-osd` lives and `libcls` live in the vanilla Ceph install. Note the find will take a bit.
```
kat@osd0:~$ which ceph-osd
/usr/bin/ceph-osd
kat@osd0:~$ time sudo find / -name libcls*
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lock.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_version.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_timeindex.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rbd.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_kvs.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_cephfs.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_sdk.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_statelog.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lock.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_numops.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_hello.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_kvs.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_numops.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_user.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_tabular.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rbd.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rgw.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_log.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_cephfs.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lua.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rgw.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_user.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_timeindex.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_hello.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_tabular.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_sdk.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_replica_log.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_cephfs.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lock.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_refcount.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_statelog.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rbd.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_sdk.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_version.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_journal.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_numops.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_timeindex.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_hello.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_user.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_statelog.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_replica_log.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_rgw.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_version.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_kvs.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_log.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_journal.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_journal.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lua.so.1.0.0
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_lua.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_refcount.so.1
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_tabular.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_replica_log.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_log.so
/proj/skyhook-PG0/cephbits/katbits-ub18/temp/usr/lib/rados-classes/libcls_refcount.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_kvs.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_journal.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_timeindex.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lock.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lua.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_log.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_replica_log.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rbd.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_user.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lock.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_cephfs.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_cephfs.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_hello.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_statelog.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_journal.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_numops.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rgw.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_numops.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_timeindex.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_kvs.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_user.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_hello.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_replica_log.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_user.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_replica_log.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lock.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_timeindex.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_sdk.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lua.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_version.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_version.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rbd.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rgw.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_refcount.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_kvs.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_sdk.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_lua.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_numops.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_refcount.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_hello.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_statelog.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_cephfs.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_version.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rgw.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_rbd.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_statelog.so
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_journal.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_refcount.so.1.0.0
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_sdk.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_log.so.1
/usr/lib/x86_64-linux-gnu/rados-classes/libcls_log.so

real	0m37.494s
user	0m1.410s
sys	0m4.335s
kat@osd0:~$
```
So, `ceph-osd` is in `/usr/bin` and `libcls` files go in `/usr/lib/x86_64-linux-gnu/rados-classes/`.

16. Unpack the special `ceph-osd` from your fork.
```
# from client0 (or any other node since this is the shared dir)
cd <path to your deb files>/ ;
mkdir temp_cephosd ;
cd temp_cephosd ;
dpkg-deb -x ../ceph-osd_12.2.7-1_amd64.deb . ;
```
17. Unpack the special `libcls_tabular` shared object file from your fork.
```
# from client0 (or any other node since this is the shared dir)
cd <path to your deb files>/ ;
mkdir temp_tabular ;
cd temp_tabular ;
dpkg-deb -x ../ceph-base_12.2.7-1_amd64.deb . ;
```
18. Overwrite the existing `ceph-osd` on ALL NODES.
e.g. on client0
```
cd /usr/bin ;
sudo cp /proj/skyhook-PG0/cephbits/katbits-ub18/temp_cephosd/usr/bin/ceph-osd . ;
```
19. Copy over the libcls file on ALL NODES (`libcls_tabular.so.1.0.0` file ONLY!)
```
cd /usr/lib/x86_64-linux-gnu/rados-classes/ ;
sudo cp /proj/skyhook-PG0/cephbits/katbits-ub18/temp_tabular/usr/lib/rados-classes/libcls_tabular.so.1.0.0 . ;
```
20. Match the symlink convention (on ALL NODES!!!).
```
sudo ln -s libcls_tabular.so.1.0.0 libcls_tabular.so.1 ;
sudo ln -s libcls_tabular.so.1 libcls_tabular.so ;
```
Always double check:
```
kat@client0:/usr/lib/x86_64-linux-gnu/rados-classes$ ls -alh | grep tab
lrwxrwxrwx  1 root root   19 Jun  1 20:50 libcls_tabular.so -> libcls_tabular.so.1
lrwxrwxrwx  1 root root   23 Jun  1 20:50 libcls_tabular.so.1 -> libcls_tabular.so.1.0.0
-rw-r--r--  1 root root 604K Jun  1 20:48 libcls_tabular.so.1.0.0
kat@client0:/usr/lib/x86_64-linux-gnu/rados-classes$
```
21. Spin up a new Ceph cluster on `client0`.
```
# from client0
cd ~/cluster ;
env/bin/ceph-deploy new client0 ;
```
22. Add these lines (and any other configs you want) to `~/cluster/ceph.conf`
```
osd pool default size = 1
osd pool default min size = 1
osd crush chooseleaf type = 0
osd pool default pg num = 128
osd pool default pgp num = 128
mon_allow_pool_delete = true
osd_class_load_list = *
osd_class_default_list = *
objecter_inflight_op_bytes = 2147483648
enable experimental unrecoverable data corrupting features = *
```
23. Change `mon_hosts` to include all osd addresses.
example:
```
[global]
fsid = 0b80ccb9-78f0-422b-a10a-d1d902897542
mon_initial_members = client0
mon_host = 10.10.1.2, 10.10.1.1
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx

osd pool default size = 1
osd pool default min size = 1
osd crush chooseleaf type = 0
osd pool default pg num = 128
osd pool default pgp num = 128
mon_allow_pool_delete = true
osd_class_load_list = *
osd_class_default_list = *
objecter_inflight_op_bytes = 2147483648
enable experimental unrecoverable data corrupting features = *
```
24. Spin up a new monitor.
```
# from client0:~/cluster
env/bin/ceph-deploy mon create client0 ;
```
25. Gatherkeys as the last step in prep for adding OSDs.
```
# from client0:~/cluster
env/bin/ceph-deploy gatherkeys client0 ;
```
26. Provision OSDs.
IMPORTANT!!!!
Figure out which device on the OSDs will host the osd storage. On the `c220g5`s, `sda4` would not work. The guess is because it's a partition. Ceph wants total control of a whole device. So, for `c220g5`s, we're using `sdb`, the 1T HDD. Some CloudLab nodes will have the 500GB SSD as a whole device. In which case, try using that instead.
```
# from client0:~/cluster
# do the following for every osd in the cluster
env/bin/ceph-deploy osd create osd0:/dev/sdb ; #if you're working with more than 1 osd, list them here like osd0:<device path> osd1:<device path> ... osdN:<device path>
```
27. Spin up an admin.
```
# from client0:~/cluster
env/bin/ceph-deploy admin client0 ;
sudo chmod a+r /etc/ceph/ceph.client.admin.keyring ;
ceph osd set noscrub ; #optional. this will trigger status warnings.
ceph osd set nodeep-scrub ; #optional. this will trigger status warnings.
```
28. Make sure the OSDs have the config files.
```
# from client0:~/cluster
env/bin/ceph-deploy config push osd0 ; #if you're working with more than 1 osd, list them here like osd0 osd1 ... osdN
```
29. Spin up a mgr to get rid of warnings.
```
# from client0:~/cluster
env/bin/ceph-deploy mgr create client0 ;
```
30. Create a test pool with the appropriate number of placement groups. (see [https://ceph.com/pgcalc/])
```
# from client0:~/cluster
ceph osd pool create testpool 64 64 replicated ; #or rados mkpool testpool
ceph osd pool set testpool size 1 ; #need to set the size
```
31. Assocaite an application with every pool to get rid of status warnings.
```
ceph osd pool application enable testpool mytest ;
```
32. Try adding objects to the pool.
```
```