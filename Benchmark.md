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
|          BenchmarkBytecodeFib |       303.6 μs |     0.48 μs |     0.43 μs |
|       BenchmarkBytecodeForFib |       285.2 μs |     0.49 μs |     0.46 μs |
| BenchmarkBytecodeRecursiveFib | 3,390,549.8 μs | 5,711.92 μs | 5,063.46 μs |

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
|           BenchmarkSyntaxParsePython |  61.06 μs | 1.162 μs | 1.087 μs |
| BenchmarkParsePythonWithSyntaxErrors |  64.35 μs | 0.592 μs | 0.554 μs |
|         BenchmarkSemanticParsePython | 347.00 μs | 2.955 μs | 2.764 μs |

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
|                    BenchmarkAstSum | 8.322 s | 0.0274 s | 0.0257 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.791 s | 0.0008 s | 0.0007 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.525 s | 0.0009 s | 0.0007 s |
|     BenchmarkBytecodeLocalScopeSum | 1.324 s | 0.0017 s | 0.0015 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.178 s | 0.0013 s | 0.0011 s |
