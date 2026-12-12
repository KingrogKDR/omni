# Page-based storage, not an LSM tree

omni stores tables in slotted-page heap files with B+tree indexes, the design of Postgres, SQLite and InnoDB, because the buffer pool, latching and ARIES-style recovery only become real problems on top of in-place page updates.

## Considered Options

- **LSM tree**: the first Go omni started one (WAL plus memtable). Kept as a candidate second storage engine if the specialisation in slice 11 is time-series.
