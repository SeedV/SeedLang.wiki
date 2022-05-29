# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       333.0 μs |     0.40 μs |     0.36 μs |
|       BenchmarkBytecodeForFib |       309.6 μs |     1.85 μs |     1.73 μs |
| BenchmarkBytecodeRecursiveFib | 3,753,147.9 μs | 3,690.31 μs | 3,081.57 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 177.3 μs | 0.71 μs | 0.63 μs |
| BenchmarkParsePythonWithSyntaxErrors | 177.7 μs | 0.56 μs | 0.53 μs |
|         BenchmarkSemanticParsePython | 662.1 μs | 0.86 μs | 0.81 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.034 s | 0.0017 s | 0.0014 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.663 s | 0.0013 s | 0.0011 s |
|     BenchmarkBytecodeLocalScopeSum | 1.329 s | 0.0009 s | 0.0008 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.131 s | 0.0014 s | 0.0012 s |
