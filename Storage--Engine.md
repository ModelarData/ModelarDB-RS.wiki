## Overview
The storage engine component is responsible for moving new messages from their initial uncompressed state to the final compressed model-based state. Since data is compressed in segments, the storage engine is responsible for managing the creation, updating, and finally compression of these segments. The main objective is to avoid unnecessary I/O by having an efficient in-memory data structure for uncompressed data, only using file buffers when necessary.

## References
- https://danluu.com/file-consistency/
- https://danluu.com/filesystem-errors/
- https://danluu.com/deconstruct-files/
- https://wiki.postgresql.org/wiki/Fsync_Errors