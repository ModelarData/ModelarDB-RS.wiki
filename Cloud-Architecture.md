ModelarDB supports a simple single-edge architecture as well as a complex, multi-edge, multi-cloud architecture. In the single-edge architecture, an instance of `ModelarDB` ingests data, compresses it, and saves it to local disk where it can be queried. In the complex architecture, multiple edge nodes, as well as the cloud nodes, can each ingest data, compress it individually, and transfer it to a shared object store which allows for querying data ingested across all edges. The metadata and specifically the database schema is shared across all nodes to create a consistent and ease-to-use interface. Furthermore, ModelarDB distributes queries to both the shared object store and to each relevant edge to achieve low latency. This document describes the architecture used to achieve these features.

## Architecture
The full architecture can be seen below.

![Cloud architecture](https://i.imgur.com/pgQMhZK.png)

Each `Edge` node in the architecture is a `modelardbd` instance started in `edge` mode. Similarly, each `Cloud` node is a `modelardbd` instance started in `cloud` mode. `Object store` is a cloud service such as [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs) or [Amazon S3](https://aws.amazon.com/s3/). `Client` is a `ModelarDB` adjacent service such as the web platform, client library, or other applications that interface with `ModelarDB`. Finally, `Manager` is a specialized `ModelarDB` daemon used to handle metadata, process queries, and manage general functionality that needs to be consistent across the entire architecture. 

When starting the architecture, the `Manager` needs to be started first. The `Manager` is started with the location of the `Object store` and the location of a global metadata database which could be any popular SQL provider such as [PostgreSQL](https://www.postgresql.org/). The metadata database contains the necessary information to manage the global database schema and information about the location of the data across the entire architecture.

When starting edge `Edge` and `Cloud` node, the location of the `Manager` is given. When the nodes are started, they retrieve the current database schema and the location of the `Object store` from the given `Manager`. When new data is ingested on an `Edge` or `Cloud` node with a new combination of tags, the metadata required to facilitate querying the data, is transferred to the `Manager`. This ensures that the `Manager` always contains the metadata required to query all data in the system.

When either an `Edge` or `Cloud` node has ingested enough data, the compressed data is transferred to the `Object store`. When transferring the data, the location of the data is updated in the `Manager` to ensure that the `Manager` always contains the metadata required to know which nodes to send queries to. 

## Metadata
The above description of the cloud architecture mentions the transfer of metadata between components. This section describes the exact metadata that is passed around the architecture to support the goals of the system. Metadata is used to both ensure that the database schema is consistent across the entire system and to ensure data can be queried efficiently. 

Questions:
1. If all metadata is in the manager, how do we retrieve the model table metadata during ingestion?

## Query example
Finally, we provide an example of how this architecture would handle a single query from a `Client`. The execution order of handling a query is shown in the cloud architecture.

1. First the query is sent from the `Client` to the `Manager`. The `Manager` is responsible for handling initial query execution to ensure the current global database schema and metadata is used when querying. Furthermore, this minimizes the amount of nodes in the architecture that the `Client` needs to have direct contact with.
2. The `Manager` then uses the information in the global metadata database to create a physical query plan. This plan contains information on what data should be queried and which nodes the data should be queried from. Based on a load balancing algorithm, the physical query plan is sent to the `Cloud` node with the current least traffic.

    1. Based on the physical query plan, the `Cloud` node runs the query on the data in the `Object store` and sends the query to potentially multiple `Edge` nodes.
    2. For each `Edge` node that receives the query, the local data is queried and the result is sent back to the `Cloud` node. The potentially multiple query results are collected into a single query result on the `Cloud` node.

3. After sending out the query plan, a token is sent back to the `Client` from the `Manager`. This token contains both a `Cloud` ID and an unique query ID. This token can therefore both identify the `Cloud` node that the `Client` should receive the query result from and identify the exact query the result is needed from.
4. The `Client` then sends the token to the `Cloud` node specified in the token.
5. When the `Cloud` node has finished collecting the full query result, the result of the query specified in the token is sent back to the `Client` that sent the token. The `Client` now has the result of a query that potentially required data from both the shared `Object store` and multiple `Edge` nodes. 