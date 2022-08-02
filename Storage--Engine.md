## Overview
The storage engine component is responsible for moving new messages from their initial uncompressed state to the final compressed model-based state. Since data is compressed in segments, the storage engine is responsible for managing the creation, updating, and finally compression of these segments. The main objective is to avoid unnecessary I/O by having an efficient in-memory data structure for uncompressed and compressed data, only using file buffers when necessary.

## Data definition
Data flowing internally in ModelarDB uses the Apache Arrow format to ensure a consistent data representation throughout the system. This means that the storage engine stores both uncompressed and compressed data in Arrow format, specifically in [Arrays](https://docs.rs/arrow/latest/arrow/array/index.html) and [RecordBatches](https://docs.rs/arrow/latest/arrow/record_batch/struct.RecordBatch.html). Each record batch has a [Schema](https://docs.rs/arrow/latest/arrow/datatypes/struct.Schema.html) that describes the columns of the record batch.

### Uncompressed data
When uncompressed data is inserted into the storage engine, it is appended to two [ArrayBuilders](https://docs.rs/arrow/latest/arrow/array/trait.ArrayBuilder.html) which contain uncompressed data from the time series the data belongs to. One builder contains the timestamps and one contains the values. Each time series can only have one in-progress builder and when a builder is full, it is [finished](https://docs.rs/arrow/latest/arrow/array/trait.ArrayBuilder.html#tymethod.finish) and marked as ready for compression. When uncompressed data is moved to the compression component it is structured as a record batch with the following schema:

| **Column**   | **Type**                                                                                           | **Description**                |
|------------|----------------------------------------------------------------------------------------------------|--------------------------------|
| timestamps | [ArrowTimestamp](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L33) | Milliseconds since Unix Epoch. |
| values     | [ArrowValue](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L41)     | Sensor reading.                |

### Compressed data
When uncompressed data is compressed, it is returned to the storage engine for further storage. Initially it is saved in memory to avoid saving each compressed segment in a separate Apache Parquet file. Multiple compressed segments from the same time series can then be gathered before ultimately saving them together to a single file. The compressed data is always structured as a record batch with the following format:

| **Column**      | **Type**                                                                                           | **Description**                                                                                 |
|---------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| model_type_id | [UInt8](https://docs.rs/arrow/latest/arrow/datatypes/struct.UInt8Type.html)                                                                                              | The ID of the model used  to compress the segment.                                              |
| timestamps    | [Binary](https://docs.rs/arrow/latest/arrow/array/type.BinaryArray.html)                                                                                              | Compressed collection of the  timestamps in the segment, used to support irregular time series. |
| start_time    | [ArrowTimestamp](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L33) | First timestamp in the compressed segment.                                                      |
| end_time      | [ArrowTimestamp](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L33) | Last timestamp in the compressed segment.                                                       |
| values        | [Binary](https://docs.rs/arrow/latest/arrow/array/type.BinaryArray.html)                                                                                               | Compressed collection of the values in the segment.                                             |
| min_value     | [ArrowValue](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L41)     | Minimum value in the compressed segment.                                                        |
| max_value     | [ArrowValue](https://github.com/ModelarData/MiniModelarDB/blob/master/server/src/types.rs#L41)     | Maximum value in the compressed segment.                                                        |
| error         | [Float32](https://docs.rs/arrow/latest/arrow/datatypes/struct.Float32Type.html)                                                                                                   | Value describing the difference between the actual data and the compressed data.                |

## References
- https://danluu.com/file-consistency/
- https://danluu.com/filesystem-errors/
- https://danluu.com/deconstruct-files/
- https://wiki.postgresql.org/wiki/Fsync_Errors