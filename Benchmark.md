# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       358.8 μs |      6.97 μs |     10.00 μs |
|       BenchmarkBytecodeForFib |       337.2 μs |      4.95 μs |      6.61 μs |
| BenchmarkBytecodeRecursiveFib | 3,908,377.9 μs | 61,599.07 μs | 57,619.80 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 209.2 μs |  2.67 μs |  2.37 μs |
| BenchmarkParsePythonWithSyntaxErrors | 210.6 μs |  4.07 μs |  4.69 μs |
|         BenchmarkSemanticParsePython | 685.2 μs | 13.66 μs | 15.18 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.077 s | 0.0395 s | 0.0406 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.753 s | 0.0339 s | 0.0333 s |
|     BenchmarkBytecodeLocalScopeSum | 1.482 s | 0.0292 s | 0.0496 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.332 s | 0.0254 s | 0.0249 s |
