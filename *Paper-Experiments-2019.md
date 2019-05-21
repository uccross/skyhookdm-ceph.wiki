======================================================<br>
SET UP CEPH ON INSTANCE NODES<br>
======================================================<br>
1. Spin up an instance on CloudLab. This example uses a 2-node `client0`-`osd0` configuration.
2. Become root on all nodes immediately with `sudo su -` and install `tmux` and `vim`
```
apt-get update ;
apt-get install tmux ;
apt-get install vim ;
apt-get install sysstat ;
```
3. Change hostnames on all nodes to avoid networking confusion.
```
hostname client0 ;
HOSTNAME=client0 ;
```
4. On `client0`, copy these files from the shared and get a `nodes.txt` file with the node labels in a list.
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
cp /proj/skyhook-PG0/projscripts/cluster_setup_copy_ssh_keys.sh  . ;
cp /proj/skyhook-PG0/projscripts/zap-sd* . ;
echo client0 >> nodes.txt ;
echo osd0 >> nodes.txt ;
```
5. On each osd, copy only the format scripts. 
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
```
6. On `client0`, configure the cluster ssh.
```
sh cluster_setup_copy_ssh_keys.sh ;
```
7. On all nodes, make sure `sda4` is the 500GB SSD (check with `lsblk`) and run `format-sda4.sh`. If `sda4` is not the 500GB SSD, replace the string 'sda4' in the `format-sda4.sh` script with the appropriate identifier.
```
sh format-sda4.sh ; # pass in username e.g. 'sh format-sda4.sh kat ;'
```
8. On `client0`, also reformat the 1TB HDD, which is `sdb` in the case of `c220g5` nodes.
```
sh format-sdb.sh ;  # pass in username e.g. 'sh format-sdb.sh kat ;'
```
9. Install some version of Ceph. Here's the line for installing from deb files saved in the shared dir. Change the path to something appropriate. This will take awhile--may want to use `tmux` (but would need to install it first).
```
apt-get update ; apt-get -f install ;  apt-get update; sudo dpkg -i /proj/skyhook-PG0/cephbits/kat_skyhook1227_ub14_g5/*.deb; sudo apt-get install -f -y; sudo dpkg -i /proj/skyhook-PG0/cephbits/kat_skyhook1227_ub14_g5/*.deb ;
```
10. Install ceph-deploy (VERSION `1.5.37`!!!!) on `client0` <u>only</u> and run initial setup commands.
```
sudo apt-get -f install ;
sudo apt-get install -y python-virtualenv ;
mkdir cluster ;
cd cluster ;
virtualenv env ;
env/bin/pip install ceph-deploy==1.5.37 ;
env/bin/ceph-deploy new client0 ;
env/bin/ceph-deploy mon create-initial ;
```
11. On `client0`, copy `nodes.txt` and `zap-sdb.sh` into `~/cluster`.
12. On `client0` in `~/cluster`, remove 'client0' from `nodes.txt`. 
13. On `client0` in `~/cluster`, run the `zap-sdb.sh` script to reformat the 1TB HDDs on the osd nodes. 
```
sh zap-sdb.sh ;
```
14. More setup stuff.
```
env/bin/ceph-deploy admin client0 ;
sudo chmod a+r /etc/ceph/ceph.client.admin.keyring ;
ceph osd set noscrub ;
ceph osd set nodeep-scrub ;
```
======================================================<br>
SET UP CEPH FILE SYSTEM ON INSTANCE NODES<br>
======================================================<br>
15. Create MDS for filesystem.
```
env/bin/ceph-deploy mds create client0 ;
```
16. Create metadata and data pools for the filesystem.
```
ceph osd pool create katfs_meta 64 64 replicated ;
ceph osd pool create katfs_data 64 64 replicated ;
ceph osd pool set katfs_meta size 1 ;
ceph osd pool set katfs_data size 1 ;
```
17. Create the filesystem.
```
ceph fs new katfs katfs_meta katfs_data
```
18. Make a directory to mount with cephfs.
```
mkdir /mnt/katfs ;
```
19. Check status to make sure MDS is up and active.
20. Mount cephfs in the newly made directory.
```
ceph-fuse -k /etc/ceph/ceph.client.admin.keyring -c /etc/ceph/ceph.conf /mnt/katfs ;
```
21. In `/mnt/sda4` on `client0`, clone the repo, checkout the appropriate branch, and compile.
```
cd /mnt/sda4 ;
git clone https://github.com/uccross/skyhook-ceph.git ;
cd skyhook-ceph ;
git checkout skyhook-transforms ;
./install-deps.sh ;
./do_cmake.sh ;
cd build ;
make -j 34 ;
```
======================================================<br>
SET UP STORED DATA FOR PAPER EXPERIMENTS : OBJ V FILE READS<br>
======================================================<br>
22. Make the pool and store the data.
```
ceph osd pool create paper_experiments_pool 64 64 replicated ;
ceph osd pool set paper_experiments_pool size 1 ;
rados -p paper_experiments_pool put objvfile_1mb /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_1mb.txt ;
rados -p paper_experiments_pool put objvfile_10mb /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_10mb.txt ;
rados -p paper_experiments_pool put objvfile_100mb /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_100mb.txt ;
```
23. Also copy the data files to `/mnt/katfs`.
```
cp /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_1mb.txt /mnt/katfs ;
cp /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_10mb.txt /mnt/katfs ;
cp /proj/skyhook-PG0/kat_stuff/dataset_obj_v_file_100mb.txt /mnt/katfs ;
```