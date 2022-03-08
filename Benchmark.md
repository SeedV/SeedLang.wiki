# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       335.0 μs |      5.00 μs |      4.68 μs |
|       BenchmarkBytecodeForFib |       315.2 μs |      3.53 μs |      3.31 μs |
| BenchmarkBytecodeRecursiveFib | 3,866,956.9 μs | 39,866.53 μs | 37,291.18 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  71.89 μs | 1.037 μs | 0.970 μs |
| BenchmarkParsePythonWithSyntaxErrors |  76.26 μs | 1.479 μs | 1.384 μs |
|         BenchmarkSemanticParsePython | 383.09 μs | 4.012 μs | 3.753 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 7.783 s | 0.0640 s | 0.0535 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.124 s | 0.0419 s | 0.0545 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.724 s | 0.0327 s | 0.0321 s |
|     BenchmarkBytecodeLocalScopeSum | 1.617 s | 0.0275 s | 0.0257 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.291 s | 0.0104 s | 0.0093 s |
