---
title: Programming Paradigms
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-dc7d: { nid: 1797765392335, hash: dj5agicd, sync: x6hvi75a }
  q-5v7c: { nid: 1797765392405, hash: gvpkiva6, sync: us2g5ig7 }
  q-3bpm: { nid: 1797765392451, hash: a546p5fj, sync: igpwacw6 }
  q-ncey: { nid: 1797765392501, hash: pi9cm7gv, sync: 4ns2gqdn }
  q-sgtd: { nid: 1797765392554, hash: 4pk69nha, sync: g74wq9aq }
  q-gy8v: { nid: 1797765392607, hash: p5tiwewf, sync: anpaj6hr }
  q-u4mm: { nid: 1797765392685, hash: fvs2jpjn, sync: ga5e888t }
  q-9p89: { nid: 1797765392757, hash: tmy3u7d4, sync: fupm3jh9 }
  q-4q3q: { nid: 1797765392802, hash: xbmaqatk, sync: kqv2948w }
  q-2r3h: { nid: 1797765392856, hash: dusgxjvq, sync: 7rqh92tp }
  q-5x2v: { nid: 1797765392908, hash: iufcftr4, sync: wbxh6n2t }
  q-nhud: { nid: 1797765392983, hash: ctqzu9q9, sync: hiujpsdg }
  q-amwd: { nid: 1797765393066, hash: j4p4j5pv, sync: s5dg2c3u }
---
## The Paradigm Comparison Matrix

این اسلاید چهار پارادایم اصلی رو با هم مقایسه می‌کنه.

این جدول ارزش یادگیری زیادی داره؛ چون هم تفاوت پارادایم‌ها رو مشخص می‌کنه و هم مثال‌هایی از زبان‌های هر دسته ارائه می‌ده.

## Imperative Programming #card
**Core Mechanism:**

State changes via assignments and sequential execution.

یعنی تغییر وضعیت برنامه با دستورات انتساب و اجرای ترتیبی.

مثلاً:

```
x = 5
x = x + 2
x = x * 3
```

در هر مرحله مقدار `x` تغییر می‌کنه.

**Hardware Alignment:**

Perfect fit for Von Neumann architecture.

یعنی هماهنگی بسیار خوبی با معماری فون نویمان داره.

**Examples:**

- C
    
- Pascal
    
- Ada
^q-dc7d
    

## Object-Oriented Programming #card

**Core Mechanism:**

Data abstraction, inheritance, dynamic binding.

یعنی استفاده از انتزاع داده، وراثت و اتصال پویای متدها.

مثلاً:

```
class Animal:
    def sound(self):
       print("Animal sound")
class Cat(Animal):
    def sound(self):
       print("Meow")
```

در اینجا `Cat` از `Animal` ارث‌بری کرده و متد `sound` رو بازنویسی کرده.

**Hardware Alignment:**

Built on imperative foundations for modern complexity.

یعنی در چارچوب مقایسه اسلاید، برنامه‌نویسی شیءگرا بر پایه مفاهیم Imperative بنا شده و برای مدیریت پیچیدگی نرم‌افزارهای مدرن توسعه پیدا کرده.

**Examples:**

- Java
    
- C++
    
- C#
^q-5v7c
    

## Functional Programming #card


**Core Mechanism:**

Application of mathematical functions. No native variables or assignments.

یعنی محاسبات بر اساس اعمال توابع ریاضی انجام می‌شن و در مدل خالص تابعی، متغیرهای قابل تغییر و انتساب معمولی نداریم.

مثلاً:

```
def square(x):
    return x * x
numbers = [1, 2, 3]
result = list(map(square, numbers))
```

در این مثال تابع `square` به‌عنوان ورودی به `map` داده شده.

نکته مهم: Python یک زبان چندپارادایمیه؛ این مثال فقط یک سبک تابعی رو نشون می‌ده.

**Hardware Alignment:**

Poor fit for Von Neumann architecture (requires non-standard architecture for peak efficiency).

طبق بیان اسلاید، مدل تابعی با مدل سنتی حافظه و انتساب در معماری فون نویمان تطابق مستقیم کمتری داره.

