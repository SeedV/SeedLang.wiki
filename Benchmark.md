# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       297.2 μs |      0.77 μs |      0.68 μs |
|       BenchmarkBytecodeForFib |       282.5 μs |      0.29 μs |      0.27 μs |
| BenchmarkBytecodeRecursiveFib | 3,497,501.1 μs | 27,669.16 μs | 25,881.75 μs |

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
|           BenchmarkSyntaxParsePython |  62.94 μs | 0.366 μs | 0.342 μs |
| BenchmarkParsePythonWithSyntaxErrors |  71.17 μs | 0.801 μs | 0.749 μs |
|         BenchmarkSemanticParsePython | 340.15 μs | 1.886 μs | 1.671 μs |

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
|                    BenchmarkAstSum | 6.858 s | 0.0083 s | 0.0077 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.953 s | 0.0388 s | 0.0432 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.532 s | 0.0009 s | 0.0008 s |
|     BenchmarkBytecodeLocalScopeSum | 1.451 s | 0.0026 s | 0.0022 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.147 s | 0.0006 s | 0.0005 s |
