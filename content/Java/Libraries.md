---
title: Libraries
publish: true
date created: 2026-08-01
tags:
  - java
flashcards:
  q-2j9n: { nid: 1797765404000, hash: kmzq345v, sync: uivkx5nm }
  q-i4fk: { nid: 1797765404046, hash: ra5ihkwi, sync: etq5kip6 }
  q-y6ns: { nid: 1797765404095, hash: br9pgzte, sync: wem5gx28 }
  q-qk3u: { nid: 1797765404146, hash: xvzajivn, sync: fp6qwzji }
  q-urqs: { nid: 1797765404220, hash: 7v75xbc4, sync: bbs8be4b }
---
## Lombok #card

- Reduces repeated codes by adding Annotations. Auto generating:
	- Getter
	- Setter
	- Constructor
	- equals
	- hashCode
	- toString
- Installing in Maven:
	```XML
	<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.30</version>
    <scope>provided</scope>
	</dependency>
	```
^q-2j9n
## Apache Commons Lang #card

- Helper for working with strings and numbers and objects.
- Examples:
	- checking if the string is empty or not.
	- reversing, reducing and replacing in strings.
	- working with numbers and converting.
- install in Maven:
```XML
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.12.0</version>
</dependency>

```
^q-i4fk

## Gson #card

- Converting JSON into Java and vice versa.
- Install in Maven
```XML
<dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
    <version>2.10.1</version>
</dependency>

```
- what is سریال سازی و دسریال سازی?
^q-y6ns

## Logback #card

- Advance Log. Like saving logs in file or database.
- Install in Maven:
```XML
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.14</version>
</dependency>

```
^q-qk3u

## Picocli #card
- Creating CLI tools and auto-generating documents.
- install in Maven:
```XML
<dependency>
    <groupId>info.picocli</groupId>
    <artifactId>picocli</artifactId>
    <version>4.7.5</version>
</dependency>

```



---
[[Java]]
^q-urqs