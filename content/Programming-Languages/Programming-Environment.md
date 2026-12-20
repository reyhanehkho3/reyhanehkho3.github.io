---
title: The Programming Environment (Preprocessor, Compiler, Linker, IDE)
publish: true
date created: 2026-11-27
tags:
  - uni
---
## محیط برنامه‌نویسی (The Programming Environment) #card

این اسلاید درباره ابزارهایی صحبت می‌کنه که در کنار کامپایلر برای تبدیل کد منبع به برنامه قابل اجرا استفاده می‌شن.

چهار مورد معرفی شده:

1. Preprocessor
    
2. Compiler
    
3. Linker
    
4. IDE
    

## Preprocessor — پیش‌پردازنده #card

تعریف اسلاید:

> Handles macro expansion and file inclusion before compilation.

یعنی قبل از کامپایل، کارهایی مثل گسترش ماکروها و وارد کردن فایل‌ها رو انجام می‌ده.

این مفهوم رو با C بررسی کنیم.

مثلاً:

```
#include <stdio.h>

#define PI 3.14

int main() {
    printf("%f", PI);
    return 0;
}
```

دو دستور مهم داریم:

**include**

```
#include <stdio.h>
```

باعث می‌شه محتوای لازم از فایل Header وارد فرایند پردازش بشه.

**define**

```
#define PI 3.14
```

یک Macro تعریف می‌کنه.

Preprocessor قبل از کامپایل، ماکرو رو گسترش می‌ده.

در نتیجه استفاده از `PI` در کد به مقدار تعریف‌شده جایگزین می‌شه.

## Compiler — کامپایلر #card

تعریف اسلاید:

> The translation engine.

یعنی موتور ترجمه.

همون فرایندی که در اسلاید دهم یاد گرفتیم:

- Lexical Analysis
    
- Syntax Analysis
    
- Semantic Analysis
    
- Intermediate Code Generation
    
- Optimization
    
- Code Generation
    

کامپایلر کد رو به فرم مناسب برای مراحل بعدی تبدیل می‌کنه.

## Linker — پیونددهنده #card

تعریف اسلاید:

> Connects user code to OS system programs to create the final executable.

یعنی بخش‌های مختلف برنامه رو به هم متصل می‌کنه تا فایل اجرایی نهایی ساخته بشه.

برای فهم این مفهوم، فرض کن برنامه‌ای داریم که از یک تابع در کتابخانه دیگری استفاده می‌کنه.

مثلاً در C:

```
#include <stdio.h>

int main() {
    printf("Hello");
    return 0;
}
```

تابع `printf` در کد ما تعریف نشده؛ بلکه در کتابخانه استاندارد C پیاده‌سازی شده.

Linker وظیفه داره ارجاعات به توابع و نمادهای خارجی رو به پیاده‌سازی‌های مربوط متصل کنه.

در این مرحله ممکنه کتابخانه‌ها و فایل‌های Object به هم متصل بشن.

خروجی در حالت معمول، فایل اجرایی نهایی است.

## IDE — محیط توسعه یکپارچه #card

IDE مخفف:

**Integrated Development Environment**

یعنی محیط توسعه یکپارچه.

مثال‌های استاد:

- Visual Studio
    
- Eclipse
    

IDE مجموعه‌ای از ابزارهای توسعه نرم‌افزار رو در یک محیط واحد ارائه می‌ده.

معمولاً شامل:

- Code Editor
    
- Compiler Integration
    
- Debugger
    
- Code Completion
    
- Project Management
    

مثلاً وقتی در Visual Studio کد می‌نویسی، می‌تونی همون‌جا کد رو ویرایش، کامپایل، اجرا و Debug کنی.

**نکته مهم:** IDE خودش لزوماً کامپایلر نیست؛ بلکه محیطی است که می‌تونه کامپایلر و ابزارهای دیگر رو در خودش یکپارچه کنه.

## تفاوت چهار مفهوم (Preprocessor vs. Compiler vs. Linker vs. IDE) #card

|ابزار|وظیفه|
|---|---|
|Preprocessor|پردازش اولیه، گسترش Macro و Include|
|Compiler|ترجمه کد منبع|
|Linker|اتصال بخش‌های مختلف برنامه و کتابخانه‌ها|
|IDE|فراهم کردن محیط یکپارچه توسعه|

## مثال ترتیب کار در C

فرض کن فایل `main.c` رو داریم.

فرایند ساده‌شده:

**main.c**

Source Code

**Preprocessor**

Macro Expansion / Include

**Compiler**

Translation

**Object File**

Machine-level object code

**Linker**

Connecting object files and libraries

**Executable File**

این یک نمایش ساده‌شده از فرایند معمول کامپایل و لینک در C است؛ بعضی مراحل و ابزارهای میانی بسته به کامپایلر ممکنه متفاوت باشن.

---
[[Evaluation-Criteria]]
[[Programming-Languages]]
