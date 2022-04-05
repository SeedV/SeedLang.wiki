# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       326.8 μs |      6.17 μs |      6.34 μs |
|       BenchmarkBytecodeForFib |       302.8 μs |      5.87 μs |      6.99 μs |
| BenchmarkBytecodeRecursiveFib | 3,703,915.4 μs | 69,616.08 μs | 71,490.59 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |    StdDev |
|------------------------------------- |----------:|---------:|----------:|
|           BenchmarkSyntaxParsePython |  64.96 μs | 1.273 μs |  2.263 μs |
| BenchmarkParsePythonWithSyntaxErrors |  67.50 μs | 1.333 μs |  2.471 μs |
|         BenchmarkSemanticParsePython | 355.14 μs | 6.969 μs | 11.253 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.989 s | 0.0358 s | 0.0335 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.664 s | 0.0324 s | 0.0454 s |
|     BenchmarkBytecodeLocalScopeSum | 1.415 s | 0.0283 s | 0.0357 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.239 s | 0.0230 s | 0.0226 s |
