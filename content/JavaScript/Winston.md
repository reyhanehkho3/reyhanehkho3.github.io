---
title: Winston
publish: true
date created: 2026-09-17
tags:
  - nodejs

  - javascript


  - Nitros
flashcards:
  q-3k4b: { nid: 1797765405351, hash: kwqp43wq, sync: supww72s }
  q-jpdn: { nid: 1797765405411, hash: p239ehre, sync: igjhc2e5 }
  q-7xyw: { nid: 1797765405471, hash: ktb4pbue, sync: 2thvjmcy }
  q-4xcf: { nid: 1797765405523, hash: 7cb45zt4, sync: ur8zzwnn }
  q-d5ns: { nid: 1797765405571, hash: 5d2nshtm, sync: mz2vcqm3 }
---
## Winston #card

**Winston** is a **logging library for Node.js**. It is used to record what is happening inside your application.

For example, instead of:

```ts
console.log("User logged in");
```

you can use Winston:

```ts
logger.info("User logged in");
```
^q-3k4b

## Why Use Winston? #card

The main advantage is that Winston gives you a structured and configurable logging system.

```text
Your application
       │
       ▼
     Winston
       │
       ├── Console
       ├── Log file
       ├── Database
       └── External logging system
```
^q-jpdn

## Winston Log Levels #card

Winston supports different severity levels:

```ts
logger.error("Database connection failed");
logger.warn("Login attempt failed");
logger.info("User logged in");
logger.debug("Request payload: ...");
```

This lets you distinguish between normal application activity and problems.
^q-7xyw

## Logging to Files #card

You can configure Winston to save logs:

```text
logs/
├── error.log
└── combined.log
```

For example:

```ts
new winston.transports.File({
  filename: "logs/error.log",
  level: "error"
})
```

So errors can be persisted rather than disappearing when the terminal closes.
^q-4xcf

## Winston vs. console.log #card

|`console.log`|Winston|
|---|---|
|Simple|Configurable|
|Mainly console|Console, files, external systems, etc.|
|No standard log levels by default|`error`, `warn`, `info`, `debug`, etc.|
|Harder to manage in production|Designed for production logging|
|Basic formatting|Structured/custom formatting|
^q-d5ns

## Winston in a NestJS Application

Since you've been working with **NestJS**, Winston is particularly relevant. You can use it as the application's logger:

```text
NestJS application
       │
       ▼
     Winston
       │
       ├── Console logs
       ├── Error logs
       └── Log files / monitoring system
```

So, in one sentence:

> **Winston is used to create, format, store, and manage application logs in Node.js applications.**


---
[[JavaScript]]
[[My-Journey-In-Codeless]]