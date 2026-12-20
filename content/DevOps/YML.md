---
title: YML
publish: true
date created: 2026-09-11
flashcards:
  q-yj6u: { nid: 1797765418659, hash: smrmi9hu, sync: etmnn4y8 }
  q-ahfn: { nid: 1797765418730, hash: nr7bvg2q, sync: p7wcmier }
  q-xkcy: { nid: 1797765418784, hash: 9kwy2e7a, sync: b5e69jrq }
  q-58cc: { nid: 1797765418854, hash: aaffb9nr, sync: pevuu7gh }
  q-wb9m: { nid: 1797765418926, hash: fhzw37md, sync: cugpik6t }
---
## YAML (YML) #card

**YML** usually means **YAML**, a human-readable format for writing **configuration and structured data**.

YAML files usually end with:

```text
.yml
```

or:

```text
.yaml
```

> [!example] Simple example
> ```yaml
> name: my-app
> version: 1.0
> port: 3000
> debug: true
> ```
>
> This represents structured data:
>
> ```text
> name    → my-app
> version → 1.0
> port    → 3000
> debug   → true
> ```
^q-yj6u

## Why Is YAML Used? #card

It's very common for **configuration**, especially in development and DevOps.

For example, **GitHub Actions** uses YAML:

```yaml
name: Test

on:
  push:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: npm install
      - run: npm test
```

This tells GitHub:

```text
When code is pushed
      ↓
start a Linux machine
      ↓
download the repository
      ↓
install dependencies
      ↓
run tests
```
^q-ahfn

## YAML vs. JSON #card

Both can represent structured data.

JSON:

```json
{
  "name": "my-app",
  "port": 3000,
  "debug": true
}
```

YAML:

```yaml
name: my-app
port: 3000
debug: true
```

YAML is often easier for humans to read and write because it doesn't need `{}`, quotes, and commas everywhere.
^q-xkcy

## YAML Indentation #card

YAML uses **indentation to represent structure**:

```yaml
server:
  host: localhost
  port: 3000
```

means:

```text
server
 ├── host: localhost
 └── port: 3000
```

So you need to be careful with spaces:

```yaml
server:
  host: localhost
```

is different from incorrectly structured indentation.
^q-58cc

## Common Uses of YAML #card

- GitHub Actions → `.github/workflows/test.yml`
    
- Docker Compose → `docker-compose.yml`
    
- Kubernetes → `.yaml` manifests
    
- CI/CD configuration
    
- Application configuration
    
- Infrastructure/DevOps tools
    

**Mental model:**

> **YAML = a human-friendly way to describe structured configuration/data.**


---
[[DevOps]]
[[Docker]]
[[Kubernetes]]
^q-wb9m
