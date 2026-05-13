# jermkv

A distributed key-value store built on the Raft consensus algorithm,
written in Go.

This is a learning project. The goal is to deeply understand
distributed systems, concurrent programming, and consensus by
implementing one of the canonical algorithms from scratch.

## Goal

By August 31, 2026: a working 5-node cluster that survives node
failures without data loss, exposed via a gRPC API, with a CLI client
for `put`/`get` operations.

## Plan

**Weeks 1-3 — Concurrency foundations**
- Week 1: Go fundamentals + concurrent web scraper
- Week 2: Thread-safe in-memory KV store
- Week 3: MapReduce (coordinator + workers)

**Weeks 4-7 — Raft core**
- Leader election
- Log replication
- Persistence

**Weeks 8-10 — KV service**
- Client RPC layer
- Duplicate detection / exactly-once
- Snapshots and log compaction

**Weeks 11-12 — Polish**
- Stretch feature (membership changes, sharding, or benchmarks)
- Testing under chaos (random node kills during writes)

**Week 13 — Documentation**
- Architecture diagrams
- Blog posts on key learnings
- Demo script

## Status

Currently in week 1: learning Go.

## References

- [The Raft paper](https://raft.github.io/raft.pdf) (Ongaro & Ousterhout, 2014)
- [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/)
- [Designing Data-Intensive Applications](https://dataintensive.net/) (Kleppmann)