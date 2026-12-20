---
title: BNF (Backus-Naur Form)
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-fvtb: { nid: 1797765399922, hash: 6dxyibd9, sync: ab9ej5v7 }
  q-vcuh: { nid: 1797765399970, hash: iigc5pm9, sync: qqea5m44 }
  q-7q5m: { nid: 1797765400021, hash: mxfm69kj, sync: 7z3z3bah }
  q-jr58: { nid: 1797765400072, hash: cyev9fyw, sync: y23jwfyf }
  q-wcnd: { nid: 1797765400120, hash: sdcmt6b5, sync: y8yjxf4j }
  q-xuw9: { nid: 1797765400172, hash: fk5r82rm, sync: ge3rpsk3 }
  q-7z6d: { nid: 1797765400223, hash: 686rcfqi, sync: chzsjdtp }
---
## BNF چیست؟ #card

## BNF Origins #card

BNF مخفف عبارت زیر است:

**Backus–Naur Form**

این روش توسط John Backus و Peter Naur برای توصیف Syntax زبان Algol 58/60 معرفی شد.

اسلاید می‌گوید:

> BNF = Context-Free Grammars

یعنی BNF در این درس به‌عنوان روشی برای نوشتن Grammarهای مستقل از متن معرفی می‌شود.
^q-fvtb

## Metalanguage #card

BNF یک Metalanguage است.

Metalanguage یعنی:

> زبانی که برای توصیف یک زبان دیگر استفاده می‌شود.

مثلاً زبان برنامه‌نویسی C را در نظر بگیر.

ما می‌توانیم با BNF قواعد Syntax زبان C را توصیف کنیم.

پس:

- C زبان مورد توصیف است.
    
- BNF زبان توصیف‌کننده است.
    

به زبان ساده، BNF خودش برنامه‌ی C نیست؛ بلکه ابزاری برای تعریف ساختار برنامه‌های C است.
^q-vcuh

## Nonterminalها در BNF

## BNF Nonterminals #card

در BNF از Abstractionها استفاده می‌کنیم تا دسته‌ای از ساختارهای نحوی را نمایش دهیم.

این Abstractionها را **Nonterminal Symbols** هم می‌نامند.

مثلاً:

```
<while_stmt> -> while ( <logic_expr> ) <stmt>
```

بیاییم این قانون را قسمت‌به‌قسمت بررسی کنیم.

قانون BNF

`→ while ( )`

توضیح اجزای قانون

|   |   |
|---|---|
|`&lt;while_stmt&gt;`|Nonterminal سمت چپ؛ چیزی که می‌خواهیم تعریف کنیم.|
|`while`|Terminal؛ کلمه‌ای که در خروجی ظاهر می‌شود.|
|`(` و `)`|Terminal؛ پرانتزهای واقعی دستور.|
|`&lt;logic_expr&gt;`|Nonterminal؛ یک عبارت منطقی که قواعد خودش را دارد.|
|`&lt;stmt&gt;`|Nonterminal؛ یک دستور که قواعد خودش را دارد.|

این قانون می‌گوید:

یک `while_stmt` باید از کلمه‌ی `while`، یک عبارت منطقی داخل پرانتز و سپس یک دستور تشکیل شود.

برای مثال، یک رشته‌ی سازگار با این ساختار می‌تواند چنین باشد:

```
while (x < 10) x = x + 1;
```

البته اعتبار کامل این مثال به قواعد تعریف‌شده برای `<logic_expr>` و `<stmt>` هم وابسته است.
^q-7q5m

## قواعد BNF و ساخت لیست‌ها

## BNF Rules & Lists #card

هر Rule در BNF دو بخش دارد:

ساختار یک Rule

`&lt;LHS&gt; → RHS`

**LHS — Left-Hand Side**

بخش سمت چپ؛ Nonterminalای که می‌خواهیم تعریف کنیم.

**RHS — Right-Hand Side**

بخش سمت راست؛ ساختاری که Nonterminal سمت چپ می‌تواند به آن تبدیل شود.

یک Grammar مجموعه‌ای متناهی و غیرتهی از Ruleهاست.
^q-jr58

## Terminal و Nonterminal #card

در Ruleها می‌توانیم از دو نوع نماد استفاده کنیم:

**Terminal:** نمادی که در رشته‌ی نهایی ظاهر می‌شود؛ مثل:

```
while
+
=
;
```

**Nonterminal:** نمادی که با قواعد Grammar تعریف می‌شود؛ مثل:

```
<stmt>
<expr>
<var>
```

معمولاً Nonterminalها را داخل زاویه‌پرانتز می‌نویسیم تا از Terminalها قابل‌تشخیص باشند.
^q-wcnd

