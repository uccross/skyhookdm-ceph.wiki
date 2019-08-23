# Google Summer of Code 2019 (Report)
Google Summer of Code 2019 has come to an end. I have worked on [extending current processing methods](https://cross.ucsc.edu/news/blog/skyhook_gsoc_may2019.html) with column-oriented processing via Arrow. The report includes work done in each phase with relevant links to the code, challenges faced, and achievements made so far.

## Problem Statement
Skyhook project is about making programmable storage for databases. Programmable storage means delegating the data management, like transform or process data, tasks to the storage layer. Skyhook uses Ceph as an object store.

Skyhook used to store data in row-oriented fashion (using Flatbuffers). Therefore my project was to extend the current processing methods with column-oriented processing. Processing methods mainly includes transform row oriented data to column oriented data and process the queries on the column oriented data.

## Phase 1
In this phase main goal was to **transform the row oriented data to column oriented data**. It started with the understanding of the relevant skyhook code and setting up the environment. Parallely, I worked on writing small program which converts array of structs (row data) to the Apache arrow table. Here is the [link](https://medium.com/r/?url=https%3A%2F%2Farrow.apache.org%2Fdocs%2Fcpp%2Fexamples%2Frow_columnar_conversion.html) for the program.

Next challenge was to learn about **Apache Arrow architecture and methods**. Once equipped with essential knowledge written a transform method which converts flatbuffer to apache arrow. Apart from that methods were written to dump/read apache arrow to/from a file (which was critically helpful in debugging)

### Major Commits
* Skeleton for transform DB ([bf07204](https://github.com/uccross/skyhookdm-ceph/commit/bf072046cfa1fd6e2de844f894a406b9f20d34e2))
* Process rows for transform DB operation ([f40feb0](https://github.com/uccross/skyhookdm-ceph/commit/f40feb05b5989dfe70917b6d2ac025fc67499c24))
* Added object type as an extended attribute ([a58bb02](https://github.com/uccross/skyhookdm-ceph/commit/a58bb02d5e7b692744831458c0073854425f94f2))
* Transform flatbuffer to Apache arrow ([13b8062](https://github.com/uccross/skyhookdm-ceph/commit/13b8062bccea7ac2a5e0127a912fc2bbbd7f4b1f)) 
## Phase 2
After transform method next target was to do **processing of Apache arrow table**. Initially processing method was written only for projecting some/all the columns in the table. Afterwards processing of predicates was added. Other than processing logic to **compress and split arrow table** was also written for future needs. Also, method to print arrow table in *CLS_LOG* was written.

**Documenting the work done** so far was also one of the primary goal of this phase. All the design and implementation of columnar data is captured under the Wiki page.

Also, we (Jeff and I) constructed a **data type comparison table** which compares the data types supported by different formats. Coming up with minimum set of data types which can represent maximum formats is an interesting problem to solve. We compared PostgreSQL data types with the other formats. Here is the link for the table.

### Major Commits
* Add methods to compress and split arrow tables ([8d5f675](https://github.com/uccross/skyhookdm-ceph/commit/8d5f675a5cd10745f5d4f78c7ec0605e8d6344fb))
* Change apache arrow print function ([3de9a01](https://github.com/uccross/skyhookdm-ceph/commit/3de9a0173455d8963d893476775c14d28a7bbd6f))
* Process apache arrow buffer ([1bd694f](https://github.com/uccross/skyhookdm-ceph/commit/1bd694fc364b1ffeb0b9d30533318a9f805ebb20))

## Phase 3
This being the last phase main target was to optimize and evaluate the processing of arrow vs flatbuffer. Major optimization done was to make processing of arrow column-wise instead of row-wise, which proved to be better in performance. Also, changes in metadata (fbmeta) were done.

### Major Commits
* Process arrow with fbmeta changes ([f0691aa](https://github.com/uccross/skyhookdm-ceph/commit/f0691aac48bd267f0c21aeda08207910a820af70))
* Changed process arrow function ([93c3188](https://github.com/uccross/skyhookdm-ceph/commit/93c3188ea521d484cc2a88c7713f5da0bf556640))

## Evaluations

## What's left
Work expected in each phase was delivered successfully, therefore is nothing left to do. Having said that, I will be uploading a patch upstream in Ceph after the GSoC for the possible enhancement in dynamic object interface.
**NOTE:** This work will be a voluntary work which is not a part of GSoC.

## GSoC Experience
It was challenging yet exciting journey. As the project was more of a research oriented it helped me to develop critical thinking and problem solving skills. I learned a lot throughout the project which mainly includes different serialization types (Google's Flatbuffer and Apache Arrow)and Ceph in general. Also, project was knowledgeable in terms of understanding the trade-offs between different parameters in storage systems.

One of the main advantage gained by participating in GSoC is, I  truly got connected to Open Source world. During the initial phase I got a chance to submit a [patch](https://github.com/google/flatbuffers/commit/440a70f4a35ed5e51110cafeaae50df28d7e6ebd) upstream into Google's Flatbuffer. Also, I communicated with folks on IRC channels of Apache Kudu and Cassandra for understanding more about support for Apache Arrow.

Last but not the least, GSoC gave me perfect start to my masters. Having project done in the **CROSS** which is part of UC Santa Cruz, I got an early exposure to academic folks. Most of the projects in CROSS being in the storage systems domain getting connected to the members will definitely be helpful for me in the coming future.