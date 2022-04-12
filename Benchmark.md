# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       356.6 μs |     1.35 μs |     1.20 μs |
|       BenchmarkBytecodeForFib |       338.3 μs |     2.21 μs |     2.07 μs |
| BenchmarkBytecodeRecursiveFib | 4,069,817.2 μs | 8,194.15 μs | 7,263.90 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 203.2 μs | 0.97 μs | 0.91 μs |
| BenchmarkParsePythonWithSyntaxErrors | 202.5 μs | 1.13 μs | 1.01 μs |
|         BenchmarkSemanticParsePython | 660.6 μs | 2.87 μs | 2.24 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.170 s | 0.0125 s | 0.0117 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.824 s | 0.0017 s | 0.0015 s |
|     BenchmarkBytecodeLocalScopeSum | 1.582 s | 0.0021 s | 0.0019 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.432 s | 0.0007 s | 0.0006 s |
