---
title: SQL
publish: true
date created: 2026-05-19
tags:
  - database
flashcards:
  q-7nnr: { nid: 1797765421789, hash: vqpjjvau, sync: prv3sd3p }
  q-bk84: { nid: 1797765421852, hash: 3z6q9ei7, sync: d4v6b5sd }
  q-z9kh: { nid: 1797765421935, hash: dh7jp73q, sync: mi7xuynv }
  q-c6k2: { nid: 1797765421975, hash: 5hwrwntt, sync: gdt2kaqm }
  q-sjyf: { nid: 1797765422025, hash: td9j2hee, sync: r8sbd99n }
---
## DDL (Data Definition Language) #card

Define database structure

| Command    | Purpose                           |
| ---------- | --------------------------------- |
| `CREATE`   | Create databases, tables, indexes |
| `ALTER`    | Modify existing database objects  |
| `DROP`     | Delete tables or databases        |
| `TRUNCATE` | Remove all records from a table   |
| `RENAME`   | Rename database objects           |
^q-7nnr

## DML (Data Manipulation Language) #card

Manage data within tables

|Command|Purpose|
|---|---|
|`SELECT`|Retrieve data from database|
|`INSERT`|Add new records|
|`UPDATE`|Modify existing records|
|`DELETE`|Remove records|
^q-bk84

## DCL (Data Control Language) #card

Manage permissions

|Command|Purpose|
|---|---|
|`GRANT`|Give user privileges|
|`REVOKE`|Take away user privileges|
^q-z9kh

## TCL (Transaction Control Language) #card

Manage transactions

|Command|Purpose|
|---|---|
|`COMMIT`|Save transaction changes|
|`ROLLBACK`|Undo transaction changes|
|`SAVEPOINT`|Set a rollback point|
^q-c6k2

## Key Clauses Used with SELECT #card

- `WHERE` - Filter results
- `ORDER BY` - Sort results
- `GROUP BY` - Group rows
- `HAVING` - Filter groups
- `JOIN` - Combine tables
- `DISTINCT` - Remove duplicates
- `LIMIT` - Restrict rows returned


[[Database]]
^q-sjyf