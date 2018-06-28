# SkyhookDB Architecture

SkyhookDB's architecture includes 3 layers: 
1. Database application layer (PostgreSQL)
1. External table interface layer (Postgres foreign data wrapper)
1. Storage layer (Ceph with programmable storage functions)


***
## SkyhookDB design

SkyhookDB's design is based on partitioning database table data and storing each partition into a Ceph object and the partition's metadata stored in the local RocksDB instance on the Ceph server that stores the object.  The diagram below indicates data partitioning and placement.  Replication is transparently provided by Ceph and not shown here.

![skyhookdb-design](https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdb-design.png)


***
## SkyhookDB development

SkyhookDB's development is based on 
* PostgreSQL's mature external table interface ("foreign data wrapper") which enables read/write and limited pushdown processing to the external source.
* Ceph's extensible object classes ("cls") interface which enables developers to write custom extensions to Ceph's object methods. 

![skyhookdb-development](https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdb-development.png)

![skyhookdb-development](https://users.soe.ucsc.edu/~jlefevre/skyhookdb/skyhookdb-development.png)

