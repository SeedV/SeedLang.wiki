# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       290.9 μs |     0.67 μs |     0.56 μs |
|       BenchmarkBytecodeForFib |       274.2 μs |     2.91 μs |     2.72 μs |
| BenchmarkBytecodeRecursiveFib | 3,248,557.7 μs | 3,702.36 μs | 3,091.64 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|                 BenchmarkParsePython | 339.0 μs | 5.00 μs | 4.68 μs |
| BenchmarkParsePythonWithSyntaxErrors | 294.8 μs | 5.69 μs | 5.32 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 6.737 s | 0.0126 s | 0.0118 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.698 s | 0.0024 s | 0.0021 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.439 s | 0.0004 s | 0.0003 s |
|     BenchmarkBytecodeLocalScopeSum | 1.261 s | 0.0054 s | 0.0051 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.076 s | 0.0010 s | 0.0009 s |
