# Introduction

For simplicity and flexibility, we distinct two different types of inverted lists:
- document list,
- payload list.

A **document list** contains document IDs (implementation of the underlying structure may vary and is beyond the scope of this document). Typically, that means we can perform operations such as `next` or `nextgeq` (details below).

A **payload list** contains any data related to the documents in a particular document list. Examples are: document frequency list, BM25 score list, and query likelihood list. As opposed to a document list, a payload list does not support `nexteq` but must provide an `align` method that moves the pointer to where the document list points.

## Polymorphism

For many reasons (which might be written down another time), no inheritance is used. Instead, we rely on templates for compile-time polymorphism, and type erasure (if needed) for run-time polymorphism.

# Document List View

A **document list view** is an object containing information needed to traverse a document list.
For example, such view might decode a list block boundaries to later decode one block at a time when needed. (However, it might as well decompress all data right away, this is an implementation detail.)

A document list defines the following typedefs.

| Type | Description |
|:---- |:----------- |
| `value_type` | the type of values stored (usually compressed) in the list, i.e., the type of document ID, typically `long` |
| `iterator_type` | the type of iterator (more below) |

A document list provides the following operations.

| Operation | Returns |
|:--------- |:------- |
| `begin()` | an `iterator_type` pointing to the first document |
| `end()`   | an `iterator_type` pointing to the position after the last document |
| `lookup(value_type doc)` | an `iterator_type` pointing to `doc` |
