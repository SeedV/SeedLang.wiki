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
|          BenchmarkBytecodeFib |       300.7 μs |     2.02 μs |     1.69 μs |
|       BenchmarkBytecodeForFib |       282.5 μs |     0.20 μs |     0.19 μs |
| BenchmarkBytecodeRecursiveFib | 3,478,037.3 μs | 7,493.52 μs | 7,009.44 μs |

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
|           BenchmarkSyntaxParsePython |  63.55 μs | 0.367 μs | 0.343 μs |
| BenchmarkParsePythonWithSyntaxErrors |  63.15 μs | 0.314 μs | 0.262 μs |
|         BenchmarkSemanticParsePython | 331.71 μs | 1.817 μs | 1.699 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.819 s | 0.0026 s | 0.0024 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.526 s | 0.0014 s | 0.0012 s |
|     BenchmarkBytecodeLocalScopeSum | 1.326 s | 0.0009 s | 0.0007 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.155 s | 0.0009 s | 0.0008 s |
