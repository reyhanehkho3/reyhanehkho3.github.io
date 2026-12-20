---
title: Attribute Grammers
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-83yt: { nid: 1797765400372, hash: yrygrp7c, sync: 8c8j9y7n }
  q-smzs: { nid: 1797765400421, hash: db2zznst, sync: 5fwfhi3f }
  q-p9gw: { nid: 1797765400471, hash: 47kbigbz, sync: v45ya4uh }
  q-5v2q: { nid: 1797765400521, hash: yssqyhqn, sync: ewj8cq2z }
  q-jvwe: { nid: 1797765400570, hash: pmkzz583, sync: azez35va }
  q-utk8: { nid: 1797765400621, hash: cy2rqbrc, sync: uemajs43 }
  q-cgh4: { nid: 1797765400689, hash: q64ciq6i, sync: 9fuvjkux }
  q-4wb2: { nid: 1797765400750, hash: ak2w5c45, sync: bhqde52y }
  q-e5xr: { nid: 1797765400796, hash: v44i9ujb, sync: 2w2ut65p }
  q-vpms: { nid: 1797765400845, hash: x8iqsui2, sync: qrmuhau3 }
  q-ec8m: { nid: 1797765400897, hash: 4xcgch72, sync: 7uwx9bxw }
  q-zif5: { nid: 1797765400960, hash: g9ckwypm, sync: q85t6esb }
  q-c68e: { nid: 1797765401037, hash: bvk5w9jx, sync: y7hqf53g }
  q-fjt6: { nid: 1797765401108, hash: cntknue4, sync: w6yauiqu }
  q-n49h: { nid: 1797765401145, hash: 6cra8srx, sync: rxm4gmjn }
  q-uws4: { nid: 1797765401197, hash: fgn3zp9k, sync: z6yjfmz5 }
---
حالا می‌خواهیم ببینیم چطور می‌توانیم با استفاده از Grammar، قواعدی مثل سازگاری نوع‌ها و تعریف شدن متغیرها را هم بررسی کنیم.

موضوع اصلی این جلسه **Attribute Grammar** است.

# Session — Attribute Grammars

## Attribute Grammars #card

عنوان اسلاید:

**Syntax, Static Semantics, and Parse Tree Decoration**

اسلاید سه بخش اصلی را کنار هم قرار داده است:

1. Syntax
    
2. Static Semantics
    
3. Parse Tree Decoration
    

بیاییم ارتباط این سه بخش را روشن کنیم.
^q-83yt

## Syntax — ساختار زبان #card

در بخش Syntax از Context-Free Grammar استفاده می‌کنیم.

مثلاً Grammar زیر را داریم:

```
E → T + T | T
T → num | ( E )
```

این Grammar می‌گوید:

- یک `E` می‌تواند از دو `T` و علامت `+` تشکیل شود.
    
- یا یک `E` می‌تواند فقط یک `T` باشد.
    
- یک `T` می‌تواند یک عدد `num` باشد.
    
- یا یک `T` می‌تواند یک `E` داخل پرانتز باشد.
    

این Grammar ساختار عبارت‌ها را مشخص می‌کند.

مثلاً عبارت زیر با این ساختار سازگار است:

```
5 + 3
```

اما Grammar به‌تنهایی مشخص نمی‌کند که نوع `5` و `3` چیست یا آیا عمل جمع از نظر نوع داده مجاز است.
^q-smzs

## Static Semantics — معنای ایستا #card

Static Semantics قواعدی را بررسی می‌کند که معمولاً در زمان کامپایل بررسی می‌شوند و فراتر از ساختار ظاهری Grammar هستند.

مثلاً:

```
int x;
x = 10;
```

از نظر ساختار، این کد می‌تواند معتبر باشد.

اما اگر داشته باشیم:

```
int x;
x = "hello";
```

ممکن است از نظر Syntax معتبر باشد، ولی از نظر Type Compatibility مشکل داشته باشد؛ چون نوع متغیر `x` عدد صحیح است، درحالی‌که `"hello"` یک رشته است.

مثال دیگر:

```
x = 10;
```

اگر زبان الزام کند متغیرها قبل از استفاده تعریف شوند، ولی `x` قبلاً تعریف نشده باشد، این کد یک خطای Static Semantics دارد.

پس Static Semantics می‌تواند قواعدی مانند این‌ها را بیان کند:

- نوع داده‌ها باید با هم سازگار باشد.
    
- متغیرها باید قبل از استفاده تعریف شده باشند.
    
