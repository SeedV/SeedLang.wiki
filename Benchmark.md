# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       374.5 μs |      6.81 μs |      6.37 μs |
|       BenchmarkBytecodeForFib |       356.5 μs |      6.83 μs |      7.01 μs |
| BenchmarkBytecodeRecursiveFib | 4,152,488.0 μs | 76,179.75 μs | 81,511.48 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  83.70 μs | 1.664 μs | 2.688 μs |
| BenchmarkParsePythonWithSyntaxErrors |  83.08 μs | 1.646 μs | 2.197 μs |
|         BenchmarkSemanticParsePython | 439.99 μs | 8.448 μs | 9.040 μs |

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
|                    BenchmarkAstSum | 8.384 s | 0.1669 s | 0.1922 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.185 s | 0.0307 s | 0.0272 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.725 s | 0.0332 s | 0.0455 s |
|     BenchmarkBytecodeLocalScopeSum | 1.584 s | 0.0305 s | 0.0286 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.349 s | 0.0258 s | 0.0336 s |
