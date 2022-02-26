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
|          BenchmarkBytecodeFib |       327.1 μs |      6.23 μs |      6.67 μs |
|       BenchmarkBytecodeForFib |       307.4 μs |      6.15 μs |      6.04 μs |
| BenchmarkBytecodeRecursiveFib | 3,625,297.0 μs | 30,163.03 μs | 25,187.50 μs |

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
|                    BenchmarkAstSum | 7.531 s | 0.1085 s | 0.1015 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.038 s | 0.0402 s | 0.0376 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.637 s | 0.0326 s | 0.0362 s |
|     BenchmarkBytecodeLocalScopeSum | 1.423 s | 0.0278 s | 0.0457 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.153 s | 0.0196 s | 0.0173 s |
