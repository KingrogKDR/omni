# omni

A single-node relational database built from scratch: SQL comes in, rows go out, and every layer in between is omni's own.

## Language

### Logical model

**Table**:
A named, unordered set of rows sharing one list of columns.
_Avoid_: Relation, collection

**Column**:
A named, typed attribute of a table.
_Avoid_: Field, attribute

**Catalog**:
The record of every table and column omni knows, which the parser and executor consult to resolve names.
_Avoid_: Schema, metadata, system tables

**Statement**:
One complete SQL command, ended by `;`.
_Avoid_: Query (reserve for `SELECT`), command

### Storage

**Page**:
The fixed-size unit omni reads from and writes to disk.
_Avoid_: Block

**Frame**:
A slot in the buffer pool that holds one page while it is in memory.
_Avoid_: Buffer, page (for the in-memory slot)

**Buffer pool**:
The fixed set of frames through which every page access passes.
_Avoid_: Cache, page cache

**Heap file**:
The unordered sequence of pages that holds one table's rows.
_Avoid_: Table file, data file
