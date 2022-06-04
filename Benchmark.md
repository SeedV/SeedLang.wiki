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
|          BenchmarkBytecodeFib |       324.5 μs |     1.30 μs |     1.15 μs |
|       BenchmarkBytecodeForFib |       311.0 μs |     0.17 μs |     0.14 μs |
| BenchmarkBytecodeRecursiveFib | 3,722,149.6 μs | 1,414.35 μs | 1,181.05 μs |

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
|           BenchmarkSyntaxParsePython | 174.2 μs | 0.72 μs | 0.68 μs |
| BenchmarkParsePythonWithSyntaxErrors | 176.7 μs | 2.00 μs | 1.87 μs |
|         BenchmarkSemanticParsePython | 656.6 μs | 1.89 μs | 1.77 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.985 s | 0.0017 s | 0.0013 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.658 s | 0.0011 s | 0.0009 s |
|     BenchmarkBytecodeLocalScopeSum | 1.342 s | 0.0020 s | 0.0016 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.162 s | 0.0012 s | 0.0011 s |