- برخی عملیات فقط روی نوع‌های خاصی مجاز هستند.
^q-p9gw
    

## Parse Tree Decoration — تزئین درخت تجزیه #card

در جلسه‌ی قبل یاد گرفتیم Parse Tree ساختار یک عبارت را به شکل درخت نمایش می‌دهد.

حالا می‌توانیم به گره‌های این درخت Attribute یا ویژگی‌هایی اختصاص دهیم.

برای مثال، برای عبارت:

```
5 + 3
```

ممکن است به گره‌های درخت ویژگی‌هایی مثل این بدهیم:

- مقدار عبارت
    
- نوع عبارت
    
- محیط یا اطلاعات مربوط به متغیرها
    

وقتی این ویژگی‌ها را به گره‌های Parse Tree اضافه می‌کنیم، درخت به یک **Decorated Parse Tree** تبدیل می‌شود.

اسلاید دو نوع Attribute را معرفی می‌کند:

|Attribute Type|جهت انتقال|
|---|---|
|Synthesized|از فرزندان به والد؛ Bottom-up|
|Inherited|از والد یا خواهر و برادرها به گره؛ Top-down و Sideways|

این دو نوع را در اسلایدهای بعدی دقیق‌تر بررسی می‌کنیم.
^q-5v2q

## Basic Concepts

اسلاید تعریف می‌کند:

> An attribute grammar is a device used to describe more of the structure of a programming language than can be described with a context-free grammar.

یعنی Attribute Grammar ابزاری است که می‌تواند بخش‌های بیشتری از قواعد یک زبان برنامه‌نویسی را نسبت به Context-Free Grammar توصیف کند.

## چرا Context-Free Grammar کافی نیست؟ #card

فرض کن Grammar ما این باشد:

```
<expr> → <expr> + <expr> | num
```

این Grammar می‌تواند ساختار جمع را مشخص کند.

اما به‌تنهایی نمی‌تواند مشخص کند:

- آیا دو طرف جمع از نوع Integer هستند؟
    
- آیا یک متغیر قبلاً تعریف شده است؟
    
- آیا مقدار یک عبارت با نوع متغیری که به آن انتساب داده می‌شود سازگار است؟
    

برای توصیف این قواعد، Attribute Grammar را گسترش Context-Free Grammar در نظر می‌گیریم.
^q-jvwe

## Static Semantics #card

اسلاید دو مثال از قواعد Static Semantics آورده است:

- Type Compatibility
    
- All variables must be declared before they are referenced
    

یعنی:

**Type Compatibility:** نوع داده‌هایی که در یک عملیات استفاده می‌شوند باید با آن عملیات سازگار باشند.

مثلاً اگر زبان اجازه‌ی جمع دو عدد را بدهد، جمع یک عدد با یک مقدار رشته‌ای ممکن است مجاز نباشد.

**Declaration before Reference:** متغیر باید قبل از آنکه در برنامه استفاده شود، تعریف شده باشد.

مثلاً:

```
x = 10;
```

اگر `x` قبلاً تعریف نشده باشد، ممکن است از نظر Static Semantics نامعتبر باشد.

**نکته‌ی مهم اسلاید:**

اسلاید می‌گوید Static Semantics به‌طور غیرمستقیم با معنای برنامه هنگام اجرا مرتبط است و بیشتر درباره‌ی شکل‌های قانونی برنامه است.

در این درس، این را به این صورت در نظر بگیر:

- Syntax: آیا ساختار برنامه با Grammar مطابقت دارد؟
    
- Static Semantics: آیا قواعد ایستای زبان، مثل نوع‌ها و تعریف متغیرها، رعایت شده‌اند؟
    
- Dynamic Semantics: برنامه هنگام اجرا چه رفتاری دارد؟
    

اسلاید همچنین تأکید می‌کند که بسیاری از قواعد Static Semantics مربوط به **Type Constraints** هستند؛ یعنی محدودیت‌هایی که نوع داده‌ها باید رعایت کنند.
^q-utk8

## The Architecture of an Attribute Grammar

اسلاید یک فرمول مهم دارد:

$$\text{Context-Free Grammar} + \text{3 Semantic Extensions} = \text{Attribute Grammar} $$

یعنی Attribute Grammar از Context-Free Grammar به‌علاوه‌ی سه بخش معنایی تشکیل می‌شود.

## Attributes #card

Attributeها به Grammar Symbolها متصل می‌شوند؛ هم به Terminalها و هم به Nonterminalها.

اسلاید می‌گوید Attributeها شبیه متغیرها هستند، چون می‌توان مقداری به آن‌ها نسبت داد.

