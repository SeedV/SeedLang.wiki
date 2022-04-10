# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       264.2 μs |     0.22 μs |     0.19 μs |
|       BenchmarkBytecodeForFib |       251.2 μs |     0.23 μs |     0.21 μs |
| BenchmarkBytecodeRecursiveFib | 3,059,774.2 μs | 3,334.19 μs | 2,784.20 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  54.30 μs | 0.885 μs | 0.827 μs |
| BenchmarkParsePythonWithSyntaxErrors |  57.64 μs | 0.600 μs | 0.561 μs |
|         BenchmarkSemanticParsePython | 317.92 μs | 2.512 μs | 2.350 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.591 s | 0.0040 s | 0.0035 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.380 s | 0.0158 s | 0.0147 s |
|     BenchmarkBytecodeLocalScopeSum | 1.190 s | 0.0019 s | 0.0016 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.046 s | 0.0011 s | 0.0009 s |
