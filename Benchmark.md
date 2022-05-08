# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       302.2 μs |     0.34 μs |     0.28 μs |
|       BenchmarkBytecodeForFib |       290.8 μs |     0.13 μs |     0.11 μs |
| BenchmarkBytecodeRecursiveFib | 3,436,280.1 μs | 7,558.87 μs | 5,901.47 μs |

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
|           BenchmarkSyntaxParsePython | 169.6 μs | 0.70 μs | 0.66 μs |
| BenchmarkParsePythonWithSyntaxErrors | 172.8 μs | 1.08 μs | 1.01 μs |
|         BenchmarkSemanticParsePython | 571.9 μs | 0.55 μs | 0.52 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.823 s | 0.0031 s | 0.0024 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.528 s | 0.0004 s | 0.0003 s |
|     BenchmarkBytecodeLocalScopeSum | 1.343 s | 0.0004 s | 0.0004 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.180 s | 0.0013 s | 0.0012 s |
