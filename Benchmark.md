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
|          BenchmarkBytecodeFib |       331.0 μs |     1.80 μs |     1.59 μs |
|       BenchmarkBytecodeForFib |       318.3 μs |     0.46 μs |     0.43 μs |
| BenchmarkBytecodeRecursiveFib | 3,503,710.5 μs | 4,874.89 μs | 4,559.98 μs |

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
|           BenchmarkSyntaxParsePython | 174.6 μs | 0.19 μs | 0.16 μs |
| BenchmarkParsePythonWithSyntaxErrors | 174.8 μs | 0.56 μs | 0.50 μs |
|         BenchmarkSemanticParsePython | 666.0 μs | 1.43 μs | 1.27 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 2.067 s | 0.0034 s | 0.0032 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.638 s | 0.0026 s | 0.0025 s |
|     BenchmarkBytecodeLocalScopeSum | 1.359 s | 0.0044 s | 0.0041 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.131 s | 0.0014 s | 0.0013 s |
