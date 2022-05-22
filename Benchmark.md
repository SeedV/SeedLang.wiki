# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       305.3 μs |     0.76 μs |     0.67 μs |
|       BenchmarkBytecodeForFib |       289.1 μs |     0.23 μs |     0.20 μs |
| BenchmarkBytecodeRecursiveFib | 3,427,102.5 μs | 4,817.93 μs | 4,506.69 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 160.9 μs | 0.72 μs | 0.67 μs |
| BenchmarkParsePythonWithSyntaxErrors | 160.8 μs | 0.60 μs | 0.56 μs |
|         BenchmarkSemanticParsePython | 635.5 μs | 0.88 μs | 0.78 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.634 s | 0.0041 s | 0.0038 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.456 s | 0.0034 s | 0.0030 s |
|     BenchmarkBytecodeLocalScopeSum | 1.083 s | 0.0025 s | 0.0023 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.036 s | 0.0039 s | 0.0033 s |
