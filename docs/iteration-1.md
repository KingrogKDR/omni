# Iteration 1: in-memory SQL REPL

## Goal

A REPL that runs these against tables held in memory:

```sql
CREATE TABLE users (id INTEGER, name TEXT, active BOOLEAN);
INSERT INTO users VALUES (1, 'ada', true), (2, NULL, false);
SELECT id, name FROM users WHERE active = true AND id > 0;
```

Types: `INTEGER`, `TEXT`, `BOOLEAN`, and `NULL` with three-valued logic. One table per query; no joins, aggregates, indexes or persistence.

## Reading

CMU 15-445 Fall 2024, lectures 01 (Relational Model & Algebra) and 02 (Modern SQL).

## Done when

- The statements above run in the REPL and print the expected rows.
- A sqllogictest file covering them passes against both omni and `sqlite3`.

## Decisions

_Record each decision and the alternatives rejected as you build._
