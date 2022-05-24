# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       451.3 μs |      8.54 μs |      8.39 μs |
|       BenchmarkBytecodeForFib |       422.5 μs |      6.25 μs |      5.85 μs |
| BenchmarkBytecodeRecursiveFib | 4,811,982.8 μs | 45,852.65 μs | 42,890.60 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 241.3 μs |  4.70 μs |  6.27 μs |
| BenchmarkParsePythonWithSyntaxErrors | 239.5 μs |  4.34 μs |  5.00 μs |
|         BenchmarkSemanticParsePython | 919.1 μs | 17.85 μs | 22.58 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.542 s | 0.0305 s | 0.0285 s |
| BenchmarkBytecodeGlobalScopeForSum | 2.243 s | 0.0431 s | 0.0529 s |
|     BenchmarkBytecodeLocalScopeSum | 1.644 s | 0.0253 s | 0.0237 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.458 s | 0.0235 s | 0.0220 s |
