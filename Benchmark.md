# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       395.4 μs |      7.31 μs |      6.84 μs |
|       BenchmarkBytecodeForFib |       375.0 μs |      7.46 μs |      6.98 μs |
| BenchmarkBytecodeRecursiveFib | 4,483,326.7 μs | 52,178.28 μs | 48,807.59 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 225.2 μs |  4.12 μs |  3.65 μs |
| BenchmarkParsePythonWithSyntaxErrors | 230.8 μs |  2.36 μs |  2.21 μs |
|         BenchmarkSemanticParsePython | 741.1 μs | 14.11 μs | 13.20 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.339 s | 0.0273 s | 0.0228 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.878 s | 0.0217 s | 0.0203 s |
|     BenchmarkBytecodeLocalScopeSum | 1.813 s | 0.0210 s | 0.0197 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.462 s | 0.0156 s | 0.0146 s |
