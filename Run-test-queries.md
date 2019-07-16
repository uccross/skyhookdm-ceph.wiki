Directions to start a virtual cluster, add small test data, and run several test queries via CLI: select, project, aggregate, build/use index. First create a storage pool within your cluster and add some test data (2 objects with Skyhook flatbuf layout).


***

CREATE POOL for FLATBUF

`cd build;`

`bin/rados mkpool tpchflatbuf;`

***

GET TEST DATA.  Each object contains 10 rows, and is formatted as Skyhook flatbuffer_V2

<!---
`for i in {1,6}; do
    rm -rf skyhookdb.testdb.lineitem.oid.$i;
    wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhookdb.testdb.lineitem.oid.$i;
done;`
--->

`for i in {0..1}; do 
    rm -rf skyhook.test2objs.flatbufv2.lineitem.$i;
    wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/skyhook.test2objs.flatbufv2.lineitem.$i;
done;
`
***

STORE TEST DATA into Ceph objects. Setting the PATH variable is only needed when using a virtual dev cluster from the current build dir.

<!---
`yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchflatbuf skyhookdb.testdb.lineitem.oid.*;
--->
`yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchflatbuf skyhook.test2objs.flatbufv2.lineitem.*;`

***

VERIFY DATA OBJECTS LOADED, should see tpchflatbuf pool with 2 objects stored.

`bin/rados df; `

***
EXECUTE EXAMPLE QUERIES. "CLS" execution indicates partial query processing to be done by each Ceph storage server (using Ceph's object class mechanism) before returning data to client, else client retrieves all object data from storage servers and processes queries entirely.  Examples use TPC-H LINEITEM table.  OPTIONAL FLAGS:

`--quiet` suppress rows output to screen, only summary counts are reported

`--use-cls` partial execution on the storage servers using Skyhook object classes

***

SELECT/PROJECT QUERIES.

* * *
`# SELECT * FROM lineitem;`
`# expected=20/20;  (select=all,  project=all, i.e., fastpath) select default;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --quiet;`
* * *
`# SELECT * FROM lineitem;`
`# expected=20/20;  (select=all,  project=all, i.e., fastpath);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "*"  --quiet;`
* * *
`# SELECT * FROM lineitem WHERE orderkey<=5 AND linenumber>4;`
`# expected=4/20; (select=2 int cols,  project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,leq,5;linenumber,gt,4"  --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem;`
`# expected=20/20; (select=none,  project=5 cols int, string, char, float);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT linenumber,returnflag FROM lineitem;`
`# expected=20/20; (select=none,  project=2 cols);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "linenumber,returnflag" --quiet;`
* * *
`# SELECT linenumber FROM lineitem;`
`# expected=20/20; (select=none,  project=1 col);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "linenumber" --quiet;`
* * *
`# SELECT returnflag FROM lineitem;`
`# expected=20/20; (select=none,  project=1 col)  -- full dataset;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<3;`
`# expected=7/20;  (select=int, project=5 cols) -- remainder of dataset from above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,3"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey>=3;`
`# expected=13/20; (select=int, project=5 cols)   -- less of dataset from above;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,geq,3"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<2;`
`# expected=6/20; (select=int, project=5 cols) -- less of dataset from above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,2"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<=1;`
`# expected=6/20; (select=int, project=5 cols) -- same of dataset from above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,leq,1"   --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey=1;`
`# expected=6/20; (select=int, project=5 cols) -- same of dataset from above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,eq,1"   --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;`
* * *
`# SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<1;`
`# expected=0/20, (select=int, project=5 cols) -- less of dataset from above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,1"    --project-cols "orderkey,tax,comment,linenumber,returnflag"  --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %bold%;`
`# expected=1/20;  (select=string regex, project=all)  --single row match regex;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,bold"  --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %bld%;`
`# expected=0/20;  (select=string regex, project=all) -- no row match regex, modification of above query;`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,bld" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %[o|u]%;`
`# expected=18/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %[o|u]s%;`
`# expected=8/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]s" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %[o|u]x%;`
`# expected=3/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]x" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %[o]%;`
`# expected=13/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o]" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %[u]x%;`
`# expected=14/20;   (select=string regex, project=all)`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[u]" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %u%;`
`# expected=14/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,u" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE comment  LIKE %.+%;`
`# expected=20/20;   (select=string regex, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,.+" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate BEFORE 1992-04-27;`
`# expected=0/20;   (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,before,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate = 1992-04-27;`
`# expected=1/20;   (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,eq,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate AFTER 1992-04-27;`
`# expected=19/20;   (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,after,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate < 1992-04-27;`
`# expected=0/20;   (select=date range, project=all)`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,lt,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate <= 1992-04-27;`
`# expected=1/20;   (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,leq,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate > 1992-04-27;`
`# expected=19/20;   (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,gt,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate != 1992-04-27;`
`# expected=19/20;  (select=date range, project=all);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,ne,1992-04-27" --quiet;`
* * *
`# SELECT * FROM lineitem WHERE shipdate >= 1992-04-27;`
`# expected=20/20; (select=date range, project=all);`
 * `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,geq,1992-04-27" --quiet;`
* * *
`# SELECT linenumber, shipdate FROM lineitem WHERE shipdate >= 1992-04-27;`
`# expected=19/20;  (select=date range, project=2 cols, int and date);`
* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,ne,1992-04-27" --project-cols "linenumber,shipdate" --quiet;`
* * *



