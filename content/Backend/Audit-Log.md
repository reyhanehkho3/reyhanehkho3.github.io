---
title: Audit Log
publish:
date created: 2026-09-11
tags:
  - log
flashcards:
  q-jxie: { nid: 1797764600764, hash: jp6w4wrz, sync: raxmegfp }
  q-i9fy: { nid: 1797764600827, hash: sfxyiibr, sync: g4yvn2d5 }
  q-bpb4: { nid: 1797764600889, hash: xf43fupc, sync: b8mh34e4 }
  q-n6rs: { nid: 1797764600957, hash: n2kfetnz, sync: 2mhzgv4y }
  q-w5be: { nid: 1797764601002, hash: hcbtdsy2, sync: 5agy66d3 }
  q-3gvc: { nid: 1797764601053, hash: bye4zszk, sync: 3hx7p8b3 }
  q-ma2z: { nid: 1797764601130, hash: ktvu7nwj, sync: ec6d4tsp }
  q-hrb5: { nid: 1797764601200, hash: cgamg9gk, sync: pvgbyik2 }
---
## Audit Log #card

An **audit log** is a record of **important actions performed in your system**.

Think of it as the application's **history book**:

> **Who did what, to which resource, when, and what happened?**

> [!example] Example
> Suppose an admin deletes a user.
>
> Your normal application log might say:
>
> ```text
> INFO User deleted successfully
> ```
>
> An **audit log** contains much more context:
>
> ```text
> Actor:       user 42
> Action:      DELETE_USER
> Target:      user 87
> Time:        2026-09-11 13:20:15
> Result:      SUCCESS
> IP:          192.168.1.20
> ```
>
> So later you can answer:
>
> > "Who deleted user 87?"

---
^q-jxie

## Audit Log vs. Normal Log #card

This distinction is important.

**Normal application log:**

Used mainly for **debugging and monitoring**.

```text
INFO Task created
ERROR Database connection failed
WARN Request took 3 seconds
```

**Audit log:**

Used for **tracking important actions and accountability**.

```text
User 42
→ changed User 87's role
→ from USER to ADMIN
→ at 13:20
```

Think:

```text
Application logs → "What is the system doing?"

Audit logs       → "Who did what?"
```

---
^q-i9fy

## What Should an Audit Log Contain? #card

A typical audit record might have:

```text
id
actor_id
action
resource_type
resource_id
timestamp
result
metadata
```

> [!example] Example
> ```json
> {
>   "id": 1523,
>   "actor_id": 42,
>   "action": "UPDATE_USER_ROLE",
>   "resource_type": "USER",
>   "resource_id": 87,
>   "timestamp": "2026-09-11T13:20:15Z",
>   "result": "SUCCESS",
>   "metadata": {
>     "oldRole": "USER",
>     "newRole": "ADMIN"
>   }
> }
> ```

---
^q-bpb4

## What Actions Should Be Audited? #card

Usually **security-sensitive or important business actions**.

For example:

**User management:**

```text
CREATE_USER
DELETE_USER
DEACTIVATE_USER
ACTIVATE_USER
CHANGE_USER_ROLE
```

**Authentication:**

```text
LOGIN_SUCCESS
LOGIN_FAILURE
LOGOUT
PASSWORD_CHANGED
```

**Projects:**

```text
CREATE_PROJECT
DELETE_PROJECT
ADD_PROJECT_MEMBER
REMOVE_PROJECT_MEMBER
```

**Tasks:**

```text
CREATE_TASK
DELETE_TASK
ASSIGN_TASK
CHANGE_TASK_STATUS
```

---
^q-n6rs

## Audit Logs Are Often Append-Only #card

This is a very important concept.

Suppose:

```text
User 42 deleted User 87
```

You don't want someone to simply modify that audit record afterward.

So audit logs are commonly designed as:

```text
INSERT → INSERT → INSERT → INSERT
```

rather than:

```text
INSERT
UPDATE
DELETE
```

In other words:

> **You add new audit events, but don't modify old ones.**

> [!example] Example
> ```text
> 1. User 42 → created project
> 2. User 42 → added user 87
> 3. User 87 → changed task status
> 4. Admin 5 → removed user 87
> ```
>
> The history remains.

---
^q-w5be

## Where Does the Audit Log Live? #card

It can be stored in a database.

For example, PostgreSQL:

```text
users
projects
tasks
audit_logs
```

An `audit_logs` table might look like:

```text
audit_logs
────────────────────────────
id
actor_id
action
resource_type
resource_id
timestamp
metadata
```

---
^q-3gvc

## Audit Log in Backend Flow #card

Imagine:

```http
DELETE /api/users/87
```

The flow could be:

```text
Frontend
   ↓
HTTP Request
   ↓
Authentication
   ↓
Authorization
   ↓
Controller
   ↓
Service
   ↓
Delete user
   ↓
Create audit log
   ↓
HTTP Response
```

The database might perform:

```text
DELETE FROM users WHERE id = 87

INSERT INTO audit_logs (...)
```

Ideally, if both operations must succeed together, you can put them in a **transaction**:

```text
BEGIN

Delete user 87

Create audit record

COMMIT
```

If something fails:

```text
ROLLBACK
```

---
^q-ma2z

## Audit Log vs. Logging #card

A simple comparison:

| Application Log                   | Audit Log             |                        |
| --------------------------------- | --------------------- | ---------------------- |
| Main purpose                      | Debug/monitor         | Accountability/history |
| Example                           | Database query failed | Admin deleted user     |
| Usually temporary?                | Often                 | Usually long-lived     |
| Important history?                | Not necessarily       | Yes                    |
| Who did it?                       | Sometimes             | Usually                |
| Append-only?                      | Not necessarily       | Commonly               |
| Used for security investigations? | Sometimes             | Very often             |

**One important rule:**

Don't confuse:

```text
"Something happened"
```

with:

```text
"Someone performed an important action"
```

For example:

```text
INFO: GET /api/tasks took 200ms
```

→ **application log**

But:

```text
User 42 assigned Task 15 to User 87
```

→ **audit log**

A good mental model is:

> **Logs tell you what the system was doing. Audit logs tell you what important actions people/systems performed.**


---
[[Backend]]
[[My-Journey-In-Codeless]]
[[PostgreSQL]]
^q-hrb5
