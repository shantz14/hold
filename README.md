# hold

A distributed key-value store written in Rust, served over gRPC and replicated with Raft.

## Features

- **gRPC API**: interact with the store over gRPC
- **MVCC**: global revisions, you can read keys at any past revision
- **Watch**: stream changes to a key or prefix, starting from any revision
- **Durability**: a write-ahead log with CRC checksums
- **Snapshots**: periodic snapshots so recovery is fast
- **Raft replication**: a multi-node cluster with leader election and consistent replication
