# Project notes

A running log of decisions, learnings, and bugs. Append-only.
Date every entry.

---

## 2026-13-05 (today's date)

Starting the project. Goal: distributed KV store with Raft in Go by
August 31. No prior coursework in concurrency or distributed systems,
so the plan is to build foundations through three smaller projects
before touching Raft itself.

This week: learn Go, build a concurrent web scraper. Doing the Tour of
Go today.

Open questions I want to come back to:
- What does it mean for an operation to be "linearizable" in practice?
- How does gRPC actually work under the hood?
- What's the deal with the FLP impossibility result that says
  consensus is "impossible"? How does Raft work around it?