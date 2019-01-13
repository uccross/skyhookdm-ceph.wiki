Directions to clone and build and run several test queries: select, project, aggregate, build/use index. Tested on clean install of 64-bit Ubuntu 14.04 with cmake added (current versions: gcc 4.8.4 and cmake 2.8.12.2).  NOTE: requires at least 30GB disk space to build, takes about 25 minutes on recent 12 core machine.

`sudo apt-get update; sudo apt-get install cmake`

`git clone https://github.com/uccross/skyhook-ceph.git`

`cd skyhook-ceph`

`git branch -a`

`git checkout skyhook-luminous`

`# verify branch`

`git branch -a`

`git submodule update --init --recursive`

`sudo ./install-deps.sh;`

`./do_cmake.sh;`

`cd build;`

`# BUILD ceph with skyhook methods`

`cd build;`

`# to compile tabular changes only`

`make cls_tabular;`

`make;    # NOTE: add -jN to compile with N cores`

`../src/stop.sh;`

`make vstart;`

`../src/stop.sh;`

`../src/vstart.sh -d -n -x;`

***


`# CREATE POOL for FLATBUF `

`bin/rados mkpool tpchflatbuf`

`# GET AND STORE THE Flatbuf DATA into Ceph objects`

`# NOTE: oid1 contains 5 rows and oid 6 contains 9 rows`

`wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhookdb.testdb.lineitem.oid.1`

`wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhookdb.testdb.lineitem.oid.6`

`yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchflatbuf skyhookdb.testdb.lineitem.oid.*`

`# CHECK DATA OBJECTS, should see tpchflatbuf pool with 2 objects stored`

`bin/rados df `

***

`# TEST QUERY "FLATBUF" without and with CLS`

`# SELECT 14/14 rows (select *, via fastpath)`

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select "*" --table-name "lineitem"`

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select "*" --table-name "lineitem" --use-cls`

`# SELECT 0/14 rows `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,lt,5;linenumber,gt,5;tax,gt,1.01;comment,like,hello|hallo;" --project-cols orderkey,linenumber,tax,comment --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,lt,5;linenumber,gt,5;tax,gt,1.01;comment,like,hello|hallo;" --project-cols orderkey,linenumber,tax,comment --table-name "lineitem" --use-cls`

`# SELECT 3/14 rows `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;comment,like,[e|s|y]ly;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;comment,like,[e|s|y]ly;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" --use-cls`

`# SELECT 12/14 rows `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" --use-cls`

***

`# COMPUTE AGG: sum `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;linenumber,sum,0;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;linenumber,sum,0;" --project-cols orderkey,linenumber,tax,comment,returnflag --table-name "lineitem" --quiet --use-cls`

***

`# Create indexes, first on RID then on (linenumber,orderkey) `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols _RID_INDEX_ --use-cls `

`bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber,orderkey --use-cls`

***

`# view keys/vals in rocksdb `

`bin/rados -p tpchflatbuf listomapkeys obj.0 `

`bin/rados -p tpchflatbuf listomapvals obj.0`

***

`# view osd logs for cls messages`

`grep "<cls>" ./out/osd.0.log`