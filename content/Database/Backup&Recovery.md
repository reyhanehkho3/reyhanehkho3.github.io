---
title: Backup and Recovery
publish: true
date created: 2026-11-10
tags:
  - dba-agent
flashcards:
  q-3h8y: { nid: 1797765428733, hash: 8wbtczj6, sync: 3893mkfy }
  q-4sq5: { nid: 1797765428805, hash: j3u4pwvn, sync: b3z9yisg }
  q-j447: { nid: 1797765428852, hash: t2sp3av7, sync: 6rk8qzjs }
  q-83am: { nid: 1797765428901, hash: mw3ccj76, sync: jkg8zpwg }
---
This category is about protecting data against failures.

Imagine your database server crashes, or someone accidentally executes:

```
DROP TABLE orders;
```

How do you recover?

## Backup #card

A backup is a copy of your database that you can use to restore data.

PostgreSQL has several backup approaches.

|Method|Explanation|
|---|---|
|Logical backup|Exports database objects and data|
|Physical backup|Copies database files|
|Continuous archiving|Saves WAL files for recovery|

Example of a logical backup:

```
pg_dump -U postgres -d mydb -F c -f mydb.backup
```
^q-3h8y

## Restore #card

Restore means recovering a database from a backup.

```
pg_restore -U postgres -d mydb mydb.backup
```

A backup is only useful if you know it can actually be restored. DBAs should regularly test restoration.
^q-4sq5

## WAL (Write-Ahead Logging) #card

This is a very important PostgreSQL concept.

Before PostgreSQL considers certain changes safely committed, it records the necessary information in its WAL.

Think of WAL as a sequential record of database changes that PostgreSQL uses for crash recovery and replication.

WAL is useful for:

- Crash recovery.
    
- Replication.
    
- Point-in-Time Recovery.
^q-j447
    

## PITR (Point-in-Time Recovery) #card

Imagine:

- You took a backup at 02:00.
    
- Someone accidentally deleted important records at 14:30.
    
- You discovered the problem at 14:45.
    

Can you recover the database to 14:29?

Yes, if you have a valid base backup and the required WAL archive.

This is called Point-in-Time Recovery (PITR).

Instead of restoring only the last backup, you replay WAL records until the desired recovery time.

---
[[Database]]
[[PostgreSQL]]
^q-83am
