# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       427.2 μs |      6.94 μs |      6.16 μs |
|       BenchmarkForFib |       421.0 μs |      7.96 μs |      8.18 μs |
| BenchmarkRecursiveFib | 4,432,998.6 μs | 80,305.97 μs | 82,468.31 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 208.9 μs |  4.13 μs |  3.86 μs |
| BenchmarkParsePythonWithSyntaxErrors | 218.2 μs |  3.01 μs |  2.67 μs |
|         BenchmarkSemanticParsePython | 873.5 μs | 16.77 μs | 16.47 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                                                Method |        Mean |      Error |     StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|-----------:|-----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    16.37 ms |   0.278 ms |   0.260 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 2,086.02 ms |  33.934 ms |  30.081 ms | 127.39 |    3.32 |
|                            BenchmarkGlobalScopeForSum | 1,834.82 ms |  34.846 ms |  38.731 ms | 112.60 |    3.40 |
|                                BenchmarkLocalScopeSum | 1,721.56 ms |  33.235 ms |  48.716 ms | 106.31 |    3.17 |
|                             BenchmarkLocalScopeForSum | 1,617.88 ms |  31.688 ms |  45.446 ms |  99.54 |    2.97 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 7,212.02 ms | 143.654 ms | 210.567 ms | 442.87 |   16.41 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,236.83 ms |  84.158 ms | 103.354 ms | 258.85 |    7.70 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 3,313.42 ms |  50.959 ms |  74.696 ms | 204.00 |    4.24 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 3,334.37 ms |  64.530 ms |  92.547 ms | 204.20 |    6.54 |
