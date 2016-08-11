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

Type=AdditionBenchmarks  Mode=Throughput  GarbageCollection=Concurrent Workstation  

```

|                    Method | Platform |       Jit | Addend |     Median |    StdDev |         P0 |         Q1 |        P50 |         Q3 |        P90 |        P95 |       P100 |
-------------------------- |--------- |---------- |------- |----------- |---------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
           **Add32BitInteger** |      **X64** | **LegacyJit** |      **2** |  **0.3312 ns** | **0.0211 ns** |  **0.2423 ns** |  **0.3278 ns** |  **0.3312 ns** |  **0.3352 ns** |  **0.3392 ns** |  **0.3424 ns** |  **0.3578 ns** |
           Add64BitInteger |      X64 | LegacyJit |      2 |  0.1801 ns | 0.0556 ns |  0.0000 ns |  0.0908 ns |  0.1801 ns |  0.1919 ns |  0.1997 ns |  0.2026 ns |  0.2119 ns |
 Add32BitIntegerAtomically |      X64 | LegacyJit |      2 |  6.6564 ns | 0.0371 ns |  6.5360 ns |  6.6062 ns |  6.6564 ns |  6.6705 ns |  6.6853 ns |  6.6902 ns |  6.7048 ns |
 Add64BitIntegerAtomically |      X64 | LegacyJit |      2 |  6.6470 ns | 0.0826 ns |  6.2857 ns |  6.5892 ns |  6.6470 ns |  6.6689 ns |  6.6815 ns |  6.6987 ns |  6.7376 ns |
           Add32BitInteger |      X64 |    RyuJit |      2 |  0.0712 ns | 0.0295 ns |  0.0000 ns |  0.0625 ns |  0.0712 ns |  0.1037 ns |  0.1088 ns |  0.1123 ns |  0.1592 ns |
           Add64BitInteger |      X64 |    RyuJit |      2 |  0.3316 ns | 0.0195 ns |  0.2179 ns |  0.3288 ns |  0.3316 ns |  0.3361 ns |  0.3409 ns |  0.3443 ns |  0.3582 ns |
 Add32BitIntegerAtomically |      X64 |    RyuJit |      2 |  6.3514 ns | 0.0779 ns |  5.9814 ns |  6.3336 ns |  6.3514 ns |  6.3656 ns |  6.3775 ns |  6.3854 ns |  6.3956 ns |
 Add64BitIntegerAtomically |      X64 |    RyuJit |      2 |  6.3538 ns | 0.0657 ns |  5.9730 ns |  6.3373 ns |  6.3538 ns |  6.3679 ns |  6.3885 ns |  6.3962 ns |  6.4183 ns |
           Add32BitInteger |      X86 | LegacyJit |      2 |  0.1093 ns | 0.0584 ns |  0.0000 ns |  0.0035 ns |  0.1093 ns |  0.1221 ns |  0.1287 ns |  0.1325 ns |  0.1555 ns |
           Add64BitInteger |      X86 | LegacyJit |      2 |  1.0183 ns | 0.0190 ns |  0.9023 ns |  1.0154 ns |  1.0183 ns |  1.0217 ns |  1.0254 ns |  1.0272 ns |  1.0653 ns |
 Add32BitIntegerAtomically |      X86 | LegacyJit |      2 |  6.6637 ns | 0.0877 ns |  6.2767 ns |  6.6546 ns |  6.6637 ns |  6.6757 ns |  6.6970 ns |  6.7039 ns |  6.7285 ns |
 Add64BitIntegerAtomically |      X86 | LegacyJit |      2 | 10.3526 ns | 0.0943 ns |  9.8930 ns | 10.3336 ns | 10.3526 ns | 10.3683 ns | 10.3912 ns | 10.4019 ns | 10.5996 ns |
           **Add32BitInteger** |      **X64** | **LegacyJit** |    **100** |  **0.3307 ns** | **0.0354 ns** |  **0.2483 ns** |  **0.3277 ns** |  **0.3307 ns** |  **0.3349 ns** |  **0.3398 ns** |  **0.3446 ns** |  **0.5151 ns** |
           Add64BitInteger |      X64 | LegacyJit |    100 |  0.1851 ns | 0.0650 ns |  0.0000 ns |  0.0944 ns |  0.1851 ns |  0.1947 ns |  0.2076 ns |  0.2347 ns |  0.3382 ns |
 Add32BitIntegerAtomically |      X64 | LegacyJit |    100 |  6.6592 ns | 0.0724 ns |  6.3251 ns |  6.6354 ns |  6.6592 ns |  6.6743 ns |  6.6842 ns |  6.6938 ns |  6.7560 ns |
 Add64BitIntegerAtomically |      X64 | LegacyJit |    100 |  6.6626 ns | 0.0650 ns |  6.3493 ns |  6.6392 ns |  6.6626 ns |  6.6770 ns |  6.6931 ns |  6.7048 ns |  6.7116 ns |
           Add32BitInteger |      X64 |    RyuJit |    100 |  0.0759 ns | 0.0285 ns |  0.0000 ns |  0.0640 ns |  0.0759 ns |  0.1046 ns |  0.1093 ns |  0.1145 ns |  0.1965 ns |
           Add64BitInteger |      X64 |    RyuJit |    100 |  0.3310 ns | 0.0176 ns |  0.2287 ns |  0.3281 ns |  0.3310 ns |  0.3346 ns |  0.3386 ns |  0.3413 ns |  0.4189 ns |
 Add32BitIntegerAtomically |      X64 |    RyuJit |    100 |  6.3491 ns | 0.0741 ns |  5.9814 ns |  6.3273 ns |  6.3491 ns |  6.3660 ns |  6.3790 ns |  6.3882 ns |  6.4083 ns |
 Add64BitIntegerAtomically |      X64 |    RyuJit |    100 |  6.3483 ns | 0.0546 ns |  6.0786 ns |  6.3228 ns |  6.3483 ns |  6.3629 ns |  6.3779 ns |  6.3873 ns |  6.4092 ns |
           Add32BitInteger |      X86 | LegacyJit |    100 |  0.0151 ns | 0.0600 ns |  0.0000 ns |  0.0024 ns |  0.0151 ns |  0.1218 ns |  0.1309 ns |  0.1344 ns |  0.1529 ns |
           Add64BitInteger |      X86 | LegacyJit |    100 |  1.0184 ns | 0.0298 ns |  0.9007 ns |  1.0147 ns |  1.0184 ns |  1.0234 ns |  1.0284 ns |  1.0328 ns |  1.0913 ns |
 Add32BitIntegerAtomically |      X86 | LegacyJit |    100 |  6.6700 ns | 0.0592 ns |  6.3019 ns |  6.6579 ns |  6.6700 ns |  6.6843 ns |  6.6931 ns |  6.6981 ns |  6.7127 ns |
 Add64BitIntegerAtomically |      X86 | LegacyJit |    100 | 10.3582 ns | 0.0302 ns | 10.3117 ns | 10.3362 ns | 10.3582 ns | 10.3730 ns | 10.3972 ns | 10.4233 ns | 10.4624 ns |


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

Type=AdditionBenchmarks  Mode=Throughput  Toolchain=Core  
GarbageCollection=Concurrent Workstation  

```

