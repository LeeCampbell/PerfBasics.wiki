## .NET Framework

```ini

Host Process Environment Information:
BenchmarkDotNet=v0.9.8.0
OS=Microsoft Windows NT 6.2.9200.0
Processor=Intel(R) Core(TM) i7-4702HQ CPU 2.20GHz, ProcessorCount=8
Frequency=2143482 ticks, Resolution=466.5306 ns, Timer=TSC
CLR=MS.NET 4.0.30319.42000, Arch=32-bit RELEASE
GC=Concurrent Workstation
JitModules=clrjit-v4.6.1590.0

Type=Division32BitBenchmarks  Mode=Throughput  GarbageCollection=Concurrent Workstation  

```

|                       Method | Platform |       Jit | Numerator | Denominator |     Median |    StdDev |         P0 |         Q1 |        P50 |         Q3 |        P90 |        P95 |       P100 |
----------------------------- |--------- |---------- |---------- |------------ |----------- |---------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |         **2** |           **2** |  **2.3099 ns** | **0.0377 ns** |  **2.1495 ns** |  **2.3044 ns** |  **2.3099 ns** |  **2.3180 ns** |  **2.3315 ns** |  **2.3351 ns** |  **2.4285 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |         2 |           2 |  8.6401 ns | 0.1173 ns |  8.2166 ns |  8.6047 ns |  8.6401 ns |  8.6562 ns |  8.6740 ns |  8.6804 ns |  8.7001 ns |
           Divide32BitInteger |      X64 |    RyuJit |         2 |           2 |  1.6504 ns | 0.0230 ns |  1.5150 ns |  1.6454 ns |  1.6504 ns |  1.6566 ns |  1.6628 ns |  1.6665 ns |  1.7342 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |         2 |           2 |  8.3274 ns | 0.0984 ns |  7.8686 ns |  8.2736 ns |  8.3274 ns |  8.3434 ns |  8.3691 ns |  8.3759 ns |  8.4119 ns |
           Divide32BitInteger |      X86 | LegacyJit |         2 |           2 |  1.6501 ns | 0.0347 ns |  1.4975 ns |  1.6446 ns |  1.6501 ns |  1.6585 ns |  1.6781 ns |  1.6981 ns |  1.7243 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |         2 |           2 | 12.9397 ns | 0.1683 ns | 12.4322 ns | 12.6358 ns | 12.9397 ns | 12.9583 ns | 12.9891 ns | 13.0110 ns | 13.0433 ns |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |         **2** |           **3** |  **2.3100 ns** | **0.0303 ns** |  **2.1630 ns** |  **2.3045 ns** |  **2.3100 ns** |  **2.3187 ns** |  **2.3303 ns** |  **2.3645 ns** |  **2.4168 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |         2 |           3 |  8.6465 ns | 0.0723 ns |  8.2599 ns |  8.6290 ns |  8.6465 ns |  8.6590 ns |  8.6691 ns |  8.6837 ns |  8.7116 ns |
           Divide32BitInteger |      X64 |    RyuJit |         2 |           3 |  1.6488 ns | 0.0308 ns |  1.4948 ns |  1.6436 ns |  1.6488 ns |  1.6555 ns |  1.6671 ns |  1.6716 ns |  1.7315 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |         2 |           3 |  8.3284 ns | 0.1106 ns |  7.8435 ns |  8.3017 ns |  8.3284 ns |  8.3465 ns |  8.3627 ns |  8.3684 ns |  8.6989 ns |
           Divide32BitInteger |      X86 | LegacyJit |         2 |           3 |  1.6479 ns | 0.0259 ns |  1.5063 ns |  1.6424 ns |  1.6479 ns |  1.6556 ns |  1.6660 ns |  1.6707 ns |  1.7160 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |         2 |           3 | 12.9330 ns | 0.2029 ns | 12.0800 ns | 12.8582 ns | 12.9330 ns | 12.9533 ns | 12.9828 ns | 12.9971 ns | 13.0762 ns |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |        **10** |           **2** |  **2.3109 ns** | **0.0236 ns** |  **2.1723 ns** |  **2.3028 ns** |  **2.3109 ns** |  **2.3170 ns** |  **2.3258 ns** |  **2.3310 ns** |  **2.3657 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |        10 |           2 |  8.6446 ns | 0.0527 ns |  8.3066 ns |  8.6281 ns |  8.6446 ns |  8.6589 ns |  8.6713 ns |  8.6759 ns |  8.7931 ns |
           Divide32BitInteger |      X64 |    RyuJit |        10 |           2 |  1.6490 ns | 0.0301 ns |  1.5085 ns |  1.6435 ns |  1.6490 ns |  1.6546 ns |  1.6608 ns |  1.6663 ns |  1.7178 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |        10 |           2 |  8.3283 ns | 0.0457 ns |  8.1974 ns |  8.3070 ns |  8.3283 ns |  8.3446 ns |  8.3580 ns |  8.3664 ns |  8.3808 ns |
           Divide32BitInteger |      X86 | LegacyJit |        10 |           2 |  1.6482 ns | 0.0147 ns |  1.5436 ns |  1.6435 ns |  1.6482 ns |  1.6539 ns |  1.6600 ns |  1.6642 ns |  1.7017 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |        10 |           2 | 12.9204 ns | 0.1735 ns | 12.3506 ns | 12.6297 ns | 12.9204 ns | 12.9503 ns | 12.9690 ns | 12.9937 ns | 13.1779 ns |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |        **10** |           **3** |  **2.3104 ns** | **0.0360 ns** |  **2.1536 ns** |  **2.3039 ns** |  **2.3104 ns** |  **2.3195 ns** |  **2.3280 ns** |  **2.3408 ns** |  **2.5056 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |        10 |           3 |  8.6400 ns | 0.0678 ns |  8.2345 ns |  8.5890 ns |  8.6400 ns |  8.6593 ns |  8.6746 ns |  8.6870 ns |  8.7145 ns |
           Divide32BitInteger |      X64 |    RyuJit |        10 |           3 |  1.6492 ns | 0.0269 ns |  1.4904 ns |  1.6452 ns |  1.6492 ns |  1.6566 ns |  1.6620 ns |  1.6670 ns |  1.6858 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |        10 |           3 |  8.3333 ns | 0.0987 ns |  7.9033 ns |  8.3155 ns |  8.3333 ns |  8.3469 ns |  8.3589 ns |  8.3633 ns |  8.4333 ns |
           Divide32BitInteger |      X86 | LegacyJit |        10 |           3 |  1.6488 ns | 0.0193 ns |  1.4947 ns |  1.6447 ns |  1.6488 ns |  1.6541 ns |  1.6621 ns |  1.6658 ns |  1.7019 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |        10 |           3 | 12.9482 ns | 0.1243 ns | 12.4364 ns | 12.9269 ns | 12.9482 ns | 12.9773 ns | 13.0139 ns | 13.0304 ns | 13.4101 ns |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |      **1000** |           **2** |  **2.3096 ns** | **0.0362 ns** |  **2.1479 ns** |  **2.3046 ns** |  **2.3096 ns** |  **2.3180 ns** |  **2.3380 ns** |  **2.3737 ns** |  **2.4087 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |      1000 |           2 |  8.6384 ns | 0.0741 ns |  8.2241 ns |  8.6071 ns |  8.6384 ns |  8.6526 ns |  8.6718 ns |  8.6774 ns |  8.6953 ns |
           Divide32BitInteger |      X64 |    RyuJit |      1000 |           2 |  1.6465 ns | 0.0243 ns |  1.5107 ns |  1.6414 ns |  1.6465 ns |  1.6521 ns |  1.6589 ns |  1.6649 ns |  1.6836 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |      1000 |           2 |  8.3281 ns | 0.1036 ns |  7.9043 ns |  8.3179 ns |  8.3281 ns |  8.3457 ns |  8.3605 ns |  8.3724 ns |  8.4128 ns |
           Divide32BitInteger |      X86 | LegacyJit |      1000 |           2 |  1.6498 ns | 0.0464 ns |  1.5113 ns |  1.6449 ns |  1.6498 ns |  1.6569 ns |  1.6789 ns |  1.7113 ns |  1.9765 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |      1000 |           2 | 12.8940 ns | 0.1753 ns | 12.3663 ns | 12.6372 ns | 12.8940 ns | 12.9607 ns | 12.9922 ns | 13.0383 ns | 13.1756 ns |
           **Divide32BitInteger** |      **X64** | **LegacyJit** |      **1000** |           **3** |  **2.3073 ns** | **0.0535 ns** |  **2.1469 ns** |  **2.3034 ns** |  **2.3073 ns** |  **2.3152 ns** |  **2.3264 ns** |  **2.3329 ns** |  **2.5666 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |      1000 |           3 |  8.6480 ns | 0.0667 ns |  8.2629 ns |  8.6353 ns |  8.6480 ns |  8.6761 ns |  8.6950 ns |  8.7035 ns |  8.7341 ns |
           Divide32BitInteger |      X64 |    RyuJit |      1000 |           3 |  1.6476 ns | 0.0357 ns |  1.4898 ns |  1.6428 ns |  1.6476 ns |  1.6586 ns |  1.6675 ns |  1.6764 ns |  1.7503 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |      1000 |           3 |  8.3327 ns | 0.0338 ns |  8.1891 ns |  8.3222 ns |  8.3327 ns |  8.3499 ns |  8.3602 ns |  8.3729 ns |  8.4315 ns |
           Divide32BitInteger |      X86 | LegacyJit |      1000 |           3 |  1.6492 ns | 0.0371 ns |  1.4930 ns |  1.6443 ns |  1.6492 ns |  1.6565 ns |  1.6684 ns |  1.6781 ns |  1.7288 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |      1000 |           3 | 12.9189 ns | 0.0890 ns | 12.4310 ns | 12.8793 ns | 12.9189 ns | 12.9430 ns | 12.9757 ns | 13.0031 ns | 13.0314 ns |

