---
title: Parse Tree and Ambiguity
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-q9hz: { nid: 1797765393919, hash: 7nxh3jym, sync: sn466q6y }
  q-p9j6: { nid: 1797765393984, hash: ihkxvgx6, sync: 4bf76mz5 }
---
## Parse Tree #card


Parse Tree یک نمایش سلسله‌مراتبی از Derivation است.

یعنی به جای اینکه فقط مراحل اشتقاق را پشت سر هم بنویسیم، ساختار آن‌ها را به شکل یک درخت نشان می‌دهیم.

در Parse Tree:

- ریشه‌ی درخت معمولاً Start Symbol است.
    
- گره‌های داخلی می‌توانند Nonterminal باشند.
    
- برگ‌ها Terminalها هستند.
    
- فرزندان هر Nonterminal نشان می‌دهند که آن Nonterminal با کدام Rule گسترش یافته است.
    

مثلاً برای رشته‌ی زیر:

```
begin a = b + const end
```

ساختار کلی درخت طبق توضیح اسلاید به این شکل است:

Parse Tree — ساختار مفهومی

`&lt;program&gt;`

`&lt;stmts&gt;`

`&lt;stmt&gt;`

`&lt;var&gt;`

↓

`a`

`=`

`&lt;expr&gt;`

↓

`&lt;term&gt; + &lt;term&gt;`

↓

`b + const`

این نمایش، ساختار کلی‌ای است که در متن اسلاید توصیف شده؛ متن ارسالیِ اسلاید ۱۲ در بخش ادامه‌ی شاخه‌ی expr قطع شده است.

در واقع Parse Tree نشان می‌دهد هر قسمت از رشته‌ی نهایی از کدام Rule ساخته شده است.
^q-q9hz

## Ambiguity — ابهام در Grammar #card

تعریف اسلاید:

> A grammar is ambiguous if it generates a sentential form that has two or more distinct parse trees.

یعنی یک Grammar زمانی **Ambiguous** است که بتواند برای یک رشته‌ی واحد، دو یا چند Parse Tree متفاوت تولید کند.

این مفهوم بسیار مهم است.

فرض کن رشته‌ی زیر را داشته باشیم:

```
a + b * c
```

اگر Grammar مشخص نکند که `*` اولویت بیشتری از `+` دارد، ممکن است دو برداشت مختلف ایجاد شود:

(a+b)\*c 

یا:

a+(b\*c) 

این دو برداشت Parse Treeهای متفاوتی دارند.

در نتیجه Grammar ممکن است Ambiguous باشد.

نکته‌ی مهم: **ابهام مربوط به Grammar و Parse Tree است**؛ صرفاً به این معنا نیست که یک برنامه‌نویس ممکن است کد را بد بفهمد. تعریف رسمی اسلاید این است که یک رشته‌ی واحد، بیش از یک Parse Tree داشته باشد.

---
[[Syntax&Semantics]]
[[Programming-Languages]]
^q-p9j6
