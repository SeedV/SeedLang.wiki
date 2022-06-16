# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                        Method |           Mean |        Error |        StdDev |
|------------------------------ |---------------:|-------------:|--------------:|
|          BenchmarkBytecodeFib |       400.2 μs |      7.17 μs |       6.71 μs |
|       BenchmarkBytecodeForFib |       405.8 μs |      7.97 μs |       7.83 μs |
| BenchmarkBytecodeRecursiveFib | 4,199,062.9 μs | 82,687.12 μs | 131,150.54 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                               Method |     Mean |    Error |  StdDev |
|------------------------------------- |---------:|---------:|--------:|
|           BenchmarkSyntaxParsePython | 208.1 μs |  3.97 μs | 3.90 μs |
| BenchmarkParsePythonWithSyntaxErrors | 213.6 μs |  3.95 μs | 3.70 μs |
|         BenchmarkSemanticParsePython | 790.7 μs | 11.11 μs | 9.85 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |  Median |
|----------------------------------- |--------:|---------:|---------:|--------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.124 s | 0.0416 s | 0.0623 s | 2.118 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.898 s | 0.0376 s | 0.0489 s | 1.909 s |
|     BenchmarkBytecodeLocalScopeSum | 1.253 s | 0.0225 s | 0.0308 s | 1.250 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.249 s | 0.0249 s | 0.0532 s | 1.230 s |
