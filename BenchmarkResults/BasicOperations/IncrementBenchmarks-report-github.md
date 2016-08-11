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

Type=IncrementBenchmarks  Mode=Throughput  GarbageCollection=Concurrent Workstation  

```

|                           Method | Platform |       Jit |    Median |    StdDev |   Scaled |        P0 |        Q1 |       P50 |        Q3 |       P90 |       P95 |      P100 |
--------------------------------- |--------- |---------- |---------- |---------- |--------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |
            Increment32BitInteger |      X64 | LegacyJit | 0.0027 ns | 0.0461 ns |     1.00 | 0.0000 ns | 0.0000 ns | 0.0027 ns | 0.0157 ns | 0.0406 ns | 0.0557 ns | 0.5270 ns |
            Increment64BitInteger |      X64 | LegacyJit | 0.0037 ns | 0.0168 ns |     1.36 | 0.0000 ns | 0.0000 ns | 0.0037 ns | 0.0169 ns | 0.0391 ns | 0.0518 ns | 0.0694 ns |
 InterlockedIncrement32BitInteger |      X64 | LegacyJit | 6.7985 ns | 0.1270 ns | 2,472.67 | 6.5126 ns | 6.6894 ns | 6.7985 ns | 6.8930 ns | 6.9303 ns | 6.9630 ns | 7.0969 ns |
 InterlockedIncrement64BitInteger |      X64 | LegacyJit | 6.7188 ns | 0.4746 ns | 2,443.67 | 6.5226 ns | 6.6163 ns | 6.7188 ns | 6.8457 ns | 7.0514 ns | 8.2239 ns | 8.3636 ns |
            Increment32BitInteger |      X64 |    RyuJit | 0.0000 ns | 0.0185 ns |        ? | 0.0000 ns | 0.0000 ns | 0.0000 ns | 0.0091 ns | 0.0403 ns | 0.0527 ns | 0.1087 ns |
            Increment64BitInteger |      X64 |    RyuJit | 0.4916 ns | 0.0228 ns |        ? | 0.3758 ns | 0.4873 ns | 0.4916 ns | 0.4949 ns | 0.4997 ns | 0.5031 ns | 0.5346 ns |
 InterlockedIncrement32BitInteger |      X64 |    RyuJit | 6.3532 ns | 0.0665 ns |        ? | 5.9690 ns | 6.3404 ns | 6.3532 ns | 6.3665 ns | 6.3768 ns | 6.3875 ns | 6.4596 ns |
 InterlockedIncrement64BitInteger |      X64 |    RyuJit | 6.3553 ns | 0.1370 ns |        ? | 6.0359 ns | 6.3426 ns | 6.3553 ns | 6.3735 ns | 6.4543 ns | 6.7494 ns | 6.8051 ns |
            Increment32BitInteger |      X86 | LegacyJit | 0.0012 ns | 0.0058 ns |     1.00 | 0.0000 ns | 0.0000 ns | 0.0012 ns | 0.0056 ns | 0.0105 ns | 0.0146 ns | 0.0352 ns |
            Increment64BitInteger |      X86 | LegacyJit | 0.3338 ns | 0.0353 ns |   279.60 | 0.2505 ns | 0.3303 ns | 0.3338 ns | 0.3381 ns | 0.3466 ns | 0.3649 ns | 0.5673 ns |
 InterlockedIncrement32BitInteger |      X86 | LegacyJit | 6.6966 ns | 0.0563 ns | 5,608.68 | 6.4267 ns | 6.6877 ns | 6.6966 ns | 6.7133 ns | 6.7351 ns | 6.7415 ns | 6.8175 ns |
 InterlockedIncrement64BitInteger |      X86 | LegacyJit | 9.6698 ns | 0.1213 ns | 8,098.77 | 9.2250 ns | 9.6283 ns | 9.6698 ns | 9.6879 ns | 9.7059 ns | 9.7340 ns | 9.8791 ns |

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

Type=IncrementBenchmarks  Mode=Throughput  Toolchain=Core  
GarbageCollection=Concurrent Workstation  

```

|                           Method |    Median |    StdDev |   Scaled |        P0 |        Q1 |       P50 |        Q3 |       P90 |       P95 |      P100 |
--------------------------------- |---------- |---------- |--------- |---------- |---------- |---------- |---------- |---------- |---------- |---------- |
            Increment32BitInteger | 0.0013 ns | 0.0143 ns |     1.00 | 0.0000 ns | 0.0000 ns | 0.0013 ns | 0.0065 ns | 0.0176 ns | 0.0395 ns | 0.0864 ns |
            Increment64BitInteger | 0.1624 ns | 0.0304 ns |   127.20 | 0.0193 ns | 0.1576 ns | 0.1624 ns | 0.1670 ns | 0.1717 ns | 0.1773 ns | 0.2177 ns |
 InterlockedIncrement32BitInteger | 6.3263 ns | 0.0883 ns | 4,955.88 | 5.9748 ns | 6.2704 ns | 6.3263 ns | 6.3540 ns | 6.3718 ns | 6.3836 ns | 6.5091 ns |
 InterlockedIncrement64BitInteger | 6.2953 ns | 0.0928 ns | 4,931.54 | 5.9387 ns | 6.2615 ns | 6.2953 ns | 6.3563 ns | 6.3721 ns | 6.3904 ns | 6.4707 ns |
