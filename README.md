# hold

A distributed key-value store written in Rust, served over gRPC and replicated with Raft.

## Features

- **gRPC API**: interact with the store over gRPC
- **MVCC**: every write gets a global revision, and you can read keys at any past revision
- **Watch**: stream changes to a key or prefix, starting from any revision
- **Durability**: a write-ahead log with CRC checksums and file rotation
- **Snapshots**: periodic snapshots so recovery is fast and old WAL segments can be dropped
- **Raft replication**: a multi-node cluster with leader election and consistent replication
