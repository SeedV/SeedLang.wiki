# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |       Error |      StdDev |
|---------------------- |---------------:|------------:|------------:|
|          BenchmarkFib |       345.2 μs |     0.86 μs |     0.76 μs |
|       BenchmarkForFib |       322.9 μs |     0.81 μs |     0.72 μs |
| BenchmarkRecursiveFib | 3,285,850.3 μs | 8,091.67 μs | 7,568.95 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 158.8 μs | 0.84 μs | 0.78 μs |
| BenchmarkParsePythonWithSyntaxErrors | 158.0 μs | 2.41 μs | 2.26 μs |
|         BenchmarkSemanticParsePython | 696.3 μs | 1.73 μs | 1.62 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |    Error |   StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|---------:|---------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    19.05 ms | 0.002 ms | 0.002 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,472.31 ms | 2.469 ms | 2.188 ms |  77.28 |    0.11 |
|                            BenchmarkGlobalScopeForSum | 1,506.84 ms | 6.730 ms | 6.296 ms |  79.09 |    0.33 |
|                                BenchmarkLocalScopeSum | 1,087.58 ms | 2.350 ms | 2.198 ms |  57.08 |    0.11 |
|                             BenchmarkLocalScopeForSum | 1,239.12 ms | 2.402 ms | 2.247 ms |  65.04 |    0.12 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,342.98 ms | 7.583 ms | 7.093 ms | 280.44 |    0.37 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,241.80 ms | 4.041 ms | 3.780 ms | 170.15 |    0.20 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,121.95 ms | 4.046 ms | 3.784 ms | 111.38 |    0.20 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,212.05 ms | 5.093 ms | 4.764 ms | 116.11 |    0.25 |
