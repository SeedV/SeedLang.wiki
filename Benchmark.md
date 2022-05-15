# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       341.6 μs |      6.69 μs |      7.16 μs |
|       BenchmarkBytecodeForFib |       318.8 μs |      6.32 μs |      6.21 μs |
| BenchmarkBytecodeRecursiveFib | 3,867,843.3 μs | 74,291.88 μs | 79,491.48 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 196.0 μs |  3.65 μs |  3.41 μs |
| BenchmarkParsePythonWithSyntaxErrors | 200.6 μs |  3.09 μs |  2.89 μs |
|         BenchmarkSemanticParsePython | 660.6 μs | 11.00 μs | 10.29 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.272 s | 0.0429 s | 0.0401 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.791 s | 0.0350 s | 0.0344 s |
|     BenchmarkBytecodeLocalScopeSum | 1.711 s | 0.0328 s | 0.0322 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.376 s | 0.0087 s | 0.0068 s |
