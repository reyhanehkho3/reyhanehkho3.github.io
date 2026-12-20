---
title: Formal Methods of Describing Syntax
publish: true
date created: 2026-12-11
flashcards:
  q-ud7q: { nid: 1797765399224, hash: pgg3mbq5, sync: dk5ismsp }
  q-es3c: { nid: 1797765399276, hash: v9uriu7h, sync: ijz3hdew }
---
This section discusses the formal language-generation mechanisms, usually
called grammars, that are commonly used to describe the syntax of
programming languages.

## Backus-Naur Form and Context-Free Grammars

## Context-Free Grammars #card
Two of these grammar classes,
named context-free and regular, turned out to be useful for describing the
syntax of programming languages. The forms of the tokens of programming
languages can be described by regular grammars. The syntax of whole
programming languages, with minor exceptions, can be described by context-
free grammars.

BNF is a natural notation for describing syntax.

It is remarkable that BNF is nearly identical to Chomsky’s generative devices
for context-free languages, called context-free grammars. In the remainder
of the chapter, we refer to context-free grammars simply as ​grammars. ​-
Furthermore, the terms BNF and grammar are used interchangeably.
^q-ud7q

## BNF Fundamentals #card
A metalanguage is a language that is used to describe another language.
BNF is a metalanguage for programming languages.

BNF uses abstractions for syntactic structures. 

The text on the left side of the arrow, which is aptly called the left-hand side
(LHS), is the abstraction being defined. The text to the right of the arrow is
the definition of the LHS. It is called the right-hand side (RHS) and consists
of some mixture of tokens, lexemes, and references to other abstractions.
(Actually, tokens are also abstractions.) Altogether, the definition is called a
rule, or production.

The abstractions in a BNF description, or grammar, are often called
nonterminal symbols, or simply nonterminals, and the lexemes and tokens
of the rules are called terminal symbols, or simply terminals. A BNF
description, or grammar, is a collection of rules.

Nonterminal symbols can have two or more distinct definitions, representing
two or more possible syntactic forms in the language. Multiple definitions
can be written as a single rule, with the different definitions separated by the
symbol |, meaning logical OR.

Although BNF is simple, it is sufficiently powerful to describe nearly all of
the syntax of programming languages. In particular, it can describe lists of
similar constructs, the order in which different constructs must appear, and
nested structures to any depth, and even imply operator precedence and
operator associativity.
^q-es3c

## Describing Lists