|                    Method | Addend |    Median |    StdDev |        P0 |        Q1 |       P50 |        Q3 |       P90 |       P95 |      P100 |
-------------------------- |------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |
           **Add32BitInteger** |      **2** | **0.0028 ns** | **0.0112 ns** | **0.0000 ns** | **0.0000 ns** | **0.0028 ns** | **0.0069 ns** | **0.0116 ns** | **0.0163 ns** | **0.1412 ns** |
           Add64BitInteger |      2 | 0.0014 ns | 0.0141 ns | 0.0000 ns | 0.0000 ns | 0.0014 ns | 0.0050 ns | 0.0093 ns | 0.0137 ns | 0.0937 ns |
 Add32BitIntegerAtomically |      2 | 6.3212 ns | 0.0748 ns | 5.9956 ns | 6.2604 ns | 6.3212 ns | 6.3525 ns | 6.3745 ns | 6.3907 ns | 6.4611 ns |
 Add64BitIntegerAtomically |      2 | 6.3472 ns | 0.1267 ns | 5.9486 ns | 6.2612 ns | 6.3472 ns | 6.3646 ns | 6.3852 ns | 6.3938 ns | 6.4468 ns |
           **Add32BitInteger** |    **100** | **0.0015 ns** | **0.0080 ns** | **0.0000 ns** | **0.0000 ns** | **0.0015 ns** | **0.0056 ns** | **0.0113 ns** | **0.0144 ns** | **0.0839 ns** |
           Add64BitInteger |    100 | 0.0013 ns | 0.0058 ns | 0.0000 ns | 0.0000 ns | 0.0013 ns | 0.0063 ns | 0.0116 ns | 0.0162 ns | 0.0330 ns |
 Add32BitIntegerAtomically |    100 | 6.3294 ns | 0.1012 ns | 6.0125 ns | 6.2663 ns | 6.3294 ns | 6.3593 ns | 6.3777 ns | 6.3865 ns | 6.4499 ns |
 Add64BitIntegerAtomically |    100 | 6.3436 ns | 0.0683 ns | 6.0159 ns | 6.3136 ns | 6.3436 ns | 6.3636 ns | 6.3826 ns | 6.3964 ns | 6.4582 ns |
 Add32BitIntegerAtomically |    100 | 1,866.1200 ns | 0.0000 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns |
 Add64BitIntegerAtomically |    100 | 1,866.1200 ns | 0.0000 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns | 1,866.1200 ns |