البته عبارت «نیازمند معماری غیرمعمول» رو نباید به این معنی گرفت که برنامه‌های تابعی روی کامپیوترهای معمولی قابل اجرا نیستن؛ این زبان‌ها کاملاً روی سخت‌افزارهای متداول اجرا می‌شن.

**Examples:**

- Lisp
    
- Scheme
    
- Haskell
^q-3bpm
    

## Logic Programming #card

**Core Mechanism:**

Rule-based declarations and formal logic.

یعنی برنامه‌نویس حقایق و قواعد منطقی رو تعریف می‌کنه و سیستم بر اساس اون‌ها نتیجه‌گیری می‌کنه.

مثلاً در Prolog:

```
parent(ali, sara).
parent(sara, reza).

grandparent(X, Y) :-
    parent(X, Z),
    parent(Z, Y).
```

اینجا دو رابطه والد بودن تعریف کردیم و یک قانون برای پدربزرگ/مادربزرگ بودن نوشتیم.

اگر سؤال کنیم:

```
grandparent(ali, reza).
```

سیستم با استفاده از قواعد می‌تونه نتیجه بگیره که این رابطه برقرار است.

**Hardware Alignment:**

Highly abstracted from hardware.

یعنی این پارادایم نسبت به Imperative از جزئیات سخت‌افزار فاصله بیشتری داره.

**Examples:**

- Prolog
^q-ncey

## مقایسه چهار پارادایم #card

|ویژگی|Imperative|OOP|Functional|Logic|
|---|---|---|---|---|
|سازوکار اصلی|تغییر وضعیت|اشیاء و انتزاع داده|اعمال توابع|قواعد منطقی|
|ارتباط با فون نویمان|بسیار زیاد|مبتنی بر مبانی Imperative|تطابق مستقیم کمتر|انتزاع زیاد|
|مثال|C|Java|Haskell|Prolog|

**تفاوت کلیدی این چهار پارادایم:**

- Imperative: به برنامه می‌گیم چه دستوراتی رو به ترتیب اجرا کنه.
    
- OOP: برنامه رو حول اشیاء و ارتباط اون‌ها سازمان‌دهی می‌کنیم.
    
- Functional: مسئله رو با استفاده از توابع و ترکیب اون‌ها بیان می‌کنیم.
    
- Logic: حقایق و قواعد رو تعریف می‌کنیم تا سیستم نتیجه‌گیری کنه.
^q-sgtd
  
  
## Implementation: The Compiler Assembly Line #card

این اسلاید بسیار مهمه؛ چون فرایند تبدیل کد منبع به کد قابل اجرا رو توضیح می‌ده.

ابتدا باید بدونیم Compiler چیه.

**Compiler یا کامپایلر** برنامه‌ایه که کد منبع رو ترجمه می‌کنه تا به یک فرم قابل اجرا یا قابل پردازش در مراحل بعدی تبدیل بشه.

استاد شش مرحله اصلی رو معرفی کرده.

فرض کن این کد رو داریم:

```
int result = 10 + 20;
```

حالا ببینیم کامپایلر چطور با اون برخورد می‌کنه.
^q-gy8v

## Lexical Analyzer #card

مرحله ۱

**تحلیلگر واژگانی**

تعریف اسلاید:

> Groups characters into tokens.

یعنی کاراکترهای کد رو به Token تبدیل می‌کنه.

ابتدا باید بدونیم Token چیه.

Token کوچک‌ترین واحد معنادار در سطح واژگانی زبان است.

مثلاً کد:

```
int result = 10 + 20;
```

به Tokenهایی مثل این تقسیم می‌شه:

|Token|نوع|
|---|---|
|`int`|Keyword|
|`result`|Identifier|
|`=`|Operator|
|`10`|Number|
|`+`|Operator|
|`20`|Number|
|`;`|Separator|

بنابراین Lexical Analyzer کاراکترها رو گروه‌بندی می‌کنه و Token تولید می‌کنه.
^q-u4mm

## Syntax Analyzer #card

مرحله ۲

**تحلیلگر نحوی**

تعریف اسلاید:

> Parses tokens into parse trees.

یعنی Tokenها رو بررسی می‌کنه و بر اساس قواعد Grammar، ساختار نحوی برنامه رو تشکیل می‌ده.

مثلاً:

