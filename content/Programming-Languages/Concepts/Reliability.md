---
title: Reliability
publish: true
date created: 2026-12-10
flashcards:
  q-6ubv: { nid: 1797769784523, hash: 3qdberiv, sync: 4ys4sdmx }
  q-3d4d: { nid: 1797765397121, hash: 6ri9gfy3, sync: 3gfxqnru }
  q-fxuk: { nid: 1797765397174, hash: sv9sgcs8, sync: xrb3cdrp }
  q-tdkh: { nid: 1797765397229, hash: eq6wta3g, sync: v3xvy9q2 }
  q-n3jn: { nid: 1797765397286, hash: 3syhw4nn, sync: rghbgviw }
---
## Reliability #card

A program is said to be reliable if it performs to its specifications under all conditions.
^q-6ubv

## Type Checking #card
Type checking is simply testing for type errors in a given program, either by the compiler or during program execution. Type checking is an ​important factor in language reliability. Because run-time type checking is expensive, compile-time type checking is more desirable. Furthermore, the earlier errors in programs are detected, the less expensive it is to make the required repairs.
^q-3d4d

## Exception Handling #card
The ability of a program to intercept run-time errors (as well as other unusual conditions detectable by the program), take corrective measures, and then continue is an obvious aid to reliability.
^q-fxuk

## Aliasing #card
Loosely defined, aliasing is having two or more distinct names in a program that can be used to access the same memory cell. It is now generally accepted that aliasing is a dangerous feature in a programming language. Most programming languages allow some kind of aliasing—for example, two pointers (or references) set to point to the same variable, which is possible in most languages. In such a program, the programmer must always remember that changing the value pointed to by one of the two changes the valuereferenced by the other.
^q-tdkh



## Readability and Writability #card
Both readability and writability influence reliability. A program written in a language that does not support natural ways to express the required algorithms will necessarily use unnatural approaches. Unnatural approaches are less likely to be correct for all possible situations. The easier a program is to write, the more likely it is to be correct. Readability affects reliability in both the writing and maintenance phases of the life cycle. Programs that are difficult to read are difficult both to write and to modify.

---
[[Concepts]]
^q-n3jn