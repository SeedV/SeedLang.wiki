# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       354.5 μs |      0.99 μs |      0.82 μs |
|       BenchmarkBytecodeForFib |       333.8 μs |      1.13 μs |      1.00 μs |
| BenchmarkBytecodeRecursiveFib | 4,076,363.3 μs | 15,247.05 μs | 13,516.11 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 198.8 μs | 1.47 μs | 1.38 μs |
| BenchmarkParsePythonWithSyntaxErrors | 196.9 μs | 0.47 μs | 0.37 μs |
|         BenchmarkSemanticParsePython | 657.4 μs | 3.29 μs | 3.07 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.096 s | 0.0075 s | 0.0066 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.857 s | 0.0018 s | 0.0015 s |
|     BenchmarkBytecodeLocalScopeSum | 1.593 s | 0.0019 s | 0.0017 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.396 s | 0.0007 s | 0.0006 s |
