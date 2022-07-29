# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |       Error |    StdDev |
|---------------------- |---------------:|------------:|----------:|
|          BenchmarkFib |       340.5 μs |     0.38 μs |   0.33 μs |
|       BenchmarkForFib |       331.7 μs |     1.97 μs |   1.85 μs |
| BenchmarkRecursiveFib | 3,240,651.6 μs | 1,256.16 μs | 980.73 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 156.7 μs | 0.83 μs | 0.65 μs |
| BenchmarkParsePythonWithSyntaxErrors | 161.5 μs | 0.62 μs | 0.58 μs |
|         BenchmarkSemanticParsePython | 701.3 μs | 2.14 μs | 1.90 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    19.06 ms |  0.004 ms |  0.003 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,478.87 ms |  3.513 ms |  2.933 ms |  77.60 |    0.16 |
|                            BenchmarkGlobalScopeForSum | 1,499.07 ms |  2.672 ms |  2.086 ms |  78.66 |    0.11 |
|                                BenchmarkLocalScopeSum | 1,044.31 ms | 10.700 ms | 10.009 ms |  54.89 |    0.55 |
|                             BenchmarkLocalScopeForSum | 1,226.99 ms |  0.829 ms |  0.692 ms |  64.38 |    0.04 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,274.29 ms |  6.003 ms |  5.616 ms | 276.71 |    0.29 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,215.88 ms |  7.195 ms |  6.731 ms | 168.66 |    0.34 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,077.83 ms |  3.016 ms |  2.519 ms | 109.00 |    0.10 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,178.89 ms |  5.913 ms |  5.241 ms | 114.35 |    0.31 |
