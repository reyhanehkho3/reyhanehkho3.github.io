---
title: TLS (Transport Layer Security)
publish: true
date created: 2026-11-10
tags:
  - backend
flashcards:
  q-vewf: { nid: 1797764575063, hash: 346tdrfi, sync: zhm9ar4c }
  q-rvgy: { nid: 1797764575127, hash: aye798c8, sync: 42qz9saa }
  q-5u6h: { nid: 1797764575176, hash: gtiryz65, sync: hxivqmpr }
  q-2izi: { nid: 1797764575241, hash: 5he9w6h6, sync: w3suerur }
---
## TLS (Transport Layer Security) #card

TLS is a security protocol that encrypts communication between two systems.

Let's say you have:

- PostgreSQL running on a server.
    
- An application connecting to PostgreSQL.
    

Without encryption, network communication may be exposed to interception.
^q-vewf


## What Does TLS Protect? #card

It provides three main security properties:

1. Confidentiality: Others cannot easily read the transmitted data.
    
2. Integrity: Unauthorized changes to transmitted data can be detected.
    
3. Authentication: Certificates can help verify the identity of the server.
^q-rvgy
    

## How TLS Works #card

In simplified terms:

1. The client connects to the server.
    
2. The server presents its digital certificate.
    
3. The client verifies the certificate.
    
4. They negotiate encryption keys.
    
5. They communicate using encrypted data.
^q-5u6h
    

## TLS in PostgreSQL

PostgreSQL supports TLS connections.

You can configure:

```
# postgresql.conf
ssl = on
```

You also configure the server certificate and private key.

On the client side, you can use:

```
psql "host=myserver dbname=mydb user=myuser sslmode=verify-full"
```

`verify-full` verifies the certificate chain and checks that the server hostname matches the certificate.

## TLS vs. Authentication vs. Authorization #card

Important: TLS is not the same as authentication.

- Authentication verifies who is connecting.
    
- TLS protects communication and can authenticate the server.
    
- Authorization determines what the connected user is allowed to do.

---
[[Backend]]
^q-2izi