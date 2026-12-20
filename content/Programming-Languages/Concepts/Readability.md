---
title: Readability
publish: true
date created: 2026-12-10
flashcards:
  q-qwr2: { nid: 1797769784596, hash: q57jkjri, sync: wwbub29j }
  q-ving: { nid: 1797765397472, hash: 6gpg6g4s, sync: ina3aiky }
  q-mvbz: { nid: 1797765397560, hash: j34faki2, sync: svtkux4z }
  q-f5ef: { nid: 1797765397635, hash: 8vyycgbw, sync: g8ps8hg6 }
  q-dgiv: { nid: 1797765397710, hash: 4m48be5v, sync: f3ztii9s }
---
## Readability #card

the ease with which programs can be read and understood. Because ease of maintenance is determined in large part by the
readability of programs, readability became an important measure of the quality of programs and programming languages.

Readability must be considered in the context of the problem domain. For example, if a program that describes a computation is written in a language not designed for such use, the program may be unnatural and convoluted, making it unusually difficult to read.
^q-qwr2

## Overall Simplicity #card

The overall simplicity of a programming language strongly affects its readability. A language with a large number of basic constructs is more difficult to learn than one with a smaller number. Programmers who must use a large language often learn a subset of the language and ignore its other features. This learning pattern is sometimes used to excuse the large number
of language constructs, but that argument is not valid. Readability problems occur whenever the program’s author has learned a different subset from that subset with which the reader is familiar.

A second complicating characteristic of a programming language is feature multiplicity—that is, having more than one way to accomplish a particular operation.

A third potential problem is operator overloading, in which a single operator symbol has more than one meaning. An even more extreme example of program confusion would be a user
defining + between two vector operands to mean the difference between their respective first elements.

Simplicity in languages can, of course, be carried too far. This very simplicity, however, makes assembly language programs less readable. Because they lack more complex control statements, program structure is less obvious; because the statements are simple, far more of them are required than in equivalent programs in a high-level language.
These same arguments apply to the less extreme case of high-level languages with inadequate control and data-structuring constructs.
^q-ving


## Orthogonality #card
Orthogonality in a programming language means that a relatively small set of primitive constructs can be combined in a relatively small number of ways to build the control and data structures of the language. Furthermore, every possible combination of primitives is legal and meaningful. For example, consider data types. Suppose a language has four primitive data types (integer, float, double, and character) and two type operators (array and
pointer). If the two type operators can be applied to themselves and the four primitive data types, a large number of data structures can be defined.

Orthogonality follows from a symmetry of relationships among
primitives. A lack of orthogonality leads to exceptions to the rules of the language. For example, in a programming language that supports pointers, it should be possible to define a pointer to point to any specific type defined in the language. However, if pointers are not allowed to point to arrays, many potentially useful user-defined data structures cannot be defined.

Orthogonality is closely related to simplicity: The more orthogonal the design of a language, the fewer exceptions the language rules require. Fewer exceptions mean a higher degree of regularity in the design, which makes the language easier to learn, read, and understand. Anyone who has learned a significant part of the English language can testify to the difficulty of learning its many rule exceptions (for example, i before e except after c).


extreme form of orthogonality leads to unnecessary complexity.


Furthermore, because languages require a large number of primitives, a high degree of orthogonality results in an explosion of combinations. So, even if the combinations are simple, their sheer numbers lead to complexity.
Simplicity in a language, therefore, is at least in part the result of a
combination of a relatively small number of primitive constructs and a limited use of the concept of orthogonality.

Some believe that functional languages offer a good combination of simplicity and orthogonality. A functional language, such as Lisp, is one in which computations are made primarily by applying functions to given parameters. In contrast, in imperative languages such as C, C++, and Java, computations are usually specified with variables and assignment statements.
Functional languages offer potentially the greatest overall simplicity, because they can accomplish everything with a single construct, the function call, which can be combined simply with other function calls. This simple elegance is the reason why some language researchers are attracted to functional languages as the primary alternative to complex nonfunctional languages such as Java. Other factors, the most important of which is probably efficiency, however, have prevented functional languages from becoming more widely used.
^q-mvbz


## Data Types #card
The presence of adequate facilities for defining data types and data structures in a language is another significant aid to readability. Like boolean instead of 1 and 0.
^q-f5ef


## Syntax Design #card
The syntax, or form, of the elements of a language has a significant effect on the readability of programs.
- special words.
- Form and meaning.
  
---
[[Concepts]]
^q-dgiv