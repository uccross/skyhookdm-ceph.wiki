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
7. Format the 500GB SSD drive. This is important because ceph forks are ~30GB in size and therefore cannot fit on the default partition on CloudLab nodes. The sd* label will be different, depending upon your CloudLab node hardware. For the `c220g5` nodes in this example, the SSD is on `/dev/sda4`. <br>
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