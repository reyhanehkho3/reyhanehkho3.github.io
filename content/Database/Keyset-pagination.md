---
title: Keyset Pagination
publish: true
date created: 2026-12-16
tags:
  - Sah
flashcards:
  q-4mtz: { nid: 1797764589842, hash: 868mbeit, sync: 7sxxc58e }
  q-ynj3: { nid: 1797764589909, hash: 6rr39yrp, sync: t7ynua7f }
  q-vbxa: { nid: 1797764589983, hash: vpbjrgw6, sync: h2bkyxev }
  q-r3ns: { nid: 1797764590074, hash: ncu9w2sv, sync: sk8azwfd }
---
## Keyset Pagination #card

**Keyset Pagination** is a pagination technique that retrieves records based on the values of specific columns (usually the last record's sorting values), rather than skipping a certain number of records.

It is particularly useful when working with large datasets.

**Why do we need pagination?**

Imagine we have a `users` table with 1 million records.

If an API returns all records at once, it can:

- Consume a lot of memory.
    
- Increase response time.
    
- Put unnecessary pressure on the database.
    

Instead, we divide the results into smaller pages.

For example, 10 users per page.

**How does Keyset Pagination work?**

Imagine this table:

|id|name|
|---|---|
|1|Alice|
|2|Bob|
|3|Charlie|
|4|David|
|5|Emma|
|6|Frank|

We want to fetch 3 records per page.

**First request:**

```
SELECT *
FROM users
ORDER BY id ASC
LIMIT 3;
```

Result:

|id|name|
|---|---|
|1|Alice|
|2|Bob|
|3|Charlie|

The last record has `id = 3`.

We use this ID as a **cursor**.

**Second request:**

```
SELECT *
FROM users
WHERE id > 3
ORDER BY id ASC
LIMIT 3;
```

Result:

|id|name|
|---|---|
|4|David|
|5|Emma|
|6|Frank|

Instead of skipping the first 3 records, we ask the database to return records after the last record we received.

That's the main idea behind Keyset Pagination.
^q-4mtz

## Keyset Pagination vs. Offset Pagination #card

There are two common pagination techniques.

**Offset Pagination**

Uses `OFFSET` to skip records:

```
SELECT *
FROM users
ORDER BY id
LIMIT 3 OFFSET 3;
```

This means:

> Skip the first 3 records and return the next 3.

**Keyset Pagination**

Uses a cursor to identify where to continue:

```
SELECT *
FROM users
WHERE id > 3
ORDER BY id
LIMIT 3;
```

This means:

> Return 3 records after ID 3.

|Feature|Offset|Keyset|
|---|---|---|
|Mechanism|OFFSET + LIMIT|Cursor + LIMIT|
|Large datasets|Can become slow|Generally more efficient|
|Insertions between requests|Can cause skipped or duplicated records|More stable|
|Jump to a specific page|Yes|Not directly|
|Implementation|Simpler|Requires cursor management|
^q-ynj3

## Advantages of Keyset Pagination #card

- **Better performance:** The database doesn't need to skip thousands or millions of records for large offsets. With a suitable index, it can seek to the cursor position.
    
- **More stable results:** Inserting or deleting records before the current position is less likely to cause duplicates or skipped records.
    
- **Scalability:** It works well with large datasets.
^q-vbxa
    

## Limitations of Keyset Pagination #card

- You generally cannot jump directly to page 50. You need to navigate through the pages.
    
- You need a consistent sorting order.
    
- The sorting columns should ideally be indexed.
    
- The cursor must contain enough information to identify a unique position.
    

For example, if multiple users have the same `created_at`, using only `created_at` as a cursor can cause problems. You can use both `created_at` and `id` to establish a unique ordering.
^q-r3ns

## Summary

The main difference is:

- **Offset Pagination:** Skip N records and return the next records.
    
- **Keyset Pagination:** Find a specific position using a cursor and return the records after it.
    

Think of Offset Pagination as saying _"skip the first 100 pages"_ and Keyset Pagination as saying _"continue reading from where I stopped."_


---
[[Database]]
[[API]]
[[Scalability]]
