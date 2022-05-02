# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       306.8 μs |      0.67 μs |      0.60 μs |
|       BenchmarkBytecodeForFib |       292.5 μs |      0.25 μs |      0.22 μs |
| BenchmarkBytecodeRecursiveFib | 3,630,109.8 μs | 45,253.14 μs | 42,329.82 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 174.1 μs | 0.68 μs | 0.64 μs |
| BenchmarkParsePythonWithSyntaxErrors | 174.0 μs | 0.54 μs | 0.50 μs |
|         BenchmarkSemanticParsePython | 573.3 μs | 0.48 μs | 0.45 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |  Median |
|----------------------------------- |--------:|---------:|---------:|--------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.813 s | 0.0021 s | 0.0017 s | 1.813 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.559 s | 0.0015 s | 0.0014 s | 1.559 s |
|     BenchmarkBytecodeLocalScopeSum | 1.369 s | 0.0232 s | 0.0374 s | 1.347 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.122 s | 0.0009 s | 0.0008 s | 1.122 s |