## .NET Core

```ini

Host Process Environment Information:
BenchmarkDotNet=v0.9.8.0
OS=Windows
Processor=?, ProcessorCount=8
Frequency=2143482 ticks, Resolution=466.5306 ns, Timer=TSC
CLR=CORE, Arch=64-bit ? [RyuJIT]
GC=Concurrent Workstation
JitModules=?
dotnet cli version: 1.0.0-preview3-003223

Type=Division32BitBenchmarks  Mode=Throughput  Toolchain=Core  
GarbageCollection=Concurrent Workstation  

```

|                       Method | Numerator | Denominator |    Median |    StdDev |        P0 |        Q1 |       P50 |        Q3 |       P90 |       P95 |      P100 |
----------------------------- |---------- |------------ |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |
           **Divide32BitInteger** |         **2** |           **2** | **1.6464 ns** | **0.0465 ns** | **1.4795 ns** | **1.6386 ns** | **1.6464 ns** | **1.6556 ns** | **1.6662 ns** | **1.6764 ns** | **1.7299 ns** |
 Divide32BitIntegerAtomically |         2 |           2 | 8.3039 ns | 0.1065 ns | 7.8526 ns | 8.2397 ns | 8.3039 ns | 8.3349 ns | 8.3700 ns | 8.3890 ns | 8.8411 ns |
           **Divide32BitInteger** |         **2** |           **3** | **1.6462 ns** | **0.0395 ns** | **1.4895 ns** | **1.6402 ns** | **1.6462 ns** | **1.6570 ns** | **1.6673 ns** | **1.6745 ns** | **1.7144 ns** |
 Divide32BitIntegerAtomically |         2 |           3 | 8.2912 ns | 0.1552 ns | 7.8817 ns | 8.2291 ns | 8.2912 ns | 8.3346 ns | 8.3535 ns | 8.3584 ns | 8.4224 ns |
           **Divide32BitInteger** |        **10** |           **2** | **1.6476 ns** | **0.0396 ns** | **1.4906 ns** | **1.6425 ns** | **1.6476 ns** | **1.6568 ns** | **1.6682 ns** | **1.6759 ns** | **1.7979 ns** |
 Divide32BitIntegerAtomically |        10 |           2 | 8.3017 ns | 0.1264 ns | 7.8719 ns | 8.2613 ns | 8.3017 ns | 8.3312 ns | 8.3468 ns | 8.3579 ns | 8.4737 ns |
           **Divide32BitInteger** |        **10** |           **3** | **1.6499 ns** | **0.0320 ns** | **1.4968 ns** | **1.6439 ns** | **1.6499 ns** | **1.6592 ns** | **1.6738 ns** | **1.6939 ns** | **1.7285 ns** |
 Divide32BitIntegerAtomically |        10 |           3 | 8.2689 ns | 0.1073 ns | 7.8620 ns | 8.2395 ns | 8.2689 ns | 8.3264 ns | 8.3515 ns | 8.3772 ns | 8.4579 ns |
           **Divide32BitInteger** |      **1000** |           **2** | **1.6513 ns** | **0.0314 ns** | **1.5008 ns** | **1.6454 ns** | **1.6513 ns** | **1.6613 ns** | **1.6763 ns** | **1.6849 ns** | **1.7194 ns** |
 Divide32BitIntegerAtomically |      1000 |           2 | 8.3117 ns | 0.1063 ns | 7.9045 ns | 8.2431 ns | 8.3117 ns | 8.3400 ns | 8.3640 ns | 8.3755 ns | 8.4070 ns |
           **Divide32BitInteger** |      **1000** |           **3** | **1.6493 ns** | **0.0256 ns** | **1.4949 ns** | **1.6441 ns** | **1.6493 ns** | **1.6608 ns** | **1.6827 ns** | **1.7076 ns** | **1.7276 ns** |
 Divide32BitIntegerAtomically |      1000 |           3 | 8.2548 ns | 0.0785 ns | 7.8948 ns | 8.2345 ns | 8.2548 ns | 8.2813 ns | 8.3146 ns | 8.3195 ns | 8.4477 ns |
