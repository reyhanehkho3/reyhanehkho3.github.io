---
title: Encapsulation
publish: true
date created: 2026-05-24
flashcards:
  q-7fs6: { nid: 1797769785871, hash: ke44u8gy, sync: 99ycdruk }
  q-b7ur: { nid: 1797765404879, hash: t9w8ga6z, sync: qy9epuss }
  q-4gdb: { nid: 1797765404922, hash: 5gvmtsfa, sync: ht6uk2uj }
  q-iyws: { nid: 1797765404986, hash: 7vs5dqdr, sync: gbypq3rh }
  q-zgi9: { nid: 1797765405061, hash: zpv94ukt, sync: 39r4w8xh }
---
## Encapsulation (Java) #card

In java we have 4 modifiers to manage access.
^q-7fs6
## public #card
Visible for all classes.
^q-b7ur

## private #card
Only visible to the class it's in.
^q-4gdb

## default #card
Only visible to the class and package it's in.
^q-iyws

## protected #card
Only visible to the classes of that package and the classes that inherit from it.
```java
class A{
	protected String str = "Hello";
}
class B{
	a = new A();
	System.out.print(a.str);
}
```
But this wouldn't work because we can't get access to str.


---
[[Java]]
[[OOP]]
^q-zgi9
