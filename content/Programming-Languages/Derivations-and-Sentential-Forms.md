---
title: Derivations and Sentential Forms
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-2muz: { nid: 1797765396201, hash: wmmzmkcy, sync: qe9nitn6 }
  q-5i9n: { nid: 1797765396247, hash: rzc3r2h8, sync: vdyt7en9 }
  q-bmtd: { nid: 1797769784396, hash: g5tps9ky, sync: v2fg9ibx }
  q-3ciy: { nid: 1797765396360, hash: 8br4qfgg, sync: pfaxxzna }
  q-ypgw: { nid: 1797765396437, hash: 7d8j2m4q, sync: imqwg9fw }
  q-kikp: { nid: 1797765396513, hash: iq5ctf5e, sync: c2hpz8y3 }
---
## Derivations — اشتقاق #card


**Derivation** یعنی با استفاده‌ی مکرر از Ruleهای Grammar، از Start Symbol به یک رشته برسیم.

در هر مرحله، یک Nonterminal را با یکی از ساختارهایی که Ruleهایش اجازه می‌دهند جایگزین می‌کنیم.

اسلاید این مثال را ارائه کرده است:

```
<program> ⇒ begin <stmt> end
⇒ begin <stmt> end
⇒ begin <var> = <expr> end
⇒ begin a = <expr> end
⇒ begin a = <term> + <term> end
⇒ begin a = <var> + <term> end
⇒ begin a = b + <term> end
⇒ begin a = b + const end
```

بیاییم مسیر را مرحله‌به‌مرحله بخوانیم.

**مرحله ۱:**

```
<program>
```

از Start Symbol شروع می‌کنیم.

**مرحله ۲:**

```
begin <stmt> end
```

ساختار Program را گسترش می‌دهیم.

**مرحله ۳:**

```
begin <var> = <expr> end
```

دستور را به یک انتساب تبدیل می‌کنیم.

**مرحله ۴:**

```
begin a = <expr> end
```

Nonterminal مربوط به متغیر را به `a` تبدیل می‌کنیم.

**مرحله ۵:**

```
begin a = <term> + <term> end
```

Expression را به جمع دو Term تبدیل می‌کنیم.

**مرحله ۶:**

```
begin a = <var> + <term> end
```

Term اول را به یک متغیر تبدیل می‌کنیم.

**مرحله ۷:**

```
begin a = b + <term> end
```

متغیر را به `b` تبدیل می‌کنیم.

**مرحله ۸:**

```
begin a = b + const end
```

Term آخر را به `const` تبدیل می‌کنیم.

در پایان دیگر هیچ Nonterminalای باقی نمانده است.

پس رشته‌ی نهایی:

```
begin a = b + const end
```

یک **Sentence** است، چون تمام نمادهای آن Terminal هستند.

**نکته درباره‌ی اشتقاق اسلاید:**

در متن اسلاید، ابتدا `<program>` به `begin <stmt> end` تبدیل شده است؛ درحالی‌که Rule اسلاید ۹ برای Program از `<stmts>` استفاده می‌کند. همچنین یک مرحله‌ی تکراری در متن اشتقاق وجود دارد.

بنابراین این مثال را به‌عنوان نمایش مفهوم Derivation یاد بگیر، ولی از نظر تطابق دقیق Ruleها با Grammar اسلاید، متن دارای ناهماهنگی است.
^q-2muz

## Sentential Forms و ترتیب اشتقاق

## Sentential Form #card

هر رشته‌ای از نمادها که در هر مرحله‌ی Derivation به دست می‌آید، یک **Sentential Form** است.

برای مثال:

```
<program>
```

یک Sentential Form است.

همچنین:

```
begin <var> = <expr> end
```

یک Sentential Form است.

و در نهایت:

```
begin a = b + const end
```

هم یک Sentential Form است.
^q-5i9n

## Sentence (Derivations) #card

Sentence نوع خاصی از Sentential Form است که فقط Terminal دارد.

یعنی:

- هر Sentence یک Sentential Form است.
    
- اما هر Sentential Form لزوماً Sentence نیست.
    

مثلاً:

```
begin a = <expr> end
```

Sentential Form است، ولی Sentence نیست؛ چون `<expr>` هنوز Nonterminal است.

اما:

```
begin a = b + const end
```

Sentence است؛ چون هیچ Nonterminalای در آن وجود ندارد.
^q-bmtd

## Derivation Order — ترتیب اشتقاق

اسلاید دو نوع ترتیب اشتقاق را معرفی می‌کند.

## Leftmost Derivation #card

در Leftmost Derivation، در هر مرحله **چپ‌ترین Nonterminal** را گسترش می‌دهیم.

مثلاً:

```
<expr> -> <term> + <term>
```

سپس:

```
<term> -> <var>
```

در Leftmost Derivation، ابتدا Term سمت چپ را گسترش می‌دهیم.

مثلاً:

```
<expr>
⇒ <term> + <term>
⇒ <var> + <term>
⇒ a + <term>
⇒ a + const
```

در هر مرحله، چپ‌ترین Nonterminal انتخاب شده است.
^q-3ciy

## Rightmost Derivation #card

در Rightmost Derivation، در هر مرحله **راست‌ترین Nonterminal** را گسترش می‌دهیم.

مثلاً:

```
<expr>
⇒ <term> + <term>
⇒ <term> + const
⇒ <var> + const
⇒ a + const
```

در اینجا ابتدا Term سمت راست را گسترش داده‌ایم.
^q-ypgw

## Derivationهای دیگر #card

اسلاید می‌گوید بعضی Derivationها نه Leftmost هستند و نه Rightmost.

یعنی ممکن است در یک مرحله Nonterminalای را انتخاب کنیم که نه چپ‌ترین و نه راست‌ترین Nonterminal موجود است.

پس تفاوت این سه حالت مربوط به **این است که در هر مرحله کدام Nonterminal را انتخاب می‌کنیم**، نه اینکه حتماً رشته‌ی نهایی متفاوتی تولید شود.

---
[[Syntax&Semantics]]
[[Programming-Languages]]
^q-kikp
