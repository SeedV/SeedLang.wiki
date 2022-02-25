# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       348.4 μs |      1.28 μs |      1.07 μs |
|       BenchmarkBytecodeForFib |       327.1 μs |      3.14 μs |      2.94 μs |
| BenchmarkBytecodeRecursiveFib | 3,904,224.3 μs | 21,923.91 μs | 20,507.63 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 8.146 s | 0.0676 s | 0.0632 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.107 s | 0.0084 s | 0.0078 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.716 s | 0.0104 s | 0.0097 s |
|     BenchmarkBytecodeLocalScopeSum | 1.510 s | 0.0096 s | 0.0085 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.282 s | 0.0098 s | 0.0092 s |
