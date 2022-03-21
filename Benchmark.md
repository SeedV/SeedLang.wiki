# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |      StdDev |
|------------------------------ |---------------:|-------------:|------------:|
|          BenchmarkBytecodeFib |       348.9 μs |      0.36 μs |     0.33 μs |
|       BenchmarkBytecodeForFib |       329.4 μs |      6.30 μs |     4.92 μs |
| BenchmarkBytecodeRecursiveFib | 4,148,554.1 μs | 10,209.29 μs | 8,525.22 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  76.77 μs | 0.402 μs | 0.376 μs |
| BenchmarkParsePythonWithSyntaxErrors |  79.74 μs | 0.486 μs | 0.406 μs |
|         BenchmarkSemanticParsePython | 406.02 μs | 2.001 μs | 1.671 μs |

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
|                    BenchmarkAstSum | 8.211 s | 0.0432 s | 0.0404 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.307 s | 0.0069 s | 0.0061 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.797 s | 0.0065 s | 0.0060 s |
|     BenchmarkBytecodeLocalScopeSum | 1.729 s | 0.0100 s | 0.0088 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.414 s | 0.0038 s | 0.0034 s |
