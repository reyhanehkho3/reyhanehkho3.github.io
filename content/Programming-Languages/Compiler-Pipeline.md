---
title: Compiler Pipeline & Execution Paths
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-7ubs: { nid: 1797765399476, hash: n4w6zmzv, sync: u279xmwh }
  q-7uhs: { nid: 1797765399535, hash: 3z3s5kz9, sync: 6bcnkprb }
  q-kk4a: { nid: 1797765399611, hash: wraxcexb, sync: qz5rtjvp }
  q-ea52: { nid: 1797769784821, hash: vdxb5n9m, sync: g5npibqz }
  q-ywj8: { nid: 1797765399735, hash: kssrcx94, sync: j4qhrhps }
  q-rxb6: { nid: 1797765399811, hash: c2eid7sk, sync: zc9qqpkj }
---
## کل خط تولید کامپایلر

## Compiler Pipeline #card

**Source Code**

کد منبع

**1. Lexical Analyzer**

Characters → Tokens

**2. Syntax Analyzer**

Tokens → Parse Tree

**3. Semantic Analyzer**

Type & Semantic Checking

**4. Intermediate Code Generator**

Generate IR

**5. Optimizer**

Optimize IR

**6. Code Generator**

Generate Machine Code

**Machine Code**

Symbol Table در مراحل مختلف مورد استفاده قرار می‌گیرد.

این ترتیب رو خوب یاد بگیر؛ چون هر مرحله وظیفه مشخصی داره.
^q-7ubs


## Three Paths to Execution #card

این اسلاید سه روش اصلی پیاده‌سازی و اجرای زبان‌های برنامه‌نویسی رو مقایسه می‌کنه:

1. Ahead-of-Time Compilation
    
2. Pure Interpretation
    
3. Hybrid Implementation (JIT)
    

برای فهم تفاوت‌ها، باید بدونیم هر کدوم چطور کد منبع رو به اجرا می‌رسونن.
^q-7uhs

## Ahead-of-Time Compilation (AOT) #card

کامپایل پیش از اجرا

در این روش، کل برنامه قبل از اجرا کامپایل می‌شه و کد ماشین تولید می‌شه.

فرایند:

**Source Code**

**Full Compiler Pipeline**

**Machine Code (Load Module)**

**Execution**

مثال: C++

کد C++ معمولاً پیش از اجرا به کد ماشین تبدیل می‌شه.

**مزایا:**

- سرعت اجرای بالا
    
- انجام بخش زیادی از پردازش ترجمه قبل از اجرا
    

**معایب:**

- هزینه اولیه کامپایل
    
- تولید خروجی وابسته به معماری هدف در بسیاری از حالت‌ها
    

استاد در اسلاید نوشته:

> High upfront cost, maximum execution speed.

یعنی هزینه اولیه بالاست، اما سرعت اجرای برنامه می‌تونه بسیار بالا باشه.
^q-kk4a

## Pure Interpretation (Compiler Pipeline) #card

تفسیر مستقیم

در این روش، برنامه از طریق Interpreter اجرا می‌شه.

فرایند:

**Source Code**

**Interpreter (Software VM)**

**Execution**

در مدل ساده اسلاید، اجرای خط‌به‌خط نشان داده شده است.

در این روش Interpreter برنامه رو دریافت می‌کنه و عملیات لازم برای اجرای اون رو انجام می‌ده.

**مزایا:**

- نیازی به تولید فایل اجرایی مستقل از طریق کامپایل کامل از قبل نیست.
    
- اجرای برنامه می‌تونه انعطاف‌پذیر باشه.
    

**معایب:**

- معمولاً هزینه پردازش هنگام اجرا بیشتره.
    
- ممکنه سرعت اجرا نسبت به کد ماشین کامپایل‌شده پایین‌تر باشه.
    

مثال اسلاید: JavaScript قدیمی.

نکته: عبارت Pure Interpretation یک مدل مفهومی است. JavaScript امروزی معمولاً از موتورهای ترکیبی شامل تفسیر و JIT استفاده می‌کنه.
^q-ea52

## Hybrid Implementation (JIT) #card

روش ترکیبی

JIT مخفف **Just-In-Time Compilation** است.

یعنی کامپایل در زمان اجرا.

در این روش ابتدا کد به یک فرم میانی مثل Bytecode تبدیل می‌شه و سپس هنگام اجرا، بخش‌هایی از برنامه به کد ماشین تبدیل می‌شن.

فرایند:

**Source Code**

**Fast Compiler**

**Bytecode**

**JIT Compiler**

**Execution**

مثال‌های استاد:

- JVM
    
- .NET CLR
    

برای مثال Java معمولاً ابتدا به Bytecode تبدیل می‌شه.

Bytecode توسط JVM اجرا می‌شه و JVM می‌تونه بخش‌های پرتکرار برنامه رو در زمان اجرا با JIT به کد ماشین تبدیل کنه.

**مزایا:**

- قابلیت حمل بهتر Bytecode
    
- امکان بهینه‌سازی بر اساس رفتار واقعی برنامه هنگام اجرا
    
- تعادل بین قابلیت حمل و سرعت
    

**معایب:**

- پیچیدگی بیشتر سیستم اجرا
    
- هزینه و تأخیر اولیه برای کامپایل JIT
^q-ywj8
    

## مقایسه سه روش (AOT vs. Interpretation vs. JIT) #card

| ویژگی       | AOT          | Pure Interpretation | Hybrid / JIT                       |
| ----------- | ------------ | ------------------- | ---------------------------------- |
| زمان ترجمه  | قبل از اجرا  | هنگام اجرا          | بخشی قبل و بخشی هنگام اجرا         |
| خروجی اصلی  | کد ماشین     | اجرای مفسری         | Bytecode و کد ماشین                |
| سرعت اجرا   | معمولاً بالا | معمولاً پایین‌تر    | معمولاً بین این دو یا نزدیک به AOT |
| مثال اسلاید | C++          | JavaScript قدیمی    | JVM و .NET CLR                     |

یک نکته مهم: در دنیای واقعی، مرز بین این روش‌ها همیشه کاملاً مشخص نیست و بعضی سیستم‌ها از ترکیب چند روش استفاده می‌کنن.

---
[[Evaluation-Criteria]]
[[Programming-Languages]]
^q-rxb6
