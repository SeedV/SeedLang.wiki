# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       341.1 μs |      6.64 μs |     11.10 μs |
|       BenchmarkBytecodeForFib |       324.6 μs |      6.46 μs |      7.18 μs |
| BenchmarkBytecodeRecursiveFib | 3,666,615.9 μs | 39,553.31 μs | 35,062.98 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  84.48 μs | 1.606 μs | 1.718 μs |
| BenchmarkParsePythonWithSyntaxErrors |  70.49 μs | 1.393 μs | 1.549 μs |
|         BenchmarkSemanticParsePython | 382.09 μs | 7.198 μs | 8.001 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 7.273 s | 0.0695 s | 0.0580 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.983 s | 0.0361 s | 0.0301 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.639 s | 0.0165 s | 0.0154 s |
|     BenchmarkBytecodeLocalScopeSum | 1.530 s | 0.0286 s | 0.0371 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.292 s | 0.0253 s | 0.0292 s |
