# omni

A relational database written from scratch in Zig, one end-to-end slice at a time, to learn how every layer of a database works.

Each slice has a design doc in `docs/iteration-N.md` recording its decisions and the alternatives rejected; lasting decisions live in `docs/adr/`, and the project's vocabulary in `GLOSSARY.md`.

## Run

Requires Zig 0.17.1.

```sh
zig build run    # start the REPL
zig build test   # run the unit tests
```

## Roadmap

| # | Slice | Status |
|---|---|---|
| 1 | In-memory SQL REPL: tokenizer, parser, catalog, executor | in progress |
| 2 | Slotted pages and heap file | |
| 3 | Buffer pool | |
| 4 | B+tree index | |
| 5 | Joins, sorting, aggregation | |
| 6 | Query planner and optimizer | |
| 7 | Write-ahead log and crash recovery | |
| 8 | MVCC transactions, snapshot isolation | |
| 9 | Concurrency: latching, many clients | |
| 10 | Postgres wire protocol | |
| 11 | Specialisation (time-series or graph, to be chosen) | |
| 12 | Raft replication | |
