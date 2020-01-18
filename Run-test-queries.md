***
Be sure you have started a real or virtual Ceph cluster as per the [Build](https://github.com/uccross/skyhookdm-ceph/wiki/Build#stop-and-restart-a-virtual-cluster-for-dev-testing) page.  


***

CREATE STORAGE POOL for the test data
The below commands assume you have built SkyhookDM and are in the build dir.  For a non-virtual cluster, you can remove the `bin/` prefix.
```shell
bin/rados mkpool tpchdata;  # here we will use poolname=tpchdata for all of the below test queries.
# Alternativey, if that fails use this command:
bin/ceph osd pool create tpchdata 128 128 replicated; # +/- 256 placement groups works well with 1--8 OSDs in practice.  You should use a power of 2.
```

***

GET TEST DATA.  Each object contains 10 rows, and is formatted as per type indicated, where type is one of [SkyFormatType](https://github.com/uccross/skyhook-ceph/blob/skyhook-luminous/src/cls/tabular/cls_tabular.h#L52). There are 2 test data objects for each supported data format. 

```bash
# choose one object format type
OBJ_TYPE=SFT_JSON;
OBJ_TYPE=SFT_ARROW;
OBJ_TYPE=SFT_FLATBUF_FLEX_ROW; 

# get the sample data
OBJ_BASE_NAME=skyhook.${OBJ_TYPE}.lineitem;
for i in {0..1}; do 
    rm -rf ${OBJ_BASE_NAME}.$i;   # remove the old test objects
    wget https://users.soe.ucsc.edu/~jlefevre/skyhookdb/testdata/${OBJ_BASE_NAME}.$i;
done;

```
***

STORE TEST DATA into Ceph objects. Setting the PATH variable is only needed when using a virtual dev cluster from the current build dir.

<!---
`yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchdata skyhookdb.testdb.lineitem.oid.*;`
--->

```bash
yes | PATH=$PATH:bin ../src/progly/rados-store-glob.sh tpchdata ${OBJ_BASE_NAME}.*;
```
***

VERIFY DATA OBJECTS LOADED, should see tpchdata pool with 2 objects stored.
```bash
bin/rados df; 
```

***
EXECUTE EXAMPLE QUERIES. "CLS" execution indicates partial query processing to be done by each Ceph storage server (using Ceph's object class mechanism) before returning data to client, else client retrieves all object data from storage servers and processes queries entirely.  Examples use TPC-H LINEITEM table.  OPTIONAL FLAGS:

`--quiet` suppress rows output to screen, only summary counts are reported

`--use-cls` partial execution on the storage servers using Skyhook object classes

***

SELECT/PROJECT QUERIES.

* * *
```sql
SELECT * FROM lineitem;
-- expected=20/20;  (select=all,  project=all, i.e., fastpath) select default;`
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem;
--expected=20/20;  (select=all,  project=all, i.e., fastpath);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "*"  --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE orderkey<=5 AND linenumber>4;
-- expected=4/20; (select=2 int cols,  project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,leq,5;linenumber,gt,4"  --quiet;
```
* * *
```sql 
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem;
-- expected=20/20; (select=none,  project=5 cols int, string, char, float);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql
SELECT linenumber,returnflag FROM lineitem;
-- expected=20/20; (select=none,  project=2 cols);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --project-cols "linenumber,returnflag" --quiet;
```
* * *
```sql
SELECT linenumber FROM lineitem;
-- expected=20/20; (select=none,  project=1 col);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "linenumber" --quiet;
``` 
* * *
```sql
SELECT returnflag FROM lineitem;
-- expected=20/20; (select=none,  project=1 col)  -- full dataset; 
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --project-cols "returnflag" --quiet;
```
* * *
```sql
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<3;
-- expected=7/20;  (select=int, project=5 cols) -- remainder of dataset from above query;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,3"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey>=3;
-- expected=13/20; (select=int, project=5 cols)   -- less of dataset from above;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,geq,3"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<2;
-- expected=6/20; (select=int, project=5 cols) -- less of dataset from above query; 
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,2"  --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<=1;
-- expected=6/20; (select=int, project=5 cols) -- same of dataset from above query;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,leq,1"   --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql 
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey=1;
-- expected=6/20; (select=int, project=5 cols) -- same of dataset from above query;
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,eq,1"   --project-cols "orderkey,tax,comment,linenumber,returnflag" --quiet;
```
* * *
```sql 
SELECT orderkey,tax,comment,linenumber,returnflag FROM lineitem WHERE orderkey<1;
-- expected=0/20, (select=int, project=5 cols) -- less of dataset from above query;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "orderkey,lt,1"    --project-cols "orderkey,tax,comment,linenumber,returnflag"  --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %bold%;
-- expected=1/20;  (select=string regex, project=all)  --single row match regex;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,bold"  --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %bld%; 
-- expected=0/20;  (select=string regex, project=all) -- no row match regex, modification of above query;
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,bld" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem WHERE comment  LIKE %[o|u]%;
-- expected=18/20;   (select=string regex, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %[o|u]s%;
-- expected=8/20;   (select=string regex, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]s" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem WHERE comment  LIKE %[o|u]x%;
-- expected=3/20;   (select=string regex, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o|u]x" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %[o]%;
-- expected=13/20;   (select=string regex, project=all);
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[o]" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem WHERE comment  LIKE %[u]x%;
-- expected=14/20;   (select=string regex, project=all)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,[u]" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %u%;
-- expected=14/20;   (select=string regex, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,u" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE comment  LIKE %.+%;
-- expected=20/20;   (select=string regex, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "comment,like,.+" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem WHERE shipdate BEFORE 1992-04-27;
-- expected=0/20;   (select=date range, project=all);
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,before,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate = 1992-04-27;
-- expected=1/20;   (select=date range, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,eq,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate AFTER 1992-04-27;
-- expected=19/20;   (select=date range, project=all);
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,after,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate < 1992-04-27;
-- expected=0/20;   (select=date range, project=all)
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,lt,1992-04-27" --quiet;
```
* * *
```sql 
SELECT * FROM lineitem WHERE shipdate <= 1992-04-27;
-- expected=1/20;   (select=date range, project=all)
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,leq,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate > 1992-04-27;
-- expected=19/20;   (select=date range, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,gt,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate != 1992-04-27;
-- expected=19/20;  (select=date range, project=all);
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,ne,1992-04-27" --quiet;
```
* * *
```sql
SELECT * FROM lineitem WHERE shipdate >= 1992-04-27;
-- expected=20/20; (select=date range, project=all);
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,geq,1992-04-27" --quiet;
```
* * *
```sql
SELECT linenumber,shipdate FROM lineitem WHERE shipdate >= 1992-04-27;
-- expected=19/20;  (select=date range, project=2 cols, int and date);
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem"  --select-preds "shipdate,ne,1992-04-27" --project-cols "linenumber,shipdate" --quiet;
```
* * *

BASIC AGGREGATION QUERIES.  Supports min/max/sum/count with multiple predicates

```sql
SELECT SUM(tax) FROM lineitem WHERE orderkey>=5;
-- returns 1 result row from each object, containing the local sum (note:sum starting from 0 as noted below)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --select-preds "orderkey,geq,5;tax,sum,0;" --table-name "lineitem" 
```

***

[INDEX CREATION](#index-creation). Regular (primary/secondary) indexes may have up to 4 integer cols, may be unique cols or not (primary key cols in lineitem table=linenumber,orderkey).  RID indexes do not require col names, simply specify `_RID_INDEX_` for cols arg. TXT indexes are single column of type string/varchar, and may optionally specify delims and stopwords.  NOTE: `--use-cls` flag is necessary to create object-local indexes on each storage server.

```sql 
CREATE INDEX on RID; -- (unique)
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols _RID_INDEX_ --use-cls 
```

```sql 
CREATE INDEX on linenumber; -- (non-unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber --use-cls
```
```sql
CREATE INDEX on linenumber,orderkey; -- (unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols linenumber,orderkey --use-cls
```

```sql
CREATE INDEX on orderkey,linenumber; -- (unique)
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,linenumber --use-cls;
```

```sql
CREATE INDEX on orderkey,partkey,suppkey,linenumber; -- (unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,partkey,suppkey,linenumber --use-cls
```

```sql
CREATE INDEX on orderkey,partkey,suppkey; -- (non-unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols orderkey,partkey,suppkey --use-cls
```

```sql
CREATE TXT INDEX on comment; -- (non-unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --use-cls
```

```sql
CREATE TXT INDEX on comment; -- ignore stopwords (non-unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --use-cls
```

```sql
CREATE TXT INDEX on comment; -- ignore stopwords, use char 'i' as text delim  (non-unique)
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --index-delims "i" --use-cls
```

```sql
CREATE TXT INDEX on comment; -- ignore stopwords, use chars 'aeiou' as text delim  (non-unique)
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-create --index-cols comment --index-ignore-stopwords --index-delims "aeiou" --use-cls
```

***

VIEW the keys/vals in omap (RocksDB).  (to see keys on both test objects, use obj.0 or obj.1)
```bash
bin/rados -p tpchdata listomapkeys obj.0;
bin/rados -p tpchdata listomapvals obj.0;
```

VIEW each osd's log for cls messages (if compiled with debug code).  NOTE: Use osd.0, 1, or 2 since there are 3 osds in a virtual test cluster or the osd number in a real cluster.
From a vstart cluster 
```bash
grep "<cls>" <build-path>/skyhookdm-ceph/build/out/osd.0.log
```
From a real cluster, 
 ```bash
grep "<cls>" /var/log/ceph/ceph-osd.0.log
```


***

[INDEX QUERIES](#index-queries).  If index exists, will first pushdown index preds to index, then apply selection preds to rows returned by index.

```sql
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=1 AND orderkey=71;
-- expected x/20 rows, omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000001-00000000000000000071
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,1;orderkey,eq,71" --use-cls --project-cols "linenumber,orderkey,extendedprice"
```

```sql
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=0 AND orderkey=71; 
-- expected x/20 rows, omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000000-00000000000000000071
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,0;orderkey,eq,71" --use-cls
```

```sql 
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=3 AND orderkey=67;
-- expected x/20 rows, omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000003-00000000000000000067
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,3;orderkey,eq,67" --use-cls
```

```sql
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=6 AND orderkey=67;
-- expected x/20 rows, omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067
```
```bash
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67"  --use-cls
```

```sql 
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=6 AND orderkey=67 AND tax>=0.05; 
-- expected x/20 rows (x/20 rows match the tax predicate), omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67" --select-preds "tax,leq,0.05" --use-cls
```

```sql 
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE linenumber=6 AND orderkey>=67; 
-- expect ASSERT ERR SkyIndexUnsupportedOpType due to >= since only equality preds currently supported
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,geq,67" --use-cls
```

```sql 
SELECT linenumber,orderkey,extendedprice FROM lineitem WHERE (linenumber=6 AND orderkey=67) AND linenumber>3;
-- expected  x/20 rows, omap key search on IDX_REC:*-LINEITEM:LINENUMBER-ORDERKEY:00000000000000000006-00000000000000000067
-- testing additional select predicates are applied after index predicates
```
```bash 
bin/run-query --num-objs 2 --pool tpchdata --wthreads 1 --qdepth 10 --query flatbuf --table-name "lineitem" --index-read --index-cols linenumber,orderkey --index-preds "linenumber,eq,6;orderkey,eq,67"  --select-preds "linenumber,gt,3" --use-cls
```
***

***
DATA TRANSFORMATIONS.  This converts existing format on disk (currently flatbuffer by default) to Apache Arrow format/Parquet on disk.  Specify project cols to create an Arrow buffer with only those cols projected (defaults to all cols if none specified).  The original data is then a sequence of Arrow buffers on disk, each with a subset of all cols.
***
```bash 
bin/run-query  --num-objs 2 --pool tpchdata  --wthreads 10 --qdepth 10 --transform-db --transform-format-type arrow --project-cols extendedprice
```
***



***
PostgreSQL queries.  Requires Postgres10.0+ installed with File FDW extension.  Regardless of underlying data format stored in Skyhook (row/col flatbuffer/arrow, json, etc.), results are returned from Skyhook as tuples to Postgres in PG_BINARY data format. Results are serialized into a postgres foreign table.  Views can then be defined over this table for further analysis without returning to the foreign base data.  The foreign table schema should match the schema of the base data, this assumption is currently not verfied.
```bash 
bin/run-query  --num-objs 2 --pool tpchdata  --wthreads 10 --qdepth 10 --output-format SFT_PG_BINARY
```
***


<!---
OLDER TEST QUERY DATA (raw encoded)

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
