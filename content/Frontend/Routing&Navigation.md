---
title: Routing and Navigation
publish:
date created: 2026-09-10
tags:
  - frontend
  - basic
flashcards:
  q-uimj: { nid: 1797765412024, hash: 9wck863i, sync: xaubbqyz }
  q-irqj: { nid: 1797765412077, hash: rmy2h9xb, sync: 8jicjtnw }
  q-qend: { nid: 1797765412137, hash: reme4wcu, sync: t4t5fyyn }
  q-huh5: { nid: 1797765412211, hash: dzrsjcmh, sync: v5j8kv7t }
---
## Routing #card

Routing determines:

> **Which UI should appear for a particular URL?**

For example:

```
/tasks
/users
/settings
/profile
```

Your frontend router maps URLs to components.

```
/tasks
   ↓
TaskPage

/users
   ↓
UsersPage

/settings
   ↓
SettingsPage
```

---
^q-uimj

## Dynamic routes #card

A route where part of the URL changes.

For example:

```
/users/123
/users/456
/users/789
```

You don't create three routes.

You create:

```
/users/:id
```

Then:

```
/users/123
      ↓
id = 123
```

You can use that ID to fetch:

```
GET /api/users/123
```
^q-irqj

## Protected routes #card

Some pages should only be accessible to authenticated users.

For example:

```
/dashboard
```

requires login.

Conceptually:

```
User visits /dashboard
        ↓
Is authenticated?
    /       \
  Yes       No
   ↓         ↓
Dashboard   Login
```

You can also have authorization:

```
/admin
```

might require:

```
role = ADMIN
```
^q-qend

## State through the URL #card

The URL can contain useful application state.

For example:

```
/tasks?status=done
```

means:

```
status = done
```

Or:

```
/products?page=3
```

means:

```
page = 3
```

This is useful because URLs are:

- bookmarkable
- shareable
- refresh-safe
- browser-history friendly

For example, you can send someone:

```
/tasks?status=done
```

and they see the same filter.


---
[[Frontend]]
[[My-Journey-In-Codeless]]
^q-huh5