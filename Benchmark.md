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
|          BenchmarkBytecodeFib |       336.9 μs |      3.87 μs |      3.02 μs |
|       BenchmarkBytecodeForFib |       319.6 μs |      2.87 μs |      2.68 μs |
| BenchmarkBytecodeRecursiveFib | 3,946,002.6 μs | 55,619.34 μs | 52,026.37 μs |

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
|           BenchmarkSyntaxParsePython |  71.26 μs | 1.405 μs | 2.497 μs |
| BenchmarkParsePythonWithSyntaxErrors |  80.00 μs | 1.550 μs | 2.223 μs |
|         BenchmarkSemanticParsePython | 386.38 μs | 7.501 μs | 7.017 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |  Median |
|----------------------------------- |--------:|---------:|---------:|--------:|
|                    BenchmarkAstSum | 7.919 s | 0.1545 s | 0.2451 s | 8.042 s |
|    BenchmarkBytecodeGlobalScopeSum | 2.198 s | 0.0063 s | 0.0056 s | 2.199 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.778 s | 0.0084 s | 0.0078 s | 1.779 s |
|     BenchmarkBytecodeLocalScopeSum | 1.631 s | 0.0163 s | 0.0153 s | 1.627 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.328 s | 0.0211 s | 0.0197 s | 1.326 s |
