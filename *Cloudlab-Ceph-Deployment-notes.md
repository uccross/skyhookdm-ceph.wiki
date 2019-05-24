(kat: up-to-date as of Spring 2019)
======================================================<br>
SET UP CEPH ON INSTANCE NODES<br>
======================================================<br>
1. Spin up an instance on CloudLab. This example uses a 2-node `client0`-`osd0` configuration.  SSH to each machine, the below instructions assume cd into your home directory and as user yourself.
2. Install packages:
```
sudo apt-get update ;
sudo apt-get install tmux ;
sudo apt-get install vim ;
sudo apt-get install sysstat ;
```
3. Change the hostname on each node to avoid networking confusion.
On `client0` :
```
sudo hostname client0 ;
HOSTNAME=client0 ;
```
On `osd0` (and all other osds):
```
sudo hostname osd0 ;
HOSTNAME=osd0 ;
```
4. On `client0`, copy these files from the shared and get a `nodes.txt` file with the node labels in a list.
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
cp /proj/skyhook-PG0/projscripts/mount-sd* . ;
cp /proj/skyhook-PG0/projscripts/cluster_setup_copy_ssh_keys.sh  . ;
cp /proj/skyhook-PG0/projscripts/zap-sd* . ;
echo client0 >> nodes.txt ;
echo osd0 >> nodes.txt ;
```
5. On each osd, copy only the format scripts and mount scripts. 
```
cp /proj/skyhook-PG0/projscripts/format-sdX.sh . ; cp /proj/skyhook-PG0/projscripts/mount-sdX.sh . ;
```
6. On `client0` - configure the cluster ssh. Assumes there is a local file ~/.ssh/id_rsa with permissions 0600 that is the private key for your user's ssh access to cloudlab machines.  Afterward, please confirm by 'ssh client0', 'ssh osd0' etc, works fine without password prompt or known hosts prompt.
```
sh cluster_setup_copy_ssh_keys.sh ;
```
7. On OSD nodes ONLY - Prepare appropriate disk for Ceph storage (NOT on the client node).  We prefer to use each machine's SSD, so identify that device using `lsblk`, note SSD's size is ~450GB on Cloudlab Wisconsin machines (c220/240-g1/2/5 hardware).  Else use any disk that is not already partitioned into slices, we should only use full raw devices.
```
sh format-sdaX.sh sdX; # where sdX represents the device (e.g., `sdc`) that you chose after examining `lsblk`
```
<!---
On `client0`, make sure `sda4` is the 500GB SSD (check with `lsblk`) and run `format-sda4.sh`. If `sda4` is not the 500GB SSD, replace the string 'sda4' in the `format-sda4.sh` script with the appropriate identifier.
```
sh format-sda4.sh ; # pass in username e.g. 'sh format-sda4.sh kat ;'
```
--->

8. On all nodes - Optional: Prepare appropriate local storage (large disk space) as needed (to store raw test data, dstat logs, etc.).  This should NOT be the same disk as used above for Ceph OSD storage.
```
sh format-sdaX.sh sdY; sh mount-sdaX.sh sdY; # where sdX is a DIFFERENT dev than the one used above by Ceph OSD storage.
```

<!---
On all nodes, reformat the 1TB HDD, which is `sdb` in the case of `c220g5` nodes.
```
sh format-sdb.sh ;  # pass in username e.g. 'sh format-sdb.sh kat ;'
```
--->

<!--- jeff notes (temp) on each machine:
git clone https://github.com/uccross/skyhook-ceph.git;
sudo apt-get update;
sudo apt-get -f install; to fix any broken packages
cd skyhook-ceph
sudo ./install_deps.sh
--->

9. On all nodes - Install some version of Ceph. Here's the line for installing from deb files saved in the shared dir. Change the path to something appropriate. This will take awhile--may want to use `tmux` (but would need to install it first).
```
apt-get update ; apt-get -f install ;  apt-get update; sudo dpkg -i /proj/skyhook-PG0/cephbits/kat_skyhook1227_ub14_g5/*.deb; sudo apt-get install -f -y; sudo dpkg -i /proj/skyhook-PG0/cephbits/kat_skyhook1227_ub14_g5/*.deb ;
```

10. On `client0` ONLY - Install ceph-deploy (VERSION `1.5.37`, `1.5.39`, or `2.0.0 (different zap syntax)`!!!!) on `client0` <u>only</u> and run initial setup commands.
```
sudo apt-get -f install ;
sudo apt-get install -y python-virtualenv ;
mkdir cluster ;
cd cluster ;
virtualenv env ;
env/bin/pip install ceph-deploy==1.5.37 ;  # or 1.5.39 or 1.5.39 or 2.0.0
env/bin/ceph-deploy new client0 ;
```
<!--- env/bin/ceph-deploy mon create-initial ;--->

11. On `client0` - Append the below to the local ceph.conf file.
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

12. On `client0`  - setup the monitor (the below assumes we are in the cluster dir)
``` 
env/bin/ceph-deploy mon create-initial ;
```

13. On `client0` - run the zap script on the osds listed in nodes.txt.
14. copy `nodes.txt` and `zap-sdX.sh` into `~/cluster`.
15. Remove 'client0' from `nodes.txt`. <b><u>really important!!</u></b>
16. Run the `zap-sdX.sh` script to reformat the appropriate Ceph OSD disks on all osd nodes. 
```
sh zap-sdX.sh sdX; # where sdX is the dev from earlier step for Ceph OSD storage, NOT the optional step.
```

14. More setup stuff.
```
env/bin/ceph-deploy admin client0 ;
sudo chmod a+r /etc/ceph/ceph.client.admin.keyring ;
ceph osd set noscrub ;
ceph osd set nodeep-scrub ;
```

15. Verify installation
```
ceph status
```

-------------------------------------------------------------------------------------------------------------------
# Deployment Notes
1. Examine the various profiles for the Skyhook project on `cloud.us`. <br>The instructions below should work for the `crossdb-[integer]osds` profiles.
2. Boot an instance with a chosen profile using the cloudlab interface.
3. On the `client0` node, copy the following files from `/proj/skyhook-PG0/projscripts/` :
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
cp /proj/skyhook-PG0/projscripts/cluster_setup_copy_ssh_keys.sh  . ;
cp /proj/skyhook-PG0/projscripts/zap-sdc.sh . ;
echo client0 >> nodes.txt ;
echo osd0 >> nodes.txt ;
```
4. Change the hostname and HOSTNAME on each machine in the cluster to match the expected value and convention. E.G. on a 1-OSD cluster:
```
kat@client0:~$ sudo hostname client0
kat@client0:~$ HOSTNAME="client0"
kat@client0:~$ hostname
client0
kat@client0:~$ echo $HOSTNAME
client0
kat@client0:~$ 
```
and
```
kat@osd0:~$ sudo hostname osd0
kat@osd0:~$ HOSTNAME="osd0"
kat@osd0:~$ hostname
osd0
kat@osd0:~$ echo $HOSTNAME
osd0
kat@osd0:~$ 
```
5. In the terminal local to your personal machine (used to ssh into cloudlab nodes), copy the PRIVATE key of your machine and paste the contents into an `~/.ssh/id_rsa file` on client0. This is for convenience. Alternatively generate your own ssh key on client0.
6. Then change the permissions of the id_rsa file and make sure you can ping client0 and all osds from client0:
```
chmod 0600 ~/.ssh/id_rsa 
ping client0
ping osd0
```
7. In the `~/nodes.txt` on `client0`, edit the file to contain only the labels for the machines supported in your cluster. For example, in a 1-OSD cluster, the file looks like:
```
kat@client0:~$ cat nodes.txt 
client0
osd0
kat@client0:~$ 
```
8. Run `~/cluster_copy_ssh_keys.sh` on `client0` to deal with ssh permissions between nodes in the cluster.
```
kat@client0:~$ sh cluster_setup_copy_ssh_keys.sh 
assumes there is a local file 'nodes.txt' with the correct node names of all machines:clientX through osdX
assumes this node has its ~/.ssh/id_rsa key present and permissions are 0600
will copy ssh keys and known host signatures to the following nodes in 10 seconds:
client0
osd0
# client0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
# client0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
# client0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
# osd0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
# osd0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
# osd0:22 SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.8
Warning: Permanently added the RSA host key for IP address '10.10.1.2' to the list of known hosts.
client0
id_rsa                                                                            100% 3243     3.2KB/s   00:00    
known_hosts                                                                       100% 1326     1.3KB/s   00:00    
Warning: Permanently added the RSA host key for IP address '10.10.1.1' to the list of known hosts.
osd0
id_rsa                                                                            100% 3243     3.2KB/s   00:00    
known_hosts                                                                       100% 1768     1.7KB/s   00:00    
kat@client0:~$ 
```
9. On client0, copy each of `/proj/skyhook-PG0/projscripts/format-sda4.sh` and `/proj/skyhook-PG0/projscripts/format-sdc.sh` to ~. On the osds, copy `/proj/skyhook-PG0/projscripts/format-sda4.sh` to ~. Format the ~500GB SSD (sda4) and ~1T HDD (sdc), which are `/dev/sda4` and `/dev/sdc`, respectively, in this case. Use the sdc space to untar the tpc data file(s) for experiments.
10. Log into each machine in the cluster and install the *.deb files. For instructions on generated deb files for a particular branch/commit of Skyhook, see [this page]( https://github.com/uccross/skyhook-ceph/wiki/Building-Deb-Files-for-Cloudlab-Installs-(updated-Spring-2019) ).
```
sudo su - ; # execute the deb install as root
apt-get update ; apt-get -f install ;apt-get update; dpkg -i /mnt/sda4/kat_skyhook1227_ub14_g5/*.deb; apt-get install -f -y; dpkg -i /mnt/sda4/kat_skyhook1227_ub14_g5/*.deb ;
```
11. Install and run `ceph-deploy` (VERSION 1.5.37!!!) on `client0` only:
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
12. On `client0`, copy `nodes.txt` and `zap-sdc.sh` into `~/cluster/`.
13. Edit `~/cluster/nodes.txt` to remove the `client0` label.
14. In `~/cluster`, run `sh zap-sdc.sh` to reformat the `/dev/sdc` disk for the OSD bits.
15. Set up permissions and stuff.
```
env/bin/ceph-deploy admin client0 ;
sudo chmod a+r /etc/ceph/ceph.client.admin.keyring ;
ceph osd set noscrub ;
ceph osd set nodeep-scrub ;
```
16. Use `ceph -s` to check and see if everything looks good.
```
kat@client0:~/cluster$ ceph status
    cluster d8b45fbc-0bc9-4d44-a312-0bbbcc7f0f4c
     health HEALTH_WARN
            noscrub,nodeep-scrub flag(s) set
     monmap e2: 1 mons at {client0=10.10.1.2:6789/0}
            election epoch 4, quorum 0 client0
        mgr active: client0 
     osdmap e23: 1 osds: 1 up, 1 in
            flags noscrub,nodeep-scrub
      pgmap v35: 164 pgs, 2 pools, 0 bytes data, 0 objects
            108 MB used, 441 GB / 441 GB avail
                 164 active+clean
kat@client0:~/cluster$  
```
17. On client0, clone the Skyhook repo into `~`, install dependencies, and build the relevant `progly/` driver(s).
```
kat@client0:~$ git clone https://github.com/uccross/skyhook-ceph.git
kat@client0:~$ cd skyhook-ceph
kat@client0:~$ ./install-deps.sh
kat@client0:~$ ./do_cmake.sh
kat@client0:~$ cd build
kat@client0:~$ make run-query
```
18. Check if `run-query` works. From `build/`:
```
rados mkpool tpchflatbuf ;
cp /proj/skyhook-PG0/kat_stuff/skyhookdb.testdb.lineitem.oid.* . ;
yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchflatbuf  skyhookdb.testdb.lineitem.oid.* ;
bin/rados df ; # should see tpchflatbuf pool with the 2 above objects
bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select "*" ;
# ^these should spit up lots of non-error-like strings to stdout
```

# Experiments Notes
//

# USEFUL COMMANDS
LIST FILESYSTEMS
`$ ceph fs ls`

SHOW CLUSTER STATUS
`$ ceph  -s`

SHOW CLUSTER HEALTH
`$ ceph health detail`

SUMMARIZE MONITOR STATUS
`$ ceph mon stat`

REPORT MONITOR STATUS
`$ ceph mon_status`

SHOW MDS STATUS
`$ ceph mds stat`

LIST ALL POOLS IN THE CLUSTER
`$ ceph osd lspools`

DELETE A POOL
`$ ceph osd pool delete tpchflatbuf --yes-i-really-really-mean-it`

GET POOL VALUES
```
$ ceph osd pool get tpchflatbuf size
$ ceph osd pool get tpchflatbuf min_size
$ ceph osd pool get tpchflatbuf pg_num
$ ceph osd pool get tpchflatbuf pgp_num
$ ceph osd pool get tpchflatbuf crush_rule
$ ceph osd pool get tpchflatbuf hit_set_type
$ ceph osd pool get tpchflatbuf hit_set_count
$ ceph osd pool get tpchflatbuf hit_set_period
$ ceph osd pool get tpchflatbuf hit_set_fpp
$ ceph osd pool get tpchflatbuf cache_target_dirty_ratio
$ ceph osd pool get tpchflatbuf cache_target_dirty_high_ratio
$ ceph osd pool get tpchflatbuf target_max_bytes
$ ceph osd pool get tpchflatbuf target_max_objects
$ ceph osd pool get tpchflatbuf cache_min_flush_age
$ ceph osd pool get tpchflatbuf cache_min_evict_age
$ ceph osd pool get tpchflatbuf fast_read
$ ceph osd pool get tpchflatbuf scrub_min_interval
$ ceph osd pool get tpchflatbuf scrub_max_interval
$ ceph osd pool get tpchflatbuf deep_scrub_interval
$ ceph osd pool get tpchflatbuf allow_ec_overwrites
$ ceph osd pool get tpchflatbuf recovery_priority
$ ceph osd pool get tpchflatbuf recovery_op_priority
```
CREATE A NEW FILESYSTEM
`$ ceph fs new cephfs_kat cephfs_metadata_a cephfs_data_a`