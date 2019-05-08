1. Examine the various profiles for the Skyhook project on `cloud.us`. <br>The instructions below should work for the `crossdb-[integer]osds` profiles.
2. Boot an instance with a chosen profile using the cloudlab interface.
3. On the `client0` node, copy the following files from `/proj/skyhook-PG0/projscripts/` :
```
cluster_setup_copy_ssh_keys.sh  
cluster_setup_mount_sda4.sh  
format-sdc.sh  
cluster_setup_install_ceph.sh   
format-sda4.sh               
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