# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |        StdDev |         Median |
|------------------------------ |---------------:|-------------:|--------------:|---------------:|
|          BenchmarkBytecodeFib |       333.1 μs |      6.41 μs |       6.00 μs |       330.4 μs |
|       BenchmarkBytecodeForFib |       327.5 μs |      6.31 μs |       7.75 μs |       328.4 μs |
| BenchmarkBytecodeRecursiveFib | 3,955,069.4 μs | 77,303.10 μs | 113,309.88 μs | 4,020,103.9 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |  StdDev |
|------------------------------------- |---------:|---------:|--------:|
|           BenchmarkSyntaxParsePython | 203.5 μs |  1.41 μs | 1.18 μs |
| BenchmarkParsePythonWithSyntaxErrors | 200.7 μs |  1.39 μs | 1.30 μs |
|         BenchmarkSemanticParsePython | 675.4 μs | 10.42 μs | 9.75 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 2.122 s | 0.0401 s | 0.0375 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.661 s | 0.0331 s | 0.0354 s |
|     BenchmarkBytecodeLocalScopeSum | 1.520 s | 0.0300 s | 0.0501 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.360 s | 0.0271 s | 0.0388 s |
