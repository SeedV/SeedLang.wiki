# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       325.1 μs |     4.05 μs |     3.16 μs |
|       BenchmarkBytecodeForFib |       311.9 μs |     0.46 μs |     0.41 μs |
| BenchmarkBytecodeRecursiveFib | 3,916,018.8 μs | 5,190.70 μs | 4,334.47 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |       Mean |   Error |  StdDev |
|----------------------------------- |-----------:|--------:|--------:|
|                    BenchmarkAstSum | 8,451.3 ms | 9.07 ms | 7.58 ms |
|    BenchmarkBytecodeGlobalScopeSum | 2,109.1 ms | 3.09 ms | 2.58 ms |
| BenchmarkBytecodeGlobalScopeForSum | 1,710.4 ms | 0.89 ms | 0.79 ms |
|     BenchmarkBytecodeLocalScopeSum |   926.3 ms | 0.69 ms | 0.61 ms |
|  BenchmarkBytecodeLocalScopeForSum | 1,374.9 ms | 3.38 ms | 3.00 ms |
