# Flatbuffers experiments for SkyhookDB data layout within Ceph objects.  

More information about flatbuffers can be found [here](https://google.github.io/flatbuffers/). 

The current layout is a ROOT_TABLE flatbuffer, which contains a sequence of ROW_TABLE flatbuffers, each of which has a single flexbuffer containing row of data. The following diagram describes this data layout, a single Skyhookdb Ceph object may contain a sequence of these ROOT_TABLE flatbuffers:

![data-layout](https://scontent-sjc3-1.xx.fbcdn.net/v/t1.0-9/37098452_10155571355966629_1909235412589608960_o.jpg?_nc_cat=0&oh=7bb4fecd0b77af2c192b858507ec028c&oe=5BE95E2C)