مثلاً برای یک Expression می‌توانیم Attribute زیر را تعریف کنیم:

```
E.val
```

که مقدار Expression را نگه می‌دارد.

برای مثال، اگر Expression برابر با `5 + 3` باشد:

```
E.val = 8
```

در اینجا:

- `E` یک Grammar Symbol است.
    
- `val` یک Attribute است.
    
- `8` مقدار Attribute است.
^q-cgh4
    

## Attribute Computation Functions #card

این توابع که Semantic Functions هم نامیده می‌شوند، به Grammar Ruleها متصل می‌شوند.

وظیفه‌ی آن‌ها مشخص کردن این است که Attributeها چگونه محاسبه شوند.

مثلاً برای Rule زیر:

```
E → T + T
```

می‌توانیم یک تابع محاسبه‌ی مقدار تعریف کنیم:

$$E.val = T_1.val + T_2.val$$

یعنی مقدار Expression برابر است با مجموع مقدار دو Term.

اگر:

$$T_1.val=5 $$

و:

$$T_2.val=3 $$

آنگاه:

$$E.val=5+3=8 $$

این رابطه به ما می‌گوید مقدار گره والد چگونه از مقدار گره‌های فرزند به دست می‌آید.
^q-4wb2

## Predicate Functions #card

Predicate Functionها قواعد و محدودیت‌های Static Semantics را به‌صورت صریح بیان می‌کنند.

Predicate معمولاً یک عبارت Boolean است؛ یعنی نتیجه‌ی آن `true` یا `false` خواهد بود.

مثلاً:

```
CHECK(T.type == INTEGER)
```

یعنی بررسی کن که نوع `T` برابر `INTEGER` باشد.

اگر شرط برقرار باشد:

```
true
```

و اگر برقرار نباشد:

```
false
```

پس تفاوت این سه بخش:

|بخش|وظیفه|
|---|---|
|Attributes|نگهداری اطلاعات و مقادیر|
|Attribute Computation Functions|محاسبه‌ی Attributeها|
|Predicate Functions|بررسی محدودیت‌ها و قواعد|
^q-e5xr

## Attribute Directionality and Dependency Constraints

این اسلاید یکی از مهم‌ترین بخش‌های Attribute Grammar است.

برای هر Grammar Symbol به نام \(X\)، مجموعه‌ی Attributeهای آن به دو مجموعه‌ی مجزا تقسیم می‌شود:

\[ A(X)=S(X)\cup I(X) \]

که در آن:

- \(S(X)\): مجموعه‌ی Synthesized Attributes
    
- \(I(X)\): مجموعه‌ی Inherited Attributes
    

## Synthesized Attributes #card

Synthesized Attributeها اطلاعات را از پایین درخت به سمت بالا منتقل می‌کنند.

یعنی مقدار Attribute یک گره به مقدار Attributeهای فرزندان آن وابسته است.

