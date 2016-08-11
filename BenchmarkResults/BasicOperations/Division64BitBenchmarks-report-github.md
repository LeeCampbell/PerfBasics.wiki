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

Type=Division64BitBenchmarks  Mode=Throughput  GarbageCollection=Concurrent Workstation  

```

|                       Method | Platform |       Jit | Numerator | Denominator |     Median |    StdDev |         P0 |         Q1 |        P50 |         Q3 |        P90 |        P95 |       P100 |
----------------------------- |--------- |---------- |---------- |------------ |----------- |---------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |         **2** |           **2** |  **9.3056 ns** | **0.0504 ns** |  **9.0601 ns** |  **9.2903 ns** |  **9.3056 ns** |  **9.3193 ns** |  **9.3389 ns** |  **9.3482 ns** |  **9.3881 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |         2 |           2 | 14.2241 ns | 0.0633 ns | 13.9802 ns | 14.1695 ns | 14.2241 ns | 14.2610 ns | 14.2821 ns | 14.2922 ns | 14.3071 ns |
           Divide64BitInteger |      X64 |    RyuJit |         2 |           2 |  8.3283 ns | 0.0814 ns |  7.9346 ns |  8.3128 ns |  8.3283 ns |  8.3471 ns |  8.3704 ns |  8.3871 ns |  8.4198 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |         2 |           2 | 12.9843 ns | 0.1517 ns | 12.4640 ns | 12.9372 ns | 12.9843 ns | 13.0316 ns | 13.0741 ns | 13.0800 ns | 13.2194 ns |
           Divide64BitInteger |      X86 | LegacyJit |         2 |           2 |  6.3431 ns | 0.0609 ns |  6.0606 ns |  6.3327 ns |  6.3431 ns |  6.3572 ns |  6.3723 ns |  6.3896 ns |  6.4517 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |         2 |           2 | 36.2132 ns | 2.9436 ns | 33.3282 ns | 36.1107 ns | 36.2132 ns | 39.8522 ns | 42.2968 ns | 43.6678 ns | 49.1919 ns |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |         **2** |           **3** |  **9.2986 ns** | **0.0698 ns** |  **8.9951 ns** |  **9.2818 ns** |  **9.2986 ns** |  **9.3121 ns** |  **9.3247 ns** |  **9.3321 ns** |  **9.7044 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |         2 |           3 | 14.2517 ns | 0.5117 ns | 13.7381 ns | 14.2194 ns | 14.2517 ns | 14.2985 ns | 15.5360 ns | 15.5444 ns | 15.6205 ns |
           Divide64BitInteger |      X64 |    RyuJit |         2 |           3 |  8.3346 ns | 0.0925 ns |  7.8718 ns |  8.3198 ns |  8.3346 ns |  8.3481 ns |  8.3658 ns |  8.4004 ns |  8.4804 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |         2 |           3 | 12.9958 ns | 3.0867 ns | 12.5369 ns | 12.9433 ns | 12.9958 ns | 13.1529 ns | 21.7000 ns | 21.7494 ns | 21.8458 ns |
           Divide64BitInteger |      X86 | LegacyJit |         2 |           3 |  6.3412 ns | 0.0447 ns |  6.0487 ns |  6.3331 ns |  6.3412 ns |  6.3552 ns |  6.3745 ns |  6.3913 ns |  6.4322 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |         2 |           3 | 34.5685 ns | 0.7739 ns | 34.3543 ns | 34.5313 ns | 34.5685 ns | 36.1176 ns | 36.1691 ns | 36.2145 ns | 36.2764 ns |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |        **10** |           **2** |  **9.3053 ns** | **0.1227 ns** |  **8.8664 ns** |  **9.2898 ns** |  **9.3053 ns** |  **9.3251 ns** |  **9.3369 ns** |  **9.3385 ns** |  **9.4289 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |        10 |           2 | 14.2321 ns | 0.1024 ns | 13.7236 ns | 14.2113 ns | 14.2321 ns | 14.2563 ns | 14.2750 ns | 14.2966 ns | 14.3557 ns |
           Divide64BitInteger |      X64 |    RyuJit |        10 |           2 |  8.3179 ns | 0.0834 ns |  7.9484 ns |  8.2511 ns |  8.3179 ns |  8.3338 ns |  8.3464 ns |  8.3591 ns |  8.4014 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |        10 |           2 | 13.1214 ns | 0.1318 ns | 12.7212 ns | 12.9778 ns | 13.1214 ns | 13.1782 ns | 13.2332 ns | 13.2522 ns | 13.2986 ns |
           Divide64BitInteger |      X86 | LegacyJit |        10 |           2 |  6.3411 ns | 0.0597 ns |  6.0220 ns |  6.3316 ns |  6.3411 ns |  6.3507 ns |  6.3598 ns |  6.3775 ns |  6.4128 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |        10 |           2 | 34.5374 ns | 0.7915 ns | 34.0406 ns | 34.4926 ns | 34.5374 ns | 36.1105 ns | 36.1325 ns | 36.1800 ns | 36.2447 ns |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |        **10** |           **3** |  **9.3002 ns** | **0.0524 ns** |  **9.0979 ns** |  **9.2840 ns** |  **9.3002 ns** |  **9.3170 ns** |  **9.3302 ns** |  **9.3452 ns** |  **9.4352 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |        10 |           3 | 14.2383 ns | 0.0703 ns | 14.0094 ns | 14.1910 ns | 14.2383 ns | 14.2735 ns | 14.3112 ns | 14.3194 ns | 14.3560 ns |
           Divide64BitInteger |      X64 |    RyuJit |        10 |           3 |  8.3275 ns | 0.0736 ns |  7.9536 ns |  8.3156 ns |  8.3275 ns |  8.3407 ns |  8.3603 ns |  8.3746 ns |  8.4482 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |        10 |           3 | 12.9621 ns | 0.1475 ns | 12.4168 ns | 12.9235 ns | 12.9621 ns | 13.0303 ns | 13.1197 ns | 13.1640 ns | 13.2583 ns |
           Divide64BitInteger |      X86 | LegacyJit |        10 |           3 |  6.3383 ns | 0.0597 ns |  6.0498 ns |  6.2865 ns |  6.3383 ns |  6.3514 ns |  6.3619 ns |  6.3796 ns |  6.4112 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |        10 |           3 | 36.2005 ns | 3.2423 ns | 34.4560 ns | 34.7427 ns | 36.2005 ns | 41.0410 ns | 42.4901 ns | 43.4354 ns | 44.4491 ns |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |      **1000** |           **2** |  **9.3069 ns** | **0.0897 ns** |  **8.9233 ns** |  **9.2973 ns** |  **9.3069 ns** |  **9.3282 ns** |  **9.3417 ns** |  **9.3497 ns** |  **9.4282 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |      1000 |           2 | 14.2327 ns | 0.1573 ns | 13.6923 ns | 14.2108 ns | 14.2327 ns | 14.2639 ns | 14.3071 ns | 14.3226 ns | 14.4126 ns |
           Divide64BitInteger |      X64 |    RyuJit |      1000 |           2 |  8.3357 ns | 0.2000 ns |  7.9745 ns |  8.3273 ns |  8.3357 ns |  8.3560 ns |  8.5198 ns |  8.9172 ns |  9.1545 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |      1000 |           2 | 12.9976 ns | 0.0900 ns | 12.6647 ns | 12.9606 ns | 12.9976 ns | 13.0422 ns | 13.1193 ns | 13.1452 ns | 13.2917 ns |
           Divide64BitInteger |      X86 | LegacyJit |      1000 |           2 |  6.3453 ns | 0.0389 ns |  6.0885 ns |  6.3353 ns |  6.3453 ns |  6.3586 ns |  6.3708 ns |  6.3790 ns |  6.4903 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |      1000 |           2 | 36.1770 ns | 2.9394 ns | 33.6218 ns | 34.7086 ns | 36.1770 ns | 39.6654 ns | 41.4600 ns | 43.1836 ns | 50.3986 ns |
           **Divide64BitInteger** |      **X64** | **LegacyJit** |      **1000** |           **3** |  **9.2829 ns** | **0.1581 ns** |  **8.8286 ns** |  **9.2299 ns** |  **9.2829 ns** |  **9.3053 ns** |  **9.3258 ns** |  **9.3342 ns** |  **9.7739 ns** |
 Divide32BitIntegerAtomically |      X64 | LegacyJit |      1000 |           3 | 14.2412 ns | 0.1546 ns | 13.6115 ns | 14.2110 ns | 14.2412 ns | 14.2741 ns | 14.3131 ns | 14.3258 ns | 14.3787 ns |
           Divide64BitInteger |      X64 |    RyuJit |      1000 |           3 |  8.3276 ns | 0.0673 ns |  7.9794 ns |  8.3173 ns |  8.3276 ns |  8.3387 ns |  8.3644 ns |  8.3715 ns |  8.3864 ns |
 Divide32BitIntegerAtomically |      X64 |    RyuJit |      1000 |           3 | 12.9689 ns | 0.0851 ns | 12.5653 ns | 12.9234 ns | 12.9689 ns | 13.0095 ns | 13.0556 ns | 13.0880 ns | 13.1723 ns |
           Divide64BitInteger |      X86 | LegacyJit |      1000 |           3 |  6.3383 ns | 0.0708 ns |  6.0163 ns |  6.3229 ns |  6.3383 ns |  6.3525 ns |  6.3631 ns |  6.3699 ns |  6.3927 ns |
 Divide32BitIntegerAtomically |      X86 | LegacyJit |      1000 |           3 | 39.7098 ns | 2.9168 ns | 34.5064 ns | 38.6625 ns | 39.7098 ns | 41.0766 ns | 42.6677 ns | 43.8431 ns | 46.2484 ns |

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

Type=Division64BitBenchmarks  Mode=Throughput  Toolchain=Core  
GarbageCollection=Concurrent Workstation  

```

