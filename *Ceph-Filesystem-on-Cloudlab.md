1. Spin up an instance on CloudLab. This example uses a 2-node `client0`-`osd0` configuration.
2. Become root on all nodes immediately `sudo su -`
3. Change hostname to avoid networking confusion.
```
root@client0:~# hostname client0
root@client0:~# HOSTNAME=client0
root@client0:~# 
```
```
root@osd0:~# hostname osd0
root@osd0:~# HOSTNAME=osd0
root@osd0:~# 
```
4. On `client0`, copy these files from the shared and get a `nodes.txt` file with the node labels in a list.
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
cp /proj/skyhook-PG0/projscripts/cluster_setup_copy_ssh_keys.sh  . ;
cp /proj/skyhook-PG0/projscripts/zap-sdc.sh . ;
echo client0 >> nodes.txt ;
echo osd0 >> nodes.txt ;
```
5. On each osd, copy only the format scripts. 
```
cp /proj/skyhook-PG0/projscripts/format-sd* . ;
```
6. On `client0`, configure the cluster ssh.
```root@client0:~# sh cluster_setup_copy_ssh_keys.sh 
assumes there is a local file 'nodes.txt' with the correct node names of all machines:clientX through osdX
assumes this node has its ~/.ssh/id_rsa key present and permissions are 0600
will copy ssh keys and known host signatures to the following nodes in 10 seconds:
client0
osd0
# client0 SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
# client0 SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
no hostkey alg
# osd0 SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
# osd0 SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
no hostkey alg
Warning: Permanently added the RSA host key for IP address '10.10.1.2' to the list of known hosts.
client0
id_rsa                                                                            100% 3247     3.2KB/s   00:00    
known_hosts                                                                       100% 1326     1.3KB/s   00:00    
Warning: Permanently added the RSA host key for IP address '10.10.1.1' to the list of known hosts.
osd0
id_rsa                                                                            100% 3247     3.2KB/s   00:00    
known_hosts                                                                       100% 1768     1.7KB/s   00:00    
root@client0:~# 
```
7. On all nodes, make sure `sda4` is the 500GB SSD (check with `lsblk`) and run `format-sda4.sh`. If `sda4` is not the 500GB SSD, replace the string 'sda4' in the `format-sda4.sh` script with the appropriate identifier.
```
root@client0:~# sh format-sda4.sh 
mke2fs 1.42.9 (4-Feb-2014)
Discarding device blocks: done                            
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
Stride=0 blocks, Stripe width=0 blocks
27869184 inodes, 111444824 blocks
5572241 blocks (5.00%) reserved for the super user
First data block=0
Maximum filesystem blocks=4294967296
3402 block groups
32768 blocks per group, 32768 fragments per group
8192 inodes per group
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
/dev/sda1                                16G  1.8G   14G  13% /
none                                    4.0K     0  4.0K   0% /sys/fs/cgroup
udev                                     94G  4.0K   94G   1% /dev
tmpfs                                    19G  1.4M   19G   1% /run
none                                    5.0M     0  5.0M   0% /run/lock
none                                     94G     0   94G   0% /run/shm
none                                    100M     0  100M   0% /run/user
ops.wisc.cloudlab.us:/proj/skyhook-PG0  100G   97G  3.9G  97% /proj/skyhook-PG0
ops.wisc.cloudlab.us:/share              50G  2.0G   49G   4% /share
/dev/sda4                               419G   71M  397G   1% /mnt/sda4
done
root@client0:~# lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 447.1G  0 disk 
├─sda1   8:1    0    16G  0 part /
├─sda2   8:2    0     3G  0 part 
├─sda3   8:3    0     3G  0 part [SWAP]
└─sda4   8:4    0 425.1G  0 part /mnt/sda4
sdb      8:16   0   1.1T  0 disk 
root@client0:~# 
```
8. On `client0`, also reformat the 1TB HDD, which is `sdb` in the case of `c220g5` nodes. Use the `format-sdc.sh` script to drive the reformatting process, but replace the `sdc` string in the script with the appropriate identifier for the 1TB hard disk for your nodes.
9. 