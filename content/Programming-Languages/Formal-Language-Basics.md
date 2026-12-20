---
title: Formal Language Basics (Language, Sentence, Lexeme, Token)
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-qv8k: { nid: 1797765394336, hash: sey3thnm, sync: 3xbh2zt9 }
  q-j6rn: { nid: 1797765394410, hash: f87b59z9, sync: 4t2zqad7 }
  q-d59a: { nid: 1797765394482, hash: zyhvqrc9, sync: 427drknx }
  q-9wfp: { nid: 1797765394553, hash: 4g9b5z6c, sync: a6tds8dt }
  q-8keh: { nid: 1797765394610, hash: qt4tuk7u, sync: wxmz67vd }
---
## چرا باید Syntax و Semantics زبان را تعریف کنیم؟ #card

اسلاید سه گروه را معرفی می‌کند:

**Other Language Designers**

طراحان زبان‌های دیگر؛ برای اینکه بتوانند زبان ما را درک کنند، با آن مقایسه کنند یا از ایده‌هایش استفاده کنند.)

**Implementors**

پیاده‌سازان زبان، مثل نویسندگان کامپایلر؛ آن‌ها باید بدانند چه چیزی را باید تشخیص دهند و چگونه آن را اجرا یا ترجمه کنند.)

**Programmers**

برنامه‌نویسان؛ کاربران زبان که باید بدانند چگونه کد معتبر بنویسند و کدشان چه معنایی دارد.
^q-qv8k

## زبان چیست؟

## Language #card

> A language is a set of sentences.

یعنی زبان مجموعه‌ای از جمله‌هاست.

در زبان برنامه‌نویسی، منظور از جمله، عبارت یا دستور معتبری است که طبق قواعد زبان ساخته شده باشد.
^q-j6rn

## Sentence #card

> A sentence is a string of characters over some alphabet.

یعنی جمله رشته‌ای از کاراکترهاست که از یک الفبا ساخته شده است.

مثلاً اگر الفبای زبان شامل این نمادها باشد:

```
a b c + = ;
```

یک رشته می‌تواند این باشد:

```
a+b;
```

البته هر رشته‌ای که از الفبای زبان ساخته شده باشد، لزوماً جمله‌ی معتبر زبان نیست.

برای مثال:

```
a++=b;
```

ممکن است از کاراکترهای مجاز ساخته شده باشد، اما طبق قواعد زبان معتبر نباشد.
^q-d59a

## Lexeme #card

> The lowest level syntactic unit of a language.

Lexeme کوچک‌ترین واحد قابل‌تشخیص در ساختار نحوی زبان است.

مثال‌های اسلاید:

```
*
sum
begin
```

در کد زیر:

```
sum = a + 5;
```

Lexemeها عبارت‌اند از:

```
sum
=
a
+
5
;
```

یعنی هر بخش واقعی و مشخصی که در کد نوشته شده است.
^q-9wfp

## Token #card

> A category of lexemes.

Token دسته یا نوع Lexeme است.

برای مثال، این Lexemeها:

```
sum
count
result
```

همگی می‌توانند از نوع Token زیر باشند:

```
identifier
```

یعنی Identifier نام نوع یا دسته است، درحالی‌که `sum` یک Lexeme مشخص از آن دسته است.

برای روشن شدن تفاوت:

|مفهوم|مثال|معنی|
|---|---|---|
|Token|`identifier`|دسته‌ی شناسه‌ها|
|Lexeme|`sum`|شناسه‌ی مشخص در کد|
|Token|`operator`|دسته‌ی عملگرها|
|Lexeme|`+`|عملگر مشخص|

یک نکته‌ی مهم: در عمل، Token ممکن است علاوه بر نوع، مقدار یا ویژگی‌هایی هم داشته باشد؛ اما در این اسلاید تمرکز روی تفاوت «دسته» و «نمونه‌ی واقعی» است.

---
[[Syntax&Semantics]]
[[Programming-Languages]]
^q-8keh
