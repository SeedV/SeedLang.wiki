# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       280.4 μs |     0.38 μs |     0.34 μs |
|       BenchmarkBytecodeForFib |       267.6 μs |     0.29 μs |     0.24 μs |
| BenchmarkBytecodeRecursiveFib | 2,947,004.8 μs | 3,184.88 μs | 2,823.31 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |       Mean |   Error |  StdDev |
|----------------------------------- |-----------:|--------:|--------:|
|                    BenchmarkAstSum | 6,367.1 ms | 9.81 ms | 9.17 ms |
|    BenchmarkBytecodeGlobalScopeSum | 1,323.7 ms | 3.79 ms | 3.55 ms |
| BenchmarkBytecodeGlobalScopeForSum | 1,244.3 ms | 1.39 ms | 1.16 ms |
|     BenchmarkBytecodeLocalScopeSum |   901.7 ms | 2.18 ms | 2.03 ms |
|  BenchmarkBytecodeLocalScopeForSum |   892.1 ms | 1.46 ms | 1.22 ms |