BASIC AGGREGATION QUERIES.  Supports min/max/sum/count with multiple predicates

QUERY: `SELECT SUM(tax) FROM T WHERE orderkey>=5`:  returns 1 result row from each object, containing the local sum (note:sum starting from 0 as noted below)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;tax,sum,0;" --table-name "lineitem" `


***

[INDEX CREATION](#index-creation). Regular (primary/secondary) indexes may have up to 4 integer cols, may be unique cols or not (primary key cols in lineitem table=linenumber,orderkey).  RID indexes do not require col names, simply specify `_RID_INDEX_` for cols arg. TXT indexes are single column of type string/varchar, and may optionally specify delims and stopwords.  NOTE: `--use-cls` flag is necessary to create object-local indexes on each storage server.

CREATE INDEX on RIDs (unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols _RID_INDEX_ --use-cls `

CREATE INDEX on linenumber (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber --use-cls`

CREATE INDEX on linenumber,orderkey (unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber,orderkey --use-cls`

CREATE INDEX on orderkey,linenumber (unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,linenumber --use-cls`

CREATE INDEX on orderkey,partkey,suppkey,linenumber (unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,partkey,suppkey,linenumber --use-cls`

CREATE INDEX on orderkey,partkey,suppkey (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,partkey,suppkey --use-cls`

CREATE TXT INDEX on comment (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --use-cls`

CREATE TXT INDEX on comment, ignore stopwords (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --use-cls`

CREATE TXT INDEX on comment, ignore stopwords, use char 'i' as text delim  (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --index-delims "i" --use-cls`

CREATE TXT INDEX on comment, ignore stopwords, use chars 'aeiou' as text delim  (non-unique)

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --index-delims "aeiou" --use-cls`

***

VIEW the keys/vals in omap (RocksDB).  (to see keys on both test objects, use obj.0 or obj.1)

* `bin/rados -p tpchflatbuf listomapkeys obj.0 `

* `bin/rados -p tpchflatbuf listomapvals obj.0`


VIEW each osd's log for cls messages (if compiled with debug code).  NOTE: Use osd.0, 1, or 2 since there are 3 osds in a virtual test cluster.

* `grep "<cls>" ./out/osd.0.log`

***

[INDEX QUERIES](#index-queries).  If index exists, will first pushdown index preds to index, then apply selection preds to rows returned by index.

QUERY: `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=1 AND orderkey=71`: x/20 rows, omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000001-00000000000000000071`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,1;orderkey,eq,71" --use-cls --project-cols "linenumber,orderkey,extendedprice"`

QUERY: `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=0 AND orderkey=71`: x/20 rows, omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000000-00000000000000000071`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,0;orderkey,eq,71" --use-cls`

QUERY: `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=3 AND orderkey=67`: x/20 rows, omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000003-00000000000000000067`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,3;orderkey,eq,67" --use-cls`

QUERY: `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=6 AND orderkey=67`: x/20 rows, omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67"  --use-cls`


QUERY: `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=6 AND orderkey=67 AND tax>=0.05`: x/20 rows (x/20 rows match the tax predicate), omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67" --select-preds "tax,leq,0.05" --use-cls`

QUERY: TEST ASSERT `SELECT linenumber,orderkey,extendedprice FROM T WHERE linenumber=6 AND orderkey>=67`: EXPECT ASSERT ERR SkyIndexUnsupportedOpType due to >= since only equality preds currently supported.

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,geq,67" --use-cls`

QUERY: TEST SELECT PREDS post INDEX `SELECT linenumber,orderkey,extendedprice FROM T WHERE (linenumber=6 AND orderkey=67) AND linenumber>3`: x/20 rows, omap key search on `IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067`

* `bin/run-query --num-objs 2 --pool tpchflatbuf --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67"  --select-preds "linenumber,gt,3" --use-cls`
***



<!---

for i in `seq 0 9`; do
    rm -rf obj000000$i.bin;
    wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/obj000000$i.bin;
    ##scp jp@skyhook1:/mnt/storage1/tpchdata/nrows1Mnobjs10/obj000000$i.bin .
done;

bin/rados mkpool tpch
# STORE THE DATA
yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpch  obj*.bin

# TEST QUERY B - NO CLS (returns all rows to client)
# selectivity=1%
# expect "total result row count: 10172 / 1000000; nrows_processed=1000000"
#bin/run-query --num-objs 10 --pool tpch --wthreads 10 --qdepth 10 --quiet --extended-price 91400.0 --query b
bin/run-query --num-objs 10 --pool tpch --wthreads 1 --qdepth 10 --quiet --extended-price 91400.0 --query b
bin/run-query --num-objs 10 --pool tpch --wthreads 1 --qdepth 10 --quiet --extended-price 91400.0 --query b --use-cls

# TEST QUERY B - NO CLS (returns all rows to client)
# selectivity=100%
# expect "total result row count: 1000000 / 1000000; nrows_processed=1000000"
bin/run-query --num-objs 10 --pool tpch --wthreads 10 --qdepth 10 --quiet --extended-price 1.0 --query b
bin/run-query --num-objs 10 --pool tpch --wthreads 10 --qdepth 10 --quiet --extended-price 1.0 --query b --use-cls
--->
