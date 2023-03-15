ModelarDB supports a simple single-edge architecture as well as a complex, multi-edge, multi-cloud architecture. In the single-edge architecture, an instance of `ModelarDB` ingests data, compresses it, and saves it to local disk where it can be queried. In the complex architecture, multiple edge nodes, as well as the cloud nodes, can each ingest data, compress it individually, and transfer it to a shared object store which allows for querying data ingested across all edges. The metadata and specifically the database schema is shared across all nodes to create a consistent and ease-to-use interface. Furthermore, ModelarDB distributes queries to both the shared object store and to each relevant edge to achieve low latency. This document describes the architecture used to achieve these features.

The full architecture can be seen below.

![Cloud architecture](https://i.imgur.com/pgQMhZK.png)

Each `Edge` node in the architecture is a `modelardbd` instance started in `edge` mode. Similarly, each `Cloud` node is a `modelardbd` instance started in `cloud` mode. `Object store` is a cloud service such as [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs) or [Amazon S3](https://aws.amazon.com/s3/). `Client` is a `ModelarDB` adjacent service such as the web platform, client library, or other applications that interface with `ModelarDB`. Finally, `Manager` is a specialized `ModelarDB` daemon used to handle metadata, process queries, and manage general functionality that needs to be consistent across the entire architecture. 

*Add text about what the system does on startup*

*Add text about how metadata is transferred between nodes and manager*

*Add text about how data is transferred between nodes and object store*

*Add text that goes through the example of a user making a query following the numbered points in the architecture*