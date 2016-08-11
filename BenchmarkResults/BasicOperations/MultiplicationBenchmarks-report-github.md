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

Type=MultiplicationBenchmarks  Mode=Throughput  GarbageCollection=Concurrent Workstation  

```

|                         Method | Platform |       Jit | Multiplier |     Median |    StdDev |         P0 |         Q1 |        P50 |         Q3 |        P90 |        P95 |       P100 |
------------------------------- |--------- |---------- |----------- |----------- |---------- |----------- |----------- |----------- |----------- |----------- |----------- |----------- |
           **Multiply32BitInteger** |      **X64** | **LegacyJit** |          **2** |  **0.9897 ns** | **0.0259 ns** |  **0.8774 ns** |  **0.9861 ns** |  **0.9897 ns** |  **0.9935 ns** |  **0.9977 ns** |  **1.0008 ns** |  **1.0913 ns** |
           Multiply64BitInteger |      X64 | LegacyJit |          2 |  0.6532 ns | 0.0242 ns |  0.5509 ns |  0.6490 ns |  0.6532 ns |  0.6562 ns |  0.6611 ns |  0.6642 ns |  0.7388 ns |
 Multiply32BitIntegerAtomically |      X64 | LegacyJit |          2 |  9.5927 ns | 0.0335 ns |  9.4949 ns |  9.5779 ns |  9.5927 ns |  9.6060 ns |  9.6224 ns |  9.6327 ns |  9.6358 ns |
 Multiply64BitIntegerAtomically |      X64 | LegacyJit |          2 |  9.2348 ns | 0.8914 ns |  8.8309 ns |  9.2143 ns |  9.2348 ns |  9.2564 ns | 11.8599 ns | 11.8689 ns | 11.9292 ns |
           Multiply32BitInteger |      X64 |    RyuJit |          2 |  0.6598 ns | 0.0263 ns |  0.5411 ns |  0.6570 ns |  0.6598 ns |  0.6641 ns |  0.6689 ns |  0.6761 ns |  0.7420 ns |
           Multiply64BitInteger |      X64 |    RyuJit |          2 |  0.3309 ns | 0.0233 ns |  0.2254 ns |  0.3279 ns |  0.3309 ns |  0.3347 ns |  0.3386 ns |  0.3411 ns |  0.3600 ns |
 Multiply32BitIntegerAtomically |      X64 |    RyuJit |          2 |  9.6959 ns | 0.0979 ns |  9.2474 ns |  9.6824 ns |  9.6959 ns |  9.7098 ns |  9.7368 ns |  9.7499 ns |  9.8333 ns |
 Multiply64BitIntegerAtomically |      X64 |    RyuJit |          2 |  9.6531 ns | 0.1241 ns |  9.1834 ns |  9.6353 ns |  9.6531 ns |  9.6692 ns |  9.6905 ns |  9.7006 ns |  9.7602 ns |
           Multiply32BitInteger |      X86 | LegacyJit |          2 |  0.6602 ns | 0.0256 ns |  0.5376 ns |  0.6572 ns |  0.6602 ns |  0.6638 ns |  0.6684 ns |  0.6709 ns |  0.7172 ns |
           Multiply64BitInteger |      X86 | LegacyJit |          2 |  3.1796 ns | 0.0224 ns |  3.1002 ns |  3.1743 ns |  3.1796 ns |  3.1883 ns |  3.2060 ns |  3.2132 ns |  3.3397 ns |
 Multiply32BitIntegerAtomically |      X86 | LegacyJit |          2 |  9.6385 ns | 0.1024 ns |  9.1906 ns |  9.6264 ns |  9.6385 ns |  9.6542 ns |  9.6696 ns |  9.6760 ns |  9.7837 ns |
 Multiply64BitIntegerAtomically |      X86 | LegacyJit |          2 | 26.4793 ns | 0.0487 ns | 26.3862 ns | 26.4359 ns | 26.4793 ns | 26.5064 ns | 26.5391 ns | 26.5533 ns | 26.5702 ns |
           **Multiply32BitInteger** |      **X64** | **LegacyJit** |          **3** |  **0.9894 ns** | **0.0263 ns** |  **0.8733 ns** |  **0.9863 ns** |  **0.9894 ns** |  **0.9940 ns** |  **0.9989 ns** |  **1.0028 ns** |  **1.0153 ns** |
           Multiply64BitInteger |      X64 | LegacyJit |          3 |  0.6528 ns | 0.0147 ns |  0.5437 ns |  0.6492 ns |  0.6528 ns |  0.6571 ns |  0.6616 ns |  0.6638 ns |  0.6842 ns |
 Multiply32BitIntegerAtomically |      X64 | LegacyJit |          3 |  9.5852 ns | 0.0652 ns |  9.2258 ns |  9.5650 ns |  9.5852 ns |  9.6044 ns |  9.6152 ns |  9.6250 ns |  9.6604 ns |
 Multiply64BitIntegerAtomically |      X64 | LegacyJit |          3 |  9.2201 ns | 0.1250 ns |  8.7892 ns |  9.1969 ns |  9.2201 ns |  9.2751 ns |  9.3088 ns |  9.3364 ns |  9.4241 ns |
           Multiply32BitInteger |      X64 |    RyuJit |          3 |  0.6599 ns | 0.0227 ns |  0.5473 ns |  0.6567 ns |  0.6599 ns |  0.6640 ns |  0.6686 ns |  0.6703 ns |  0.7281 ns |
           Multiply64BitInteger |      X64 |    RyuJit |          3 |  0.3312 ns | 0.3515 ns |  0.2230 ns |  0.3281 ns |  0.3312 ns |  0.3354 ns |  0.3429 ns |  0.4113 ns |  2.3298 ns |
 Multiply32BitIntegerAtomically |      X64 |    RyuJit |          3 |  9.7009 ns | 0.0813 ns |  9.2505 ns |  9.6917 ns |  9.7009 ns |  9.7181 ns |  9.7279 ns |  9.7377 ns |  9.7543 ns |
 Multiply64BitIntegerAtomically |      X64 |    RyuJit |          3 |  9.6523 ns | 0.0858 ns |  9.2331 ns |  9.6387 ns |  9.6523 ns |  9.6654 ns |  9.6806 ns |  9.6888 ns |  9.7678 ns |
           Multiply32BitInteger |      X86 | LegacyJit |          3 |  0.6601 ns | 0.0283 ns |  0.5441 ns |  0.6566 ns |  0.6601 ns |  0.6645 ns |  0.6748 ns |  0.6973 ns |  0.7349 ns |
           Multiply64BitInteger |      X86 | LegacyJit |          3 |  3.1779 ns | 0.0190 ns |  3.0026 ns |  3.1735 ns |  3.1779 ns |  3.1866 ns |  3.1918 ns |  3.1977 ns |  3.2282 ns |
 Multiply32BitIntegerAtomically |      X86 | LegacyJit |          3 |  9.6393 ns | 0.0388 ns |  9.5114 ns |  9.6230 ns |  9.6393 ns |  9.6554 ns |  9.6730 ns |  9.6846 ns |  9.7094 ns |
 Multiply64BitIntegerAtomically |      X86 | LegacyJit |          3 | 26.4604 ns | 0.2305 ns | 25.4529 ns | 26.4295 ns | 26.4604 ns | 26.5099 ns | 26.5359 ns | 26.5488 ns | 26.6110 ns |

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

Type=MultiplicationBenchmarks  Mode=Throughput  Toolchain=Core  
GarbageCollection=Concurrent Workstation  

```

|                         Method | Multiplier |    Median |    StdDev |        P0 |        Q1 |       P50 |        Q3 |       P90 |       P95 |      P100 |
------------------------------- |----------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |
           **Multiply32BitInteger** |          **2** | **0.6589 ns** | **0.0219 ns** | **0.5415 ns** | **0.6562 ns** | **0.6589 ns** | **0.6634 ns** | **0.6686 ns** | **0.6738 ns** | **0.7555 ns** |
           Multiply64BitInteger |          2 | 0.3305 ns | 0.0169 ns | 0.2276 ns | 0.3277 ns | 0.3305 ns | 0.3346 ns | 0.3400 ns | 0.3472 ns | 0.3597 ns |
 Multiply32BitIntegerAtomically |          2 | 9.6608 ns | 0.1698 ns | 9.1738 ns | 9.5652 ns | 9.6608 ns | 9.6818 ns | 9.7045 ns | 9.7168 ns | 9.7516 ns |
 Multiply64BitIntegerAtomically |          2 | 9.6394 ns | 0.1002 ns | 9.1835 ns | 9.5906 ns | 9.6394 ns | 9.6535 ns | 9.6701 ns | 9.6790 ns | 9.7041 ns |
           **Multiply32BitInteger** |          **3** | **0.6607 ns** | **0.0192 ns** | **0.5533 ns** | **0.6572 ns** | **0.6607 ns** | **0.6649 ns** | **0.6711 ns** | **0.6870 ns** | **0.7517 ns** |
           Multiply64BitInteger |          3 | 0.3303 ns | 0.0257 ns | 0.2282 ns | 0.3272 ns | 0.3303 ns | 0.3349 ns | 0.3395 ns | 0.3483 ns | 0.4049 ns |
 Multiply32BitIntegerAtomically |          3 | 9.5989 ns | 0.1065 ns | 9.1540 ns | 9.5782 ns | 9.5989 ns | 9.6744 ns | 9.7083 ns | 9.7197 ns | 9.7407 ns |
 Multiply64BitIntegerAtomically |          3 | 9.5709 ns | 0.1341 ns | 9.1607 ns | 9.5459 ns | 9.5709 ns | 9.6278 ns | 9.6467 ns | 9.6536 ns | 9.6846 ns |
2BitIntegerAtomically |          3 | 2,332.6500 ns | 0.0000 ns | 2,332.6500 ns | 2,332.6500 ns | 2,332.6500 ns | 2,332.6500 ns | 2,332.6500 ns | 2,332.6500 ns | 2,332.6500 ns |
 Multiply64BitIntegerAtomically |          3 | 1,399.5900 ns | 0.0000 ns | 1,399.5900 ns | 1,399.5900 ns | 1,399.5900 ns | 1,399.5900 ns | 1,399.5900 ns | 1,399.5900 ns | 1,399.5900 ns |
