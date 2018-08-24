Run the development container with:

```bash
docker run -dit --entrypoint=/bin/bash -v $PWD/skyhookdb-ceph:/ceph -v $PWD/data:/data cephbuilder/ceph:kraken
```