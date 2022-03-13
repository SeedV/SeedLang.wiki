# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       288.2 μs |     2.28 μs |     2.02 μs |
|       BenchmarkBytecodeForFib |       265.3 μs |     0.33 μs |     0.27 μs |
| BenchmarkBytecodeRecursiveFib | 3,279,172.4 μs | 6,622.30 μs | 5,870.50 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  59.74 μs | 0.420 μs | 0.392 μs |
| BenchmarkParsePythonWithSyntaxErrors |  62.06 μs | 0.540 μs | 0.505 μs |
|         BenchmarkSemanticParsePython | 335.27 μs | 0.984 μs | 0.873 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |       Mean |    Error |   StdDev |
|----------------------------------- |-----------:|---------:|---------:|
|                    BenchmarkAstSum | 6,313.4 ms | 15.97 ms | 14.94 ms |
|    BenchmarkBytecodeGlobalScopeSum | 1,487.7 ms |  4.14 ms |  3.67 ms |
| BenchmarkBytecodeGlobalScopeForSum | 1,349.0 ms |  2.86 ms |  2.68 ms |
|     BenchmarkBytecodeLocalScopeSum | 1,049.3 ms |  3.61 ms |  3.38 ms |
|  BenchmarkBytecodeLocalScopeForSum |   998.4 ms |  5.47 ms |  5.11 ms |
