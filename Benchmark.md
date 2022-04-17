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
|          BenchmarkBytecodeFib |       295.6 μs |     0.42 μs |     0.35 μs |
|       BenchmarkBytecodeForFib |       287.7 μs |     0.39 μs |     0.34 μs |
| BenchmarkBytecodeRecursiveFib | 3,696,512.4 μs | 9,488.42 μs | 8,875.47 μs |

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
|           BenchmarkSyntaxParsePython | 165.7 μs | 1.96 μs | 1.84 μs |
| BenchmarkParsePythonWithSyntaxErrors | 171.6 μs | 0.73 μs | 0.68 μs |
|         BenchmarkSemanticParsePython | 565.9 μs | 3.90 μs | 3.65 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.824 s | 0.0025 s | 0.0022 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.560 s | 0.0016 s | 0.0015 s |
|     BenchmarkBytecodeLocalScopeSum | 1.324 s | 0.0031 s | 0.0029 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.174 s | 0.0011 s | 0.0010 s |
