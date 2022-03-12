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
|          BenchmarkBytecodeFib |       292.8 μs |     5.84 μs |    11.26 μs |
|       BenchmarkBytecodeForFib |       275.4 μs |     0.29 μs |     0.27 μs |
| BenchmarkBytecodeRecursiveFib | 3,374,600.7 μs | 3,753.30 μs | 2,930.33 μs |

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
|           BenchmarkSyntaxParsePython |  63.89 μs | 0.674 μs | 0.631 μs |
| BenchmarkParsePythonWithSyntaxErrors |  65.53 μs | 0.414 μs | 0.388 μs |
|         BenchmarkSemanticParsePython | 344.55 μs | 3.741 μs | 3.500 μs |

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
|                    BenchmarkAstSum | 6.719 s | 0.0152 s | 0.0143 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.805 s | 0.0054 s | 0.0045 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.494 s | 0.0010 s | 0.0010 s |
|     BenchmarkBytecodeLocalScopeSum | 1.312 s | 0.0020 s | 0.0018 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.167 s | 0.0017 s | 0.0016 s |