```
int result = 10 + 20;
```

تحلیلگر نحوی بررسی می‌کنه که آیا Tokenها با ترتیب مجاز زبان کنار هم قرار گرفتن یا نه.

اگر بنویسیم:

```
int = result 10 + ;
```

ساختار نحوی مشکل داره و Syntax Error ایجاد می‌شه.

خروجی این مرحله معمولاً Parse Tree یا ساختار نحوی مشابه اون است.
^q-9p89

## Semantic Analyzer #card

مرحله ۳

**تحلیلگر معنایی**

تعریف اسلاید:

> Checks types and intermediate code.

این مرحله بررسی می‌کنه که برنامه از نظر معنایی و قواعد زبان معتبر باشه.

مثلاً:

```
int x = "hello";
```

ساختار این دستور می‌تونه از نظر Syntax معتبر باشه، اما از نظر نوع داده مشکل داره.

چون نمی‌تونیم بدون تبدیل مناسب، یک رشته رو به متغیر `int` نسبت بدیم.

Semantic Analyzer مواردی مثل این رو بررسی می‌کنه:

- سازگاری نوع داده‌ها
    
- تعریف شدن متغیرها
    
- معتبر بودن استفاده از شناسه‌ها
    
- رعایت قواعد معنایی زبان
^q-4q3q
    

## Intermediate Code Generator #card

مرحله ۴

**تولیدکننده کد میانی**

تعریف اسلاید:

> Produces low-level agnostic code.

یعنی یک نمایش میانی از برنامه تولید می‌کنه که تا حد زیادی مستقل از سخت‌افزار هدف باشه.

به این نمایش Intermediate Representation یا IR می‌گیم.

مثلاً عبارت:

```
result = 10 + 20;
```

ممکنه به شکل ساده‌ای از کد سه‌آدرسی تبدیل بشه:

```
t1 = 10 + 20
result = t1
```

این فقط یک نمونه آموزشی از نمایش میانیه.

چرا کد میانی تولید می‌کنیم؟

چون می‌خوایم مراحل تحلیل و بهینه‌سازی برنامه تا حد امکان از سخت‌افزار خاصی مستقل باشن.
^q-2r3h

## Optimizer #card

مرحله ۵

**بهینه‌ساز**

تعریف اسلاید:

> Streamlines instructions.

یعنی دستورالعمل‌ها رو بهینه و کارآمدتر می‌کنه.

مثلاً:

```
x = 10 + 20;
```

کامپایلر می‌تونه محاسبه رو از قبل انجام بده و به شکل زیر تبدیل کنه:

```
x = 30;
```

این تکنیک Constant Folding نام داره.

هدف Optimizer می‌تونه شامل این موارد باشه:

- افزایش سرعت اجرا
    
- کاهش مصرف حافظه
    
- کاهش تعداد دستورها
    
- حذف محاسبات غیرضروری
^q-5x2v
    

## Code Generator #card

مرحله ۶

**تولیدکننده کد**

تعریف اسلاید:

> Produces machine language.

در این مرحله نمایش میانی به کد مناسب برای معماری هدف تبدیل می‌شه.

یعنی دستورهایی تولید می‌شن که پردازنده بتونه اجراشون کنه.

مثلاً ممکنه خروجی شامل دستورهای اسمبلی یا کد ماشین باشه.
^q-nhud

## Symbol Table #card

در تصویر اسلاید یک بخش به نام Symbol Table وجود داره که به مراحل مختلف کامپایلر متصل شده.

Symbol Table یا جدول نمادها، اطلاعات مربوط به شناسه‌های برنامه رو نگهداری می‌کنه.

مثلاً اگر داشته باشیم:

```
int age = 20;
float score = 18.5;
```

جدول نمادها ممکنه اطلاعاتی شبیه این نگه داره:

|Identifier|Type|
|---|---|
|age|int|
|score|float|

اطلاعات بیشتری مثل Scope و محل ذخیره‌سازی هم ممکنه در اون نگهداری بشه.

این جدول به کامپایلر کمک می‌کنه بفهمه هر شناسه به چه چیزی اشاره می‌کنه.

---
[[Evaluation-Criteria]]
[[Programming-Languages]]
[[Architecture]]
^q-amwd
