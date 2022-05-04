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
|          BenchmarkBytecodeFib |       353.8 μs |      7.01 μs |      8.87 μs |
|       BenchmarkBytecodeForFib |       332.8 μs |      6.50 μs |      8.68 μs |
| BenchmarkBytecodeRecursiveFib | 3,667,372.1 μs | 42,921.73 μs | 38,049.00 μs |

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
|           BenchmarkSyntaxParsePython | 200.0 μs |  3.90 μs |  4.93 μs |
| BenchmarkParsePythonWithSyntaxErrors | 201.7 μs |  3.92 μs |  3.85 μs |
|         BenchmarkSemanticParsePython | 629.5 μs | 12.22 μs | 10.83 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.836 s | 0.0331 s | 0.0294 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.598 s | 0.0285 s | 0.0444 s |
|     BenchmarkBytecodeLocalScopeSum | 1.365 s | 0.0272 s | 0.0364 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.249 s | 0.0239 s | 0.0303 s |
