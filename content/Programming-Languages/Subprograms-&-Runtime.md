---
title: Subprograms & Runtime
publish: true
date created: 2026-11-27
tags:
  - uni
flashcards:
  q-6hdk: { nid: 1797765391600, hash: 6amr3puk, sync: fknkvmn8 }
  q-95h8: { nid: 1797765391653, hash: 85m52sti, sync: qtpz7gv7 }
  q-wb92: { nid: 1797765391704, hash: ie9475h5, sync: ttyqtypd }
  q-8jmp: { nid: 1797765391755, hash: b9dh6ftj, sync: ybkuyvh4 }
---
## Contents:
- Parameter Passing
- Activation Records
- Heap/Stack

## Subprogram #card
یک واحد قابل فراخوانی در برنامه است؛ مثل Function یا Procedure.
^q-6hdk

## Parameter Passing #card
یعنی هنگام فراخوانی تابع، آرگومان‌ها چطور به پارامترهای تابع منتقل می‌شن.

روش‌های مختلف انتقال پارامتر:
- Pass By value
- Pass by Reference
^q-95h8
  
  
## Activation Record #card
هر بار که یک تابع فراخوانی می‌شه، اطلاعات لازم برای اجرای اون تابع باید نگهداری بشه.

این اطلاعات معمولاً شامل مواردی مثل:

- پارامترها
    
- متغیرهای محلی
    
- آدرس بازگشت
    
- اطلاعات لازم برای ادامه اجرای برنامه
    

این مجموعه اطلاعات معمولاً در قالب یک Activation Record یا Stack Frame نگهداری می‌شه.
^q-wb92

## Stack & Heap #card
**Stack** معمولاً برای مدیریت فراخوانی توابع و متغیرهای محلی مربوط به اجرای اون‌ها استفاده می‌شه.

**Heap** معمولاً برای تخصیص حافظه به اشیاء و داده‌هایی استفاده می‌شه که طول عمرشون لزوماً با پایان یک فراخوانی تابع تموم نمی‌شه.


---
[[Programming-Languages]]
^q-8jmp