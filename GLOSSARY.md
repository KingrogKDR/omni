# omni

A single-node relational database built from scratch: SQL comes in, rows go out, and every layer in between is omni's own.

## Language

### Logical model

**Table**:
A named, unordered set of rows sharing one list of columns.
_Avoid_: Relation, collection

**Row**:
One entry of a table as SQL sees it; it keeps its identity when its stored bytes move.
_Avoid_: Record, tuple (for the logical entry)

**Column**:
A named, typed attribute of a table.
_Avoid_: Field, attribute

**Catalog**:
The record of every table and column omni knows, which the parser and executor consult to resolve names.
_Avoid_: Schema, metadata, system tables

**Statement**:
One complete SQL command, ended by `;`.
_Avoid_: Command

**Query**:
A statement that returns rows: a `SELECT`. Every other statement returns a count or nothing.
_Avoid_: Query (for `INSERT`, `CREATE` and other non-`SELECT` statements)

### Execution

**Plan**:
The tree of operators the planner builds for one statement.
_Avoid_: Query plan tree, plan node (for a single node)

**Operator**:
One node of a plan, such as a scan, filter or join, producing rows one at a time.
_Avoid_: Plan node, iterator

**Executor**:
The code that runs a plan by pulling rows from its root operator.
_Avoid_: Engine, runtime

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

**Tuple**:
The encoded bytes of one row stored in a page.
_Avoid_: Record

**Row ID**:
The physical address of a tuple: its page and slot number.
_Avoid_: RID, TID, ctid, record ID

**Heap file**:
The unordered sequence of pages that holds one table's rows.
_Avoid_: Table file, data file
