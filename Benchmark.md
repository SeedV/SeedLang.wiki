# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       421.0 μs |      4.79 μs |      4.25 μs |
|       BenchmarkBytecodeForFib |       399.0 μs |      7.20 μs |      6.74 μs |
| BenchmarkBytecodeRecursiveFib | 4,505,673.0 μs | 40,144.57 μs | 37,551.25 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |  StdDev |
|------------------------------------- |---------:|---------:|--------:|
|           BenchmarkSyntaxParsePython | 222.3 μs |  3.66 μs | 3.43 μs |
| BenchmarkParsePythonWithSyntaxErrors | 222.7 μs |  2.23 μs | 1.98 μs |
|         BenchmarkSemanticParsePython | 858.9 μs | 10.06 μs | 8.92 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.205 s | 0.0325 s | 0.0272 s |
| BenchmarkBytecodeGlobalScopeForSum | 2.016 s | 0.0273 s | 0.0256 s |
|     BenchmarkBytecodeLocalScopeSum | 1.347 s | 0.0265 s | 0.0344 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.301 s | 0.0201 s | 0.0178 s |
