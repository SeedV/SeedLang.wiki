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
|          BenchmarkBytecodeFib |       432.8 μs |      6.92 μs |      6.13 μs |
|       BenchmarkBytecodeForFib |       407.8 μs |      7.84 μs |      7.34 μs |
| BenchmarkBytecodeRecursiveFib | 4,671,365.5 μs | 30,342.83 μs | 26,898.13 μs |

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
|           BenchmarkSyntaxParsePython | 233.5 μs |  4.01 μs |  3.75 μs |
| BenchmarkParsePythonWithSyntaxErrors | 236.0 μs |  1.99 μs |  1.76 μs |
|         BenchmarkSemanticParsePython | 874.1 μs | 11.63 μs | 10.31 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 2.609 s | 0.0508 s | 0.0476 s |
| BenchmarkBytecodeGlobalScopeForSum | 2.129 s | 0.0100 s | 0.0089 s |
|     BenchmarkBytecodeLocalScopeSum | 1.507 s | 0.0270 s | 0.0253 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.373 s | 0.0146 s | 0.0136 s |
