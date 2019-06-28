# Apache Arrow
## Overview
>>Apache Arrow is a cross-language development platform for in-memory data. It specifies a standardized language-independent columnar memory format for flat and hierarchical data, organized for efficient analytic operations on modern hardware.

### Terminologies

**Tables** are collections of columns in accordance to a schema. They are the most capable dataset-providing abstraction in Arrow.

[[images/table.png]]

**Schemas** describe a logical collection of several pieces of data, each with a distinct name and type, and optional metadata.

**Columns** contains the actual data in the form of *Chunked Arrays*. Chunked Array is a data structure managing a list of primitive Arrow arrays logically as one large array. An array holds actual data in contagious memory. Following diagram shows relation between chunked array and array. 

[[images/chunked_array.png]]

## Representation of Skyhook Table