|                       Method | Numerator | Denominator |     Median |    StdDev |         P0 |         Q1 |        P50 |         Q3 |        P90 |        P95 |       P100 |
----------------------------- |---------- |------------ |----------- |---------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
           **Divide64BitInteger** |         **2** |           **2** |  **8.2544 ns** | **0.1420 ns** |  **7.8281 ns** |  **8.2297 ns** |  **8.2544 ns** |  **8.3212 ns** |  **8.3456 ns** |  **8.3528 ns** |  **8.6463 ns** |
 Divide32BitIntegerAtomically |         2 |           2 | 12.9257 ns | 0.1635 ns | 12.4547 ns | 12.8742 ns | 12.9257 ns | 12.9510 ns | 12.9879 ns | 13.0204 ns | 13.1306 ns |
           **Divide64BitInteger** |         **2** |           **3** |  **8.3180 ns** | **0.1057 ns** |  **7.8378 ns** |  **8.2558 ns** |  **8.3180 ns** |  **8.3338 ns** |  **8.3430 ns** |  **8.3498 ns** |  **8.3734 ns** |
 Divide32BitIntegerAtomically |         2 |           3 | 12.9874 ns | 0.1618 ns | 12.4142 ns | 12.9370 ns | 12.9874 ns | 13.0693 ns | 13.1154 ns | 13.1330 ns | 13.3287 ns |
           **Divide64BitInteger** |        **10** |           **2** |  **8.2992 ns** | **0.1126 ns** |  **7.8772 ns** |  **8.2378 ns** |  **8.2992 ns** |  **8.3228 ns** |  **8.3364 ns** |  **8.3548 ns** |  **8.3864 ns** |
 Divide32BitIntegerAtomically |        10 |           2 | 12.9715 ns | 0.0930 ns | 12.5420 ns | 12.9056 ns | 12.9715 ns | 13.0192 ns | 13.0419 ns | 13.0754 ns | 13.2848 ns |
           **Divide64BitInteger** |        **10** |           **3** |  **8.3194 ns** | **0.0989 ns** |  **7.9365 ns** |  **8.2447 ns** |  **8.3194 ns** |  **8.3405 ns** |  **8.3525 ns** |  **8.3617 ns** |  **8.3842 ns** |
 Divide32BitIntegerAtomically |        10 |           3 | 12.9806 ns | 0.2010 ns | 12.3830 ns | 12.9004 ns | 12.9806 ns | 13.0236 ns | 13.0845 ns | 13.1431 ns | 13.1807 ns |
           **Divide64BitInteger** |      **1000** |           **2** |  **8.2775 ns** | **0.1072 ns** |  **7.8543 ns** |  **8.2393 ns** |  **8.2775 ns** |  **8.3172 ns** |  **8.3333 ns** |  **8.3492 ns** |  **8.3809 ns** |
 Divide32BitIntegerAtomically |      1000 |           2 | 13.0162 ns | 0.1030 ns | 12.8385 ns | 12.9366 ns | 13.0162 ns | 13.0960 ns | 13.1248 ns | 13.1434 ns | 13.3692 ns |
           **Divide64BitInteger** |      **1000** |           **3** |  **8.2719 ns** | **0.1649 ns** |  **7.8430 ns** |  **8.2257 ns** |  **8.2719 ns** |  **8.3320 ns** |  **8.3672 ns** |  **8.3990 ns** |  **8.8252 ns** |
 Divide32BitIntegerAtomically |      1000 |           3 | 13.0215 ns | 0.1444 ns | 12.5030 ns | 12.9374 ns | 13.0215 ns | 13.1144 ns | 13.1853 ns | 13.2280 ns | 13.2987 ns |
