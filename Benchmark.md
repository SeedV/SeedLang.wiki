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
|          BenchmarkBytecodeFib |       311.5 μs |     0.33 μs |     0.27 μs |
|       BenchmarkBytecodeForFib |       287.7 μs |     0.20 μs |     0.19 μs |
| BenchmarkBytecodeRecursiveFib | 3,465,004.9 μs | 8,377.78 μs | 7,426.68 μs |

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
|           BenchmarkSyntaxParsePython | 175.9 μs | 0.69 μs | 0.65 μs |
| BenchmarkParsePythonWithSyntaxErrors | 173.7 μs | 0.35 μs | 0.31 μs |
|         BenchmarkSemanticParsePython | 581.4 μs | 1.12 μs | 0.99 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.786 s | 0.0021 s | 0.0018 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.486 s | 0.0013 s | 0.0011 s |
|     BenchmarkBytecodeLocalScopeSum | 1.343 s | 0.0011 s | 0.0009 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.195 s | 0.0005 s | 0.0004 s |