[PPT - Abstract Syntax Trees PowerPoint Presentation, free download - ID:5319678](https://images.openai.com/static-rsc-4/Q-LAOUG5Qs_MceKUQyEuyD_fSFASLWpleX5wS9ZOYlWhRCAus2pAENVXE53ioAvZRbIq02wOSTKquQqSvACJ_0ZQMNuJJ48vwhszHqM-5tdirRhJSZQGHDxUqv8qeLBuOQEmfX3BdpX-KiPFOOPnOAsQ_H3olM9cEeAIGff7nJM?purpose=inline)

[slideserve.com](https://www.slideserve.com/sherri/abstract-syntax-trees?utm_source=chatgpt.com)

مثلاً Grammar زیر را در نظر بگیر:

```
E → T + T
```

و تابع محاسبه:

$$E.val=T_1.val+T_2.val $$

فرض کنیم در درخت تجزیه:

```
       E
      /|\
     T + T
     5   3
```

مقدار دو گره `T` مشخص است:
$$T_1.val=5 $$

 $$T_2.val=3 $$

پس مقدار `E` از فرزندانش محاسبه می‌شود:

$$E.val=8 $$

بنابراین اطلاعات از فرزندان به والد می‌رود.

**قانون رسمی اسلاید:**

برای Rule زیر:

$$X_0\rightarrow X_1\ldots X_n $$

Synthesized Attribute گره \(X_0\) با تابعی از Attributeهای فرزندان محاسبه می‌شود:

$$S(X_0)=f(A(X_1),\ldots,A(X_n)) $$

به زبان ساده:

**مقدار Synthesized در والد، از اطلاعات فرزندان محاسبه می‌شود.**
^q-vpms

## Inherited Attributes #card

Inherited Attributeها اطلاعات را از والد یا گره‌های خواهر و برادر منتقل می‌کنند.

اسلاید جهت انتقال را این‌گونه بیان می‌کند:

- از والد به فرزند؛ Down
    
- از گره‌های هم‌سطح یا Siblingها؛ Across


مثلاً در یک زبان برنامه‌نویسی، ممکن است لازم باشد اطلاعات محیط یا نوع داده از یک گره به گره‌های پایین‌تر منتقل شود.

اسلاید مثال زیر را در Slide 1 آورده بود:

```
T.env := E.env
```

یعنی محیط مربوط به `T` از محیط مربوط به `E` به دست می‌آید.

در این مثال، `env` یک Attribute است که اطلاعات محیط را نگهداری می‌کند.

**قانون رسمی اسلاید:**

برای Rule زیر:

$$X_0\rightarrow X_1\ldots X_n $$

Inherited Attribute گره \(X_j\) با تابعی از Attributeهای گره‌های دیگر محاسبه می‌شود.

اسلاید این رابطه را چنین نوشته است:

$$I(X_j)=f(A(X_0),\ldots,A(X_{j-1})) $$

و سپس یک محدودیت برای جلوگیری از Circularity مطرح می‌کند:

$$I(X_j)=f(A(X_0),\ldots,A(X_{j-2})) $$

طبق محدودیت نوشته‌شده در اسلاید، Inherited Attribute فقط می‌تواند به Attributeهای سمت چپ خودش وابسته باشد و نباید به خودش یا Attributeهای سمت راست وابسته شود.
^q-ec8m

## چرا Circularity مشکل ایجاد می‌کند؟ #card

فرض کن مقدار یک Attribute برای محاسبه شدن به خودش وابسته باشد:

$$x=x+1 $$

برای محاسبه‌ی `x` باید مقدار قبلی `x` را بدانیم، اما مقدار قبلی هم از همین رابطه به دست می‌آید.

در نتیجه محاسبه به یک چرخه‌ی وابستگی می‌رسد و نمی‌توانیم ترتیب مشخصی برای محاسبه‌ی Attributeها داشته باشیم.

به همین دلیل اسلاید بر محدود کردن وابستگی‌ها تأکید می‌کند.

نکته: فرمول محدودیت Inherited در این اسلاید به شکل خاصی نوشته شده است. در این توضیح، همان محدودیت اسلاید را دنبال کردیم؛ تعریف عمومی Attribute Grammarها می‌تواند وابستگی‌های Inherited را با جزئیات متفاوتی بیان کند.
^q-zif5

## Enforcing Constraints and Binding External Data

این اسلاید دو مفهوم مهم دارد:

1. Predicate Functions
    
2. Intrinsic Attributes
    

## Predicate Functions — بررسی محدودیت‌ها #card

اسلاید Predicate را یک عبارت Boolean تعریف می‌کند که می‌تواند به Attributeهای Grammar Symbolها و مقادیر ثابت وابسته باشد.

مثلاً:

```
CHECK(T.type == INTEGER)
```

این Predicate بررسی می‌کند که نوع `T` برابر Integer باشد.

**قانون اصلی اسلاید:**

اسلاید می‌گوید تنها Derivationهایی مجاز هستند که تمام Predicateهای مرتبط با تمام Nonterminalها مقدار `true` داشته باشند.

یعنی اگر در یک Derivation، Predicateای مقدار `false` بدهد، آن Derivation از نظر قواعد Syntax یا Static Semantics معتبر نیست.

مثلاً:

```
int x;
x = "hello";
```

فرض کنیم Attribute نوع متغیر `x` برابر `INTEGER` باشد و نوع Expression سمت راست برابر `STRING` باشد.

Predicate می‌تواند چیزی شبیه این باشد:

```
CHECK(var.type == expr.type)
```

در این مثال:

```
INTEGER == STRING
```

برابر `false` می‌شود.

پس این انتساب از نظر Type Compatibility پذیرفته نمی‌شود.

توجه کن که این یک مثال آموزشی برای توضیح Predicate است؛ عبارت دقیق Predicate در اسلاید ۵ به همین شکل نوشته نشده است.
^q-c68e

## Intrinsic Attributes — ویژگی‌های ذاتی #card

اسلاید تعریف می‌کند:

> Synthesized attributes of leaf nodes whose values are determined outside the parse tree.

یعنی Intrinsic Attribute یک Synthesized Attribute مربوط به یک Leaf Node است که مقدار آن از خارج Parse Tree تعیین می‌شود.

**مثال Symbol Table:**

اسلاید مثال می‌زند که نوع واقعی یک متغیر ممکن است از Symbol Table دریافت شود.

Symbol Table جدولی است که اطلاعات مربوط به Identifierها را نگهداری می‌کند؛ مانند:

- نام متغیر
    
- نوع متغیر
    
- اطلاعات مربوط به Declaration
    

فرض کن در برنامه داریم:

```
int x;
x = 10;
```

Symbol Table ممکن است اطلاعات زیر را داشته باشد:

|Identifier|Type|
|---|---|
|`x`|`INTEGER`|

وقتی Parser به متغیر `x` در عبارت انتساب می‌رسد، می‌تواند نوع آن را از Symbol Table دریافت کند.

این نوع از Attribute در اسلاید به‌عنوان Intrinsic Attribute معرفی شده است.

**ارتباط Intrinsic Attribute با Attribute Computation:**

ابتدا مقدارهای اولیه‌ی لازم از بیرون Parse Tree به گره‌ها داده می‌شوند.

سپس Semantic Functions می‌توانند با استفاده از این مقدارهای اولیه، Attributeهای دیگر را محاسبه کنند.

به‌صورت مفهومی:

جریان اطلاعات

**Symbol Table**

اطلاعات متغیرها و نوع آن‌ها

**Leaf Node**

دریافت Intrinsic Attribute

**Attribute Computation**

محاسبه‌ی Attributeهای دیگر در Parse Tree

پس Intrinsic Attribute نقطه‌ی شروعی برای محاسبه‌ی Attributeهای دیگر فراهم می‌کند.
^q-fjt6

## Simple Assignment Statements

متن ارسالی از این اسلاید در قسمت تعریف `actual_type` قطع شده است؛ بنابراین فقط بخش قابل‌مشاهده را توضیح می‌دهم.

عنوان اسلاید:

**Simple Assignment Statements**

هدف اسلاید:

تعریف یک Attribute Grammar برای بررسی Type Compatibility در یک دستور انتساب ساده.

مثلاً:

```
x = 10;
```

در چنین دستوری باید بررسی کنیم که نوع متغیر سمت چپ با نوع عبارت سمت راست سازگار باشد.

## Attribute: `actual_type` #card

در متن اسلاید آمده است:

> A synthesized attribute associated with the nonterminals `<var>` and `<expr>`. It stores the actual type ...

یعنی `actual_type` یک Synthesized Attribute است که به Nonterminalهای زیر متصل می‌شود:

```
<var>
<expr>
```

و نوع واقعی آن‌ها را نگهداری می‌کند.

برای مثال، در دستور:

```
x = 10;
```

ممکن است:

```
<var>.actual_type = INTEGER
```

و:

```
<expr>.actual_type = INTEGER
```

باشد.

اما تعریف کامل جدول Attributeها و Ruleهای این اسلاید در متن ارسالی موجود نیست؛ بنابراین هنوز نمی‌توانیم فرمول دقیق Attribute Grammar این مثال را از روی اسلاید مشخص کنیم.
^q-n49h

## جمع‌بندی Attribute Grammars #card

این بخش ادامه‌ی طبیعی مبحث Grammar است:

- **Context-Free Grammar** ساختار برنامه را توصیف می‌کند.
    
- **Attribute Grammar** اطلاعات و قواعد ایستا را به ساختار Grammar اضافه می‌کند.
    
- **Attributes** اطلاعاتی مثل مقدار و نوع را نگهداری می‌کنند.
    
- **Semantic Functions** مقدار Attributeها را محاسبه می‌کنند.
    
- **Predicate Functions** محدودیت‌ها را بررسی می‌کنند.
    
- **Synthesized Attributes** اطلاعات را از فرزندان به والد منتقل می‌کنند.
    
- **Inherited Attributes** اطلاعات را از والد یا گره‌های هم‌سطح دریافت می‌کنند.
    
- **Intrinsic Attributes** مقدار اولیه‌ای را از خارج Parse Tree دریافت می‌کنند.
    
- **Symbol Table** می‌تواند منبع اطلاعاتی مانند نوع واقعی متغیرها باشد.
    

در نهایت، Attribute Grammar کمک می‌کند بررسی‌هایی مثل سازگاری نوع و قواعد مربوط به Declaration را در کنار ساختار Syntax انجام دهیم.




---
[[Programming-Languages]]
^q-uws4