## Alternative RHS — چند انتخاب #card

یک Nonterminal می‌تواند چند ساختار مختلف داشته باشد.

مثلاً:

```
<stmt> -> <single_stmt> | begin <stmt_list> end
```

علامت `|` به معنی OR یا «یا» است.

پس این Rule می‌گوید:

یک `<stmt>` می‌تواند یکی از این دو شکل باشد:

1. یک `<single_stmt>`
    
2. کلمه‌ی `begin`، سپس یک `<stmt_list>` و در پایان `end`
    

بنابراین `|` به معنی این نیست که هر دو بخش باید هم‌زمان ظاهر شوند؛ بلکه نشان‌دهنده‌ی انتخاب بین چند گزینه است.
^q-xuw9

## Recursive Lists — لیست‌های بازگشتی #card

اسلاید می‌گوید لیست‌های نحوی با Recursion توصیف می‌شوند.

مثال:

```
<ident_list> -> ident | ident, <ident_list>
```

این Rule دو حالت دارد:

- یک لیست می‌تواند فقط یک `ident` داشته باشد.
    
- یا یک `ident`، سپس کاما و سپس یک `<ident_list>` دیگر داشته باشد.
    

با استفاده از این قانون می‌توانیم لیست‌هایی با طول‌های مختلف بسازیم.

مثلاً:

```
a
```

یا:

```
a, b
```

یا:

```
a, b, c
```

یا:

```
a, b, c, d
```

**Recursion چگونه لیست را می‌سازد؟**

برای تولید:

```
a, b, c
```

می‌توانیم به‌صورت مفهومی از این مسیر استفاده کنیم:

```
<ident_list>
⇒ ident, <ident_list>
⇒ ident, ident, <ident_list>
⇒ ident, ident, ident
```

در اینجا باید در نهایت به حالت ساده‌ی `ident` برسیم تا Recursion متوقف شود.

این نکته مهم است: در تعریف بازگشتی، باید یک **Base Case** داشته باشیم؛ یعنی حالتی که دیگر ادامه‌ی بازگشت لازم نباشد.
^q-7z6d

## مثال یک Grammar


Grammar اسلاید:

```
<program> -> begin <stmts> end

<stmts> -> <stmts> | <stmts> ; <stmts>

<stmts> -> <var> = <expr>

<var> -> a | b | c | d

<expr> -> <term> + <term> | <term> - <term>

<term> -> <var> | const
```

حالا نقش هر Rule را بررسی کنیم.

**Rule اول:**

```
<program> -> begin <stmts> end
```

یک Program از این ساختار تشکیل می‌شود:

```
begin
    statements
end
```

یعنی برنامه با `begin` شروع می‌شود و با `end` پایان می‌یابد.

**Rule مربوط به `<var>`:**

```
<var> -> a | b | c | d
```

متغیرهای مجاز در این Grammar فقط این چهار مورد هستند:

```
a
b
c
d
```

پس مثلاً `x` در این Grammar به‌عنوان `<var>` تعریف نشده است.

**Rule مربوط به `<expr>`:**

```
<expr> -> <term> + <term> | <term> - <term>
```

یک Expression می‌تواند یکی از دو شکل باشد:

```
term + term
```

یا:

```
term - term
```

**Rule مربوط به `<term>`:**

```
<term> -> <var> | const
```

یک Term می‌تواند یک متغیر یا یک ثابت باشد.

بنابراین، با ترکیب این قواعد می‌توانیم عبارتی مانند زیر بسازیم:

```
a = b + const
```

و آن را داخل ساختار Program قرار دهیم:

```
begin
a = b + const
end
```

**نکته‌ی مهم درباره‌ی متن اسلاید:**

در Rule دوم اسلاید، دقیقاً این نوشته شده است:

```
<stmts> -> <stmts> | <stmts> ; <stmts>
```

این Rule ظاهراً اشکال تایپی دارد؛ چون هر دو گزینه دوباره به `<stmts>` برمی‌گردند و هیچ حالت پایه‌ای برای تولید یک Statement ساده ارائه نمی‌کنند.

احتمالاً منظور اسلاید چیزی شبیه این بوده است:

```
<stmts> -> <stmt> | <stmt> ; <stmts>
```

اما این اصلاح را به‌عنوان متن قطعی اسلاید در نظر نگیر؛ متن ارسال‌شده همان Rule قبلی را دارد. در تعریف Grammar، وجود حالت پایه برای Recursion بسیار مهم است.

---
[[Syntax&Semantics]]
[[Programming-Languages]]
