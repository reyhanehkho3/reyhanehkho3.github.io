---
title: Test
publish: true
date created: 2026-09-11
tags:
  - backend
  - test
---
There are many types of tests in software development. The easiest way to understand them is by looking at **what part of the system they test**.

A common hierarchy is:

```text
                 Tests
                   |
    ┌──────────────┼──────────────┐
    ↓              ↓              ↓
 Unit Tests   Integration    End-to-End
                  Tests          Tests
```

---

# Summary Table

|Test|Tests|Example|
|---|---|---|
|[[Unit-Test\|Unit]]|Small logic|Function calculation|
|[[Integration-Test\|Integration]]|Parts working together|API + DB|
|[[End-to-End-Test\|E2E]]|Full user flow|Register → Login → Dashboard|
|[[API-Test\|API]]|Backend endpoints|POST /login|
|[[Component-Test\|Component]]|UI pieces|Button behavior|
|[[Regression-Test\|Regression]]|Old bugs stay fixed|Login remains working|
|[[Smoke-Test\|Smoke]]|Basic health|App starts|
|[[Sanity-Test\|Sanity]]|Specific fix|Task creation|
|[[Performance-Test\|Performance]]|Speed/capacity|Requests/sec|
|[[Load-Test\|Load]]|Expected traffic|10k users|
|[[Stress-Test\|Stress]]|Beyond limits|100k users|
|[[Security-Test\|Security]]|Vulnerabilities|Auth bypass|
|[[Contract-Test\|Contract]]|API agreement|Frontend/backend schema|
|[[Acceptance-Test\|Acceptance]]|Business requirements|User story works|

For a typical **backend REST API project**, the most important ones to learn first are:

1. **[[Unit-Test|Unit tests]]**
2. **[[Integration-Test|Integration tests]]**
3. **[[API-Test|API tests]]**
4. **[[End-to-End-Test|E2E tests]]**
5. **[[Regression-Test|Regression tests]]**
6. **[[Performance-Test|Performance tests]]** (later)

---
[[Backend]]
[[My-Journey-In-Codeless]]
