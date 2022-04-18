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
|          BenchmarkBytecodeFib |       353.5 μs |      3.70 μs |      3.28 μs |
|       BenchmarkBytecodeForFib |       332.8 μs |      3.01 μs |      2.81 μs |
| BenchmarkBytecodeRecursiveFib | 4,075,571.6 μs | 60,452.31 μs | 56,547.13 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 196.2 μs |  1.85 μs |  1.73 μs |
| BenchmarkParsePythonWithSyntaxErrors | 195.3 μs |  3.89 μs |  4.48 μs |
|         BenchmarkSemanticParsePython | 626.1 μs | 12.13 μs | 13.97 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 2.055 s | 0.0411 s | 0.0562 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.822 s | 0.0353 s | 0.0459 s |
|     BenchmarkBytecodeLocalScopeSum | 1.509 s | 0.0297 s | 0.0587 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.327 s | 0.0261 s | 0.0521 s |
