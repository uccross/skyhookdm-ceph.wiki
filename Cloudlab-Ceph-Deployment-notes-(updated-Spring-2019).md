# Deployment Notes
1. Examine the various profiles for the Skyhook project on `cloud.us`. <br>The instructions below should work for the `crossdb-[integer]osds` profiles.
2. Boot an instance with a chosen profile using the cloudlab interface.
3. On the `client0` node, copy the following files from `/proj/skyhook-PG0/projscripts/` :
```
cluster_setup_copy_ssh_keys.sh  
cluster_setup_mount_sda4.sh  
cluster_setup_install_ceph.sh   
nodes.txt      
zap-sdc.sh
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
9. On each machine, copy each of `/proj/skyhook-PG0/projscripts/format-sda4.sh` and `/proj/skyhook-PG0/projscripts/format-sdc.sh` to ~ and format the ~1T SSD and the ~500GB HDD, which are `/dev/sda4` and `/dev/sdc`, respectively, in this case. Use the sda4 space to untar the tpc data file(s) for experiments. Use the `sdc` space to host OSD bits on the osd nodes. Note formatting `sdc` on the client and `sda4` on the osds are accordingly optional.
```
kat@client0:~$ sh format-sda4.sh 
mke2fs 1.42.13 (17-May-2015)
Creating filesystem with 287260184 4k blocks and 71819264 inodes
Filesystem UUID: 024156d8-84f9-42bf-b3ad-2e08bb637609
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000, 214990848

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done     

client0
Filesystem                              Size  Used Avail Use% Mounted on
udev                                     79G     0   79G   0% /dev
tmpfs                                    16G  9.3M   16G   1% /run
/dev/sda1                                16G  2.1G   13G  14% /
tmpfs                                    79G     0   79G   0% /dev/shm
tmpfs                                   5.0M     0  5.0M   0% /run/lock
tmpfs                                    79G     0   79G   0% /sys/fs/cgroup
ops.wisc.cloudlab.us:/proj/skyhook-PG0  100G   69G   32G  69% /proj/skyhook-PG0
ops.wisc.cloudlab.us:/share              50G  2.0G   49G   4% /share
tmpfs                                    16G     0   16G   0% /run/user/20001
/dev/sdc                                440G   71M  418G   1% /mnt/sdc
/dev/sda4                               1.1T   71M  1.0T   1% /mnt/sda4
done
kat@client0:~$
kat@client0:~$ sh format-sdc.sh 
mke2fs 1.42.13 (17-May-2015)
Discarding device blocks: done                            
Creating filesystem with 117212886 4k blocks and 29310976 inodes
Filesystem UUID: e865eda4-ce8c-4c9d-8eef-0f0bdf761011
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done     

client0
Filesystem                              Size  Used Avail Use% Mounted on
udev                                     79G     0   79G   0% /dev
tmpfs                                    16G  9.3M   16G   1% /run
/dev/sda1                                16G  2.1G   13G  14% /
tmpfs                                    79G     0   79G   0% /dev/shm
tmpfs                                   5.0M     0  5.0M   0% /run/lock
tmpfs                                    79G     0   79G   0% /sys/fs/cgroup
ops.wisc.cloudlab.us:/proj/skyhook-PG0  100G   69G   32G  69% /proj/skyhook-PG0
ops.wisc.cloudlab.us:/share              50G  2.0G   49G   4% /share
tmpfs                                    16G     0   16G   0% /run/user/20001
/dev/sdc                                440G   71M  418G   1% /mnt/sdc
done
kat@client0:~$
```
```
kat@osd0:~$ sh format-sda4.sh 
mke2fs 1.42.13 (17-May-2015)
Creating filesystem with 287260184 4k blocks and 71819264 inodes
Filesystem UUID: bda4db55-7891-4e6d-bfb2-fcc69b345f24
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000, 214990848

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done     

osd0
Filesystem                              Size  Used Avail Use% Mounted on
udev                                     79G     0   79G   0% /dev
tmpfs                                    16G  9.3M   16G   1% /run
/dev/sda1                                16G  2.1G   13G  14% /
tmpfs                                    79G     0   79G   0% /dev/shm
tmpfs                                   5.0M     0  5.0M   0% /run/lock
tmpfs                                    79G     0   79G   0% /sys/fs/cgroup
ops.wisc.cloudlab.us:/share              50G  2.0G   49G   4% /share
ops.wisc.cloudlab.us:/proj/skyhook-PG0  100G   69G   32G  69% /proj/skyhook-PG0
tmpfs                                    16G     0   16G   0% /run/user/20001
/dev/sda4                               1.1T   71M  1.0T   1% /mnt/sda4
done
kat@osd0:~$ sh format-sdc.sh 
mke2fs 1.42.13 (17-May-2015)
Discarding device blocks: done                            
Creating filesystem with 117212886 4k blocks and 29310976 inodes
Filesystem UUID: 511ee044-fe18-4cb4-be29-a3041ffa5f72
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done     

osd0
Filesystem                              Size  Used Avail Use% Mounted on
udev                                     79G     0   79G   0% /dev
tmpfs                                    16G  9.3M   16G   1% /run
/dev/sda1                                16G  2.1G   13G  14% /
tmpfs                                    79G     0   79G   0% /dev/shm
tmpfs                                   5.0M     0  5.0M   0% /run/lock
tmpfs                                    79G     0   79G   0% /sys/fs/cgroup
ops.wisc.cloudlab.us:/share              50G  2.0G   49G   4% /share
ops.wisc.cloudlab.us:/proj/skyhook-PG0  100G   69G   32G  69% /proj/skyhook-PG0
tmpfs                                    16G     0   16G   0% /run/user/20001
/dev/sda4                               1.1T   71M  1.0T   1% /mnt/sda4
/dev/sdc                                440G   71M  418G   1% /mnt/sdc
done
kat@osd0:~$ 
```
10. Build the *.deb files for your skyhook-ceph branch. Make sure all the dependencies are installed/up-to-date first. Do this in a `tmux` session or something 'cause this is gonna take awhile.
```
minion@rackform4:~/projects/skyhookdb-ceph$ sudo apt-get install debhelper
minion@rackform4:~/projects/skyhookdb-ceph$ sudo apt-get install autotools-dev autoconf automake cdbs gcc g++ git libboost-dev libedit-dev libssl-dev libtool libfcgi libfcgi-dev libfuse-dev linux-kernel-headers libcrypto++-dev libcrypto++ libexpat1-dev
minion@rackform4:~/projects/skyhookdb-ceph$ sudo dpkg-buildpackage -uc -us -b -j4
```
11. scp the directory to the shared directory on cloudlab. Tarring is recommended.
12. Log into each machine in the cluster and install the *.deb files:
```
sudo apt-get update; sudo dpkg -i /proj/skyhook-PG0/kat_stuff/kat-cephbits/*.deb; sudo apt-get install -f -y; sudo dpkg -i /proj/skyhook-PG0/kat_stuff/kat-cephbits/*.deb
```
13. Install and run `ceph-deploy` (VERSION 1.5.37!!!) on `client0` only:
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
14. On `client0`, copy `nodes.txt` and `zap-sdc.sh` into `~/cluster/`.
15. Edit `~/cluster/nodes.txt` to remove the `client0` label.
16. Run `sh zap-sdc.sh` to reformat the `/dev/sdc` disk for the OSD bits.
```
// zap-sdc.sh output
```
17. Use `ceph -s` to check and see if everything looks good.
```
// ceph -s output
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