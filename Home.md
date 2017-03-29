## nodes

* client0 c220g1-031101 c220g1 ssh -p 22 nwatkins@c220g1-031101.wisc.cloudlab.us
* osd0 c220g1-031116 c220g1 ssh -p 22 nwatkins@c220g1-031116.wisc.cloudlab.us

## install ceph and ceph-deploy

on all nodes install ceph

```bash
sudo dpkg -i /proj/skyhook-PG0/cephbits/*.deb; sudo apt-get install -f -y; \
sudo dpkg -i /proj/skyhook-PG0/cephbits/*.deb
```

install ceph-deploy on a coordination node:

* install password-less sudo to all nodes (including the coordination node if it will also run a ceph daemon) from the coordination node.

```bash
sudo apt-get install -y python-virtualenv
mkdir cluster
cd cluster
virtualenv env
env/bin/pip install ceph-deploy
```

# setup ceph

```bash
env/bin/ceph-deploy new client0
```

edit ceph.conf to add

```
osd pool default size = 1
osd pool default min size = 1
osd crush chooseleaf type = 0
osd pool default pg num = 128
osd pool default pgp num = 128

mon_allow_pool_delete = true
osd_class_load_list = *
osd_class_default_list = *
```