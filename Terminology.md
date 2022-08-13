# Rust – General Terminology
_the book_: nickname for "The Rust Programming Language" available for free at https://doc.rust-lang.org/book/

_rustc_: the main Rust compiler.

_cargo_: the main Rust package manager and build system.

_module_: a collection of Rust traits, structs, and functions. Generally, a .rs file or a folder containing a mod.rs file.

_crate_: a Rust binary or library.

_package_: a collection of Rust crates.

_crates.io_: the main Rust package registry.

_rustdoc_: the main Rust documentation generator.

_rustfmt_: the main Rust code formatting tool.

_rust-gdb / rust-lldb_: pretty printers for Rust for use with GDB and LLDB respectively.

_rustup_: an installer and manager for Rust toolchains (rustc, cargo, rustdoc, etc).

_rls_: previous Language Server Protocol (LSP) server.

_rust-analyzer_: new Language Server Protocol (LSP) server.

_async runtimes_: libraries with schedulers used for executing async code, e.g., async/await functions.

_ownership_: Rust’s model for automatic memory management without garbage collection or reference counting. Each value has one variable that owns it at a time. When that variable goes out of scope the value is dropped (deallocated). It is statically checked at compile time that the value is only borrowed (referenced) while the owner is in scope. Ownership is tracked through lifetime annotations (written 'name) which the compiler often can add automatically but they must be added manually in some cases.

_unsafe_: code marked with the unsafe keyword can perform operations the compiler cannot check, e.g., dereferencing a raw pointer. Thus, the developer must manually check that the unsafe operations are correct.


# Rust – Relevant Libraries
_evcxr_repl_: a Rust REPL. 

_arrow_: implementation of the Apache Arrow in-memory format.

_arrow-flight_: implementation of Apache Arrow Flight, a gRPC framework for transferring Apache Arrow data.

_parquet_: implements support for reading and writing Apache Parquet files.

_datafusion_: a vectorized OLAP SQL query engine implemented using Apache Arrow and Apache Parquet.

_object_store_: uniform API for the local file system and remote object stores.

_tonic_: implementation of gRPC over HTTP/2.

_tokio_: an async runtime, e.g., for executing async/await functions.

_rustyline_: an implementation of GNU Readline.

_snmalloc-rs_: the memory allocator recommended by Apache Arrow DataFusion.

_tracing_: is a logging library for collecting structured logging information.

_proptest_: a library for property-based testing and shrinking.

# ModelarDB (Rust, [Current](https://github.com/ModelarData/ModelarDB-RS)) – Terminology
_table_: a SQL table that stores relational data as a set of Apache Parquet files with the same schema.

_model table_: a SQL table that stores time series as segments in Apache Parquet files and allows users to run any SQL query on reconstructed data points. Aggregates are automatically rewritten to run on segments if possible.

_catalog_: a collection of metadata about the initialized tables and model tables.

# ModelarDB (JVM - [Legacy](https://github.com/ModelarData/ModelarDB)) – Terminology
_data point_: an id, timestamp, and value.

_time series_: a bounded or unbounded sequence of data points collected at a regular sampling interval.

_time series group_: a set of time series (possibly one) to be compressed together.

_gap_: a sub-sequence of a time series for which data points are missing.

_model_: any representation of the values from a sub-sequence of a time series group that can reconstruct the values it represents within a user-defined per value error bound.

_model type_: a method for fitting a model to a sub-sequence of a time series group within an error bound.

_pmc-mean_: a model type that fits a constant function to a sub-sequence of a time series group.

_swing_: a model type that fits a linear function to a sub-sequence of a time series group.

_gorilla_: a model type that compresses a sub-sequence of a time series group using XOR and a variable length binary encoding.

_segment_: any representation (a model and metadata) of the data points from a sub-sequence of a time series group that can reconstruct the data points it represents within a user-defined per value error bound.

_segment generator_: a method for constructing dynamically length segments from time series groups.

_segment view_: a SQL table that allows users to run SQL aggregate queries efficiently on segments using UDAFs.

_data points view_: a SQL table that allows users to run SQL queries on data points reconstructed from segments.