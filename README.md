# SmoothieDB
SmoothieDB is a lightweight, persistent, embedded key-value database built from scratch in Go. Designed around a Log-Structured Merge-tree (LSM-tree) architecture, it pairs an in-memory sorted MemTable and Write-Ahead Log (WAL) with immutable on-disk SSTables and background compaction to deliver fast, crash-safe storage with a clean, idiomatic Go API.
