---
title: Subprograms & Runtime
publish: true
date created: 2026-11-27
tags:
  - uni
---
## Contents:
- Parameter Passing
- Activation Records
- Heap/Stack

## Subprogram #card
یک واحد قابل فراخوانی در برنامه است؛ مثل Function یا Procedure.

## Parameter Passing #card
یعنی هنگام فراخوانی تابع، آرگومان‌ها چطور به پارامترهای تابع منتقل می‌شن.

روش‌های مختلف انتقال پارامتر:
- Pass By value
- Pass by Reference
  
  
## Activation Record #card
هر بار که یک تابع فراخوانی می‌شه، اطلاعات لازم برای اجرای اون تابع باید نگهداری بشه.

این اطلاعات معمولاً شامل مواردی مثل:

- پارامترها
    
- متغیرهای محلی
    
- آدرس بازگشت
    
- اطلاعات لازم برای ادامه اجرای برنامه
    

این مجموعه اطلاعات معمولاً در قالب یک Activation Record یا Stack Frame نگهداری می‌شه.

## Stack & Heap #card
**Stack** معمولاً برای مدیریت فراخوانی توابع و متغیرهای محلی مربوط به اجرای اون‌ها استفاده می‌شه.

**Heap** معمولاً برای تخصیص حافظه به اشیاء و داده‌هایی استفاده می‌شه که طول عمرشون لزوماً با پایان یک فراخوانی تابع تموم نمی‌شه.


---
[[Programming-Languages]]