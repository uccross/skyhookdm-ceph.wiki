# Flatbuffers experiments for SkyhookDB data layout within Ceph objects.  

More information about flatbuffers can be found [here](https://google.github.io/flatbuffers/). 

The current layout is a ROOT_TABLE flatbuffer, which contains a sequence of ROW_TABLE flatbuffers, each of which has a single flexbuffer containing row of data. The following diagram describes this data layout, a single Skyhookdb Ceph object may contain a sequence of these ROOT_TABLE flatbuffers:

![data-layout-object](https://users.soe.ucsc.edu/~jlefevre/skyhookdb/fb_structure_skyhookdb2.png)
