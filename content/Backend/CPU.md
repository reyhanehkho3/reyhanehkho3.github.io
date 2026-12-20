---
title: CPU
publish: true
date created: 2026-11-11
tags:
  - basic
  - hardware
flashcards:
  q-4vjg: { nid: 1797764599450, hash: 46cz8ng3, sync: bjqk8jyj }
  q-28v6: { nid: 1797764599526, hash: w6xvw844, sync: p3g84zvq }
  q-e5gb: { nid: 1797764599580, hash: t2zx5gpz, sync: 6gtgshbg }
  q-jfs5: { nid: 1797764599673, hash: rbmf2ttt, sync: qbmbsr8d }
  q-i9a3: { nid: 1797764599731, hash: ti8d6xwg, sync: fnwc3fi6 }
  q-3atb: { nid: 1797764599791, hash: sicc35rn, sync: q8e4icvn }
---
## CPU Architectures #card

AMD64 and ARM64 are two different CPU architectures. They determine what kind of processor a computer uses and which compiled software it can run.

The main difference is how the CPU is designed.
^q-4vjg

## AMD64 (x86_64) #card

AMD64 = x86-64

- Originally developed by AMD.
    
- Uses the x86 instruction set, extended to 64-bit.
    
- Common in traditional desktop PCs, laptops, and servers.
    
- Used by Intel and AMD processors.
    

> [!example] Examples
> - AMD Ryzen processors
> - AMD EPYC server processors
> - Intel Core processors
> - Intel Xeon processors

Despite the name AMD64, Intel CPUs also support AMD64.
^q-28v6

## ARM64 (AArch64) #card

ARM64 = 64-bit ARM architecture

- Based on ARM's instruction set.
    
- Designed with power efficiency in mind.
    
- Common in smartphones, tablets, and increasingly laptops and servers.
    

> [!example] Examples
> - Apple M1, M2, M3, M4, M5
> - Qualcomm Snapdragon processors
> - AWS Graviton
> - Ampere server processors
^q-e5gb

## AMD64 vs. ARM64 #card

|Feature|AMD64|ARM64|
|---|---|---|
|Architecture|x86-64|ARM|
|Power efficiency|Generally lower|Generally higher|
|Performance|Excellent|Excellent|
|Compatibility|Broad traditional PC software support|Requires ARM-compatible software or emulation|
|Common usage|PCs and servers|Phones, Macs, servers|
^q-jfs5

## Software Downloads (`linux/amd64` vs. `linux/arm64`) #card

For example, when downloading Docker images or Linux applications, you might see:

linux/amd64

(Most traditional PCs)

Software compiled for AMD64 processors.

--

linux/arm64

ARM devices

Software compiled for 64-bit ARM processors.

If you download the wrong architecture, the application might not run, unless an emulation layer is available.
^q-i9a3

## Check CPU Architecture on Ubuntu #card

Run:

```
uname -m
```

Possible results:

```
x86_64    → AMD64
aarch64   → ARM64
```

You can also run:

```
lscpu
```

Look for `Architecture`.

One important thing to remember: AMD64 doesn't mean you must have an AMD processor. An Intel processor can be AMD64 too.

---
[[Backend]]
[[Architecture]]
[[Docker]]
^q-3atb
