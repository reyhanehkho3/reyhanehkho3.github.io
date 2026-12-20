---
title: Cursor
publish: true
date created: 2026-12-16
tags:
  - backend
  - Sah
flashcards:
  q-sfca: { nid: 1797764597068, hash: swvcxvv4, sync: svxe88hh }
  q-hqn4: { nid: 1797764597128, hash: y44z5sg9, sync: t57vmk4i }
  q-icnm: { nid: 1797764597179, hash: 7pd5xwrq, sync: uxr3anmt }
  q-9h6h: { nid: 1797764597266, hash: zbjzt27x, sync: 8v73gpjj }
---
## Cursor (Keyset Pagination) #card

In **Keyset Pagination**, a **cursor** is a value (or set of values) that identifies the position of the last record you've received. It tells the database where to continue fetching records from the next time you request a page.

Let's break it down.

**1. Why do we need a cursor?**

Imagine we have a `users` table:

|id|name|
|---|---|
|1|Alice|
|2|Bob|
|3|Charlie|
|4|David|
|5|Emma|
|6|Frank|

You want to fetch 3 users per page.

With the first request:

```
SELECT * FROM users
ORDER BY id
LIMIT 3;
```

Result:

```
1. Alice
2. Bob
3. Charlie
```

Now, how does the database know where to continue?

We use the last record's `id` (`3`) as the **cursor**.

**2. How does the cursor work?**

The next request includes the cursor:

```
SELECT * FROM users
WHERE id > 3
ORDER BY id
LIMIT 3;
```

Result:

```
4. David
5. Emma
6. Frank
```

Here, `3` is the cursor.

It tells the database:

> Give me the next records after the record whose ID is 3.

The next cursor will be `6`, because Frank is the last record returned.
^q-sfca

## Cursor in an API Response #card

A typical API response might look like this:

```
{
  "data": [
    { "id": 1, "name": "Alice" },
    { "id": 2, "name": "Bob" },
    { "id": 3, "name": "Charlie" }
  ],
  "next_cursor": 3,
  "has_more": true
}
```

The client sends `next_cursor` in the next request:

```
GET /users?limit=3&cursor=3
```

The backend uses that cursor to construct the next database query.
^q-hqn4

## Multi-Column Cursor Sorting #card

Sometimes, one column isn't enough to identify a unique position.

For example:

```
SELECT *
FROM users
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

In this case, the cursor needs two values:

- `created_at`
    
- `id`
    

The next query would be:

```
SELECT *
FROM users
WHERE (created_at, id) < ('2026-12-15 10:00:00', 42)
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

We use both values to make sure pagination continues from exactly the right position.
^q-icnm

## Cursor vs. Offset #card

|Offset Pagination|Keyset Pagination|
|---|---|
|Uses `OFFSET` and `LIMIT`|Uses a cursor and `LIMIT`|
|Skips a number of records|Continues after a specific position|
|Can become slower for large offsets|Generally more efficient for large datasets|
|Can be affected by inserted/deleted records between pages|More stable when records are inserted or deleted|

**Key takeaway:**

**A cursor is a bookmark that remembers where you stopped in a dataset.**

In Keyset Pagination:

1. Fetch the first page.
    
2. Take the sorting value(s) of the last record.
    
3. Use those values as the cursor.
    
4. Send the cursor with the next request.
    
5. Fetch records after (or before) that position.
    

The cursor doesn't have to be just an ID. It can contain one or multiple values depending on the columns used for sorting.


---
[[Keyset-pagination]]
[[Backend]]
^q-9h6h