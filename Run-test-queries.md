Directions to start a virtual cluster, add small test data, and run several test queries via CLI: select, project, aggregate, build/use index. 


***
Start virtual Ceph cluster for testing/development if needed:

`cd build`

`../src/stop.sh;`

`make vstart;`

`../src/stop.sh;`

`../src/vstart.sh -d -n -x;`

***
Create a storage pool within your cluster and add some test data (2 objects with Skyhook flatbuf layout).

CREATE POOL for FLATBUF

`bin/rados mkpool tpchflatbuf`

Get test data.  NOTE: oid1 contains 5 rows and oid 6 contains 9 rows.

`wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhookdb.testdb.lineitem.oid.1`

`wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhookdb.testdb.lineitem.oid.6`

Store test data into Ceph objects. Setting the path is only needed when using a virtual dev cluster from the current build dir.

`yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchflatbuf skyhookdb.testdb.lineitem.oid.*`

CHECK DATA OBJECTS, should see tpchflatbuf pool with 2 objects stored.

`bin/rados df `

***
Run some queries, with and without CLS execution (CLS=partial query processing done by each Ceph storage server, else client retrieves all object data from storage servers and processes queries entirely).  NOTE: Use --quiet flag to suppress rows output to screen, only summary counts are reported.  Examples use TPC-H LINEITEM table.

SELECT 14/14 rows (all rows via select *, via fastpath), project all cols.

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select "*" --table-name "lineitem"`

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select "*" --table-name "lineitem" --use-cls`

SELECT 0/14 rows

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,lt,5;linenumber,gt,5;tax,gt,1.01;comment,like,hello|hallo;" --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,lt,5;linenumber,gt,5;tax,gt,1.01;comment,like,hello|hallo;" --table-name "lineitem" --use-cls`

SELECT 3/14 rows, PROJECT 5 cols.

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;comment,like,[e|s|y]ly;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;comment,like,[e|s|y]ly;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" --use-cls`

SELECT 12/14 rows, PROJECT 5 cols.

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" --use-cls`

***

COMPUTE AGGREGATE: sum

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;linenumber,sum,0;" --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;linenumber,sum,0;" --table-name "lineitem" --use-cls`

***

CREATE INDEXES, first on RIDs then on (linenumber,orderkey).  Indexes can current have up to 4 integer cols, BUT must contain all primary key cols (here=linenumber,orderkey).  NOTE: RID index does not require col names, simply use `_RID_INDEX_` for cols arg.

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols _RID_INDEX_ --use-cls `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber,orderkey --use-cls`

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,linenumber --use-cls`

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,partkey,suppkey,linenumber --use-cls`




***

View keys/vals in omap (rocksdb).

`bin/rados -p tpchflatbuf listomapkeys obj.0 `

`bin/rados -p tpchflatbuf listomapkeys obj.1 `

`bin/rados -p tpchflatbuf listomapvals obj.0`

`bin/rados -p tpchflatbuf listomapvals obj.1`
***

View osd logs for cls messages

`grep "<cls>" ./out/osd.0.log`

`grep "<cls>" ./out/osd.1.log`