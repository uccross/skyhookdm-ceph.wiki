# Google Summer of Code 2020: Final Work Product Submission

**Organisation:** CERN-HSF 

**Project Mentors:** Jeff LeFevre, Ivo Jimenez, Aaron Chu, Noah Watkins

**Project Title:** Extend SkyhookDM programmable object storage with statistics, sort/aggregate or data compaction functions

**Project Page:** [https://summerofcode.withgoogle.com/projects/#6547073815543808](https://summerofcode.withgoogle.com/projects/#6547073815543808)

**Submitted by:** Aditi Gupta
## Phase-0 (Community Bonding Period):
### Objective:
To familiarise with the community, codebase and work style.
### Work done:

1.  Introduced myself to the CROSS community and had a hearty welcome.
    
2.  Familiarised with the high-level concepts and architecture of Skyhook and Ceph.
    
3.  Read up on the documentations of Apache Arrow and Google Flatbuffers which are two of the major disk storage formats used by Skyhook.
    
4.  Attempted to migrate Skyhook from Ceph Luminous (v12.2.0) to Ceph Nautilus (v14.2.11) (This was successfully completed by Ivo, thanks!)
    
5.  Replaced deprecated Arrow v0.15 functions when v0.17 was released.

### Pull Requests/Merged Code:

 1. [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/82](https://github.com/uccross/skyhookdm-ceph/pull/82)  (Unused variable warning)
    
2.  [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/88](https://github.com/uccross/skyhookdm-ceph/pull/88) (Fix deprecated Arrow function)
    
3.  [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/97](https://github.com/uccross/skyhookdm-ceph/pull/97) (Fix finish() function in arrow builder)
    

4. [https://github.com/uccross/skyhookdm-ceph/pull/102](https://github.com/uccross/skyhookdm-ceph/pull/102) (Update skyhook to ceph-nautilus)


### Challenges faced:
1. Apache Arrow released v0.17.0 on April 20, 2020, rendering some Skyhook functions to fail as the version did not promise backward compatibility. This caused unexpected errors.

## Phase-1:
### Objective:
[[Issue #23](https://github.com/uccross/skyhookdm-ceph/issues/23)] Extend current aggregation method to include GROUPBY and sort (ORDERBY) for an object’s formatted data partitions.

### Work done:
#### Designed --groupby and --orderby flags:
Skyhook supports user query of the form:

```bash
bin/run-query --num-objs 2 --pool tpchdata --oid-prefix "public" --table-name "TABLE_NAME" --select "col1,op1,val1;...;col2,op2,val2;" --project "col1,col2,...,coln" --groupby "col1,col2,...,coln" --orderby "col1,asc/desc;...;col2,asc/desc;"
```
wherein, `--groupby` flag is passed with the name of (one/more) columns on which aggregation is to be performed and `--orderby` flag is passed with (one/more) pairs of the form `<column_name, asc/desc>` to denote the order in which we would want the column to be sorted.

#### Explanation of query flow execution:
 1. Query predicates are processed and classified as `AggPreds` (MIN, MAX, SUM, COUNT) and `NonAggPreds`  (others). These are stored differently.
 2. Firstly, all rows are processed through `NonAggPreds`and the passing rows are stored for further processing.

 3. If there is a `GROUP BY` query, `split-apply-combine` method of implementing GROUP BY is used. (Read more about the method [here](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html)).
 
	 * **[STEP-1] Split:** Each row is mapped to a key based on the values of the GROUP BY columns. 
This step essentially *groups* the data based on some criteria.

	*  **[STEP-2] Apply:** `AggPreds` are applied independently to each *group of rows* to obtain one consolidated result for each row group.

	* **[STEP-3] Combine:** The processed rows are hence combined and packed into a data structure (in case of Skyhook, `bufferlist`) to return to the caller.
	
	* Before packing into the final data structure, check if `ORDER BY` is present.  If yes, sort the returning rows `ASC/DESC` as per the query before packing.

4. If `GROUP BY` is not present, we skip Step-1 and continue from Step-2 by treating individual rows as groups.

**TL, DR:** Following flowchart summarises the above algorithm:

![Query Execution Flow](https://github.com/aditigupta17/skyhookdm-notes/blob/master/Query-Execution-Flow/exec_query_flowchart.png "Query Execution Flow")

#### Pull Requests/Merged Code:
1. [Merged] https://github.com/uccross/skyhookdm-ceph-cls/pull/56 ( Add query validation for projection and aggregation)
2. https://github.com/uccross/skyhookdm-ceph-cls/pull/59 (Implement GROUP BY and ORDER BY)

#### Future Work:
1. Current test data does not have NULL values, a good exercise will be to add support to handle NULL value cases. While GROUP BY without any aggregate treats NULL as a separate group, it behaves differently depending on the aggregate functions, since some of them allow NULL values while some do not. Reference: https://www.postgresql.org/docs/9.6/functions-aggregate.html 
2. [Important] Currently, the GROUP BY and ORDER BY is accumulated over individual objects. We aim to extend the functionality on global level to calculate aggregates across the objects.


## Phase-2:
## Phase-3:
## Conclusion: