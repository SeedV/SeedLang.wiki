# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |        StdDev |
|------------------------------ |---------------:|-------------:|--------------:|
|          BenchmarkBytecodeFib |       326.2 μs |      5.85 μs |       7.18 μs |
|       BenchmarkBytecodeForFib |       330.2 μs |      6.59 μs |      13.91 μs |
| BenchmarkBytecodeRecursiveFib | 3,740,425.0 μs | 73,719.69 μs | 173,765.98 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |    StdDev |
|------------------------------------- |----------:|---------:|----------:|
|           BenchmarkSyntaxParsePython |  69.81 μs | 1.525 μs |  4.497 μs |
| BenchmarkParsePythonWithSyntaxErrors |  71.07 μs | 1.418 μs |  3.761 μs |
|         BenchmarkSemanticParsePython | 426.37 μs | 8.414 μs | 17.931 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.901 s | 0.0296 s | 0.0277 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.613 s | 0.0320 s | 0.0772 s |
|     BenchmarkBytecodeLocalScopeSum | 1.304 s | 0.0238 s | 0.0211 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.240 s | 0.0246 s | 0.0469 s |
