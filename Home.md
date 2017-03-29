## nodes

* client0 c220g1-031101 c220g1 ssh -p 22 nwatkins@c220g1-031101.wisc.cloudlab.us
* osd0 c220g1-031116 c220g1 ssh -p 22 nwatkins@c220g1-031116.wisc.cloudlab.us

## install ceph

on both nodes

```bash
sudo dpkg -i /proj/skyhook-PG0/cephbits/*.deb; sudo apt-get install -f -y; \
sudo dpkg -i /proj/skyhook-PG0/cephbits/*.deb
```