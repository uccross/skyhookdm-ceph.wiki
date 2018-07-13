# Flatbuffers experiments for SkyhookDB data layout within Ceph objects.  

More information about flatbuffers can be found [here](https://google.github.io/flatbuffers/). 

The current layout is a ROOT_TABLE flatbuffer, which contains a sequence of ROW_TABLE flatbuffers, each of which has a single flexbuffer containing row of data. The following diagram describes this data layout, a single Skyhookdb Ceph object may contain a sequence of these ROOT_TABLE flatbuffers:

![data-layout](https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37042046_10155571352816629_3022023501537083392_o.jpg?_nc_cat=0&oh=01762946af5e63009619af4b048ead80&oe=5BCE3947)
