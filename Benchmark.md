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
|          BenchmarkBytecodeFib |       318.6 μs |      4.99 μs |      4.67 μs |
|       BenchmarkBytecodeForFib |       311.5 μs |      5.59 μs |      5.23 μs |
| BenchmarkBytecodeRecursiveFib | 3,796,424.5 μs | 72,941.73 μs | 68,229.74 μs |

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
|                    BenchmarkAstSum | 7.865 s | 0.0655 s | 0.0613 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.082 s | 0.0118 s | 0.0105 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.637 s | 0.0221 s | 0.0207 s |
|     BenchmarkBytecodeLocalScopeSum | 1.544 s | 0.0211 s | 0.0198 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.180 s | 0.0105 s | 0.0099 s |
