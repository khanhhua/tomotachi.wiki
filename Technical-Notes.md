# KoaJS with Babel-node support
## Leveraged features:
* Async/Await helps flatten code structure
* Quick and simple Json-RPC implementation
* Transparent error handling flows

# Swagger and Swagger UI
## Leveraged features:
- Friendly and robust UI out of the box
- Amazing data schema support
- Amazing documentation
- YAML format support helps documenting API clearly and classy

# Data schema

The one and only table involved in this demo is `friends`, which has `email` as its primary key. The other three attributes are `friends`, `subscribers` and `blockers`. Field `email` is a plain VARCHAR(255), the others are VARCHAR(255)[] array fields.

Each row can be visualized as a node with multiple edges to other nodes in a graph database.

The implementing the features over this data schema helps:
- To minimize the database query round trips
- To maximize NodeJS/PostgreSQL interoperability/data conversion

# PostgreSQL Database
## Leveraged features:
- Operations involved lists (lookups, diff) are natively supported by PostgreSQL 
- Full ACID support to enforce data integrity