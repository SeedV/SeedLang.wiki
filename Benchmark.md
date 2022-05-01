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
|          BenchmarkBytecodeFib |       305.8 μs |     0.45 μs |     0.40 μs |
|       BenchmarkBytecodeForFib |       291.4 μs |     0.19 μs |     0.17 μs |
| BenchmarkBytecodeRecursiveFib | 3,450,621.5 μs | 4,437.54 μs | 3,933.77 μs |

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
|           BenchmarkSyntaxParsePython | 169.0 μs | 1.07 μs | 1.00 μs |
| BenchmarkParsePythonWithSyntaxErrors | 172.5 μs | 0.25 μs | 0.21 μs |
|         BenchmarkSemanticParsePython | 576.6 μs | 0.58 μs | 0.49 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.806 s | 0.0004 s | 0.0003 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.560 s | 0.0024 s | 0.0023 s |
|     BenchmarkBytecodeLocalScopeSum | 1.331 s | 0.0044 s | 0.0039 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.122 s | 0.0007 s | 0.0006 s |
