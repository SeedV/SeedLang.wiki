# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |       Error |      StdDev |
|---------------------- |---------------:|------------:|------------:|
|          BenchmarkFib |       341.5 μs |     3.59 μs |     3.18 μs |
|       BenchmarkForFib |       330.7 μs |     2.34 μs |     2.08 μs |
| BenchmarkRecursiveFib | 3,207,501.1 μs | 8,455.64 μs | 6,601.60 μs |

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
|           BenchmarkSyntaxParsePython | 160.8 μs | 1.26 μs | 1.18 μs |
| BenchmarkParsePythonWithSyntaxErrors | 158.6 μs | 0.38 μs | 0.29 μs |
|         BenchmarkSemanticParsePython | 701.1 μs | 3.09 μs | 2.74 μs |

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
|                                    BenchmarkCSharpSum |    19.06 ms |  0.002 ms |  0.002 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,625.23 ms | 32.345 ms | 86.894 ms |  88.71 |    2.51 |
|                            BenchmarkGlobalScopeForSum | 1,502.88 ms |  2.275 ms |  2.016 ms |  78.86 |    0.11 |
|                                BenchmarkLocalScopeSum | 1,038.94 ms |  2.393 ms |  2.238 ms |  54.51 |    0.12 |
|                             BenchmarkLocalScopeForSum | 1,239.24 ms | 17.498 ms | 22.129 ms |  64.79 |    0.75 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,365.96 ms |  6.496 ms |  5.424 ms | 281.57 |    0.29 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,181.00 ms | 10.304 ms |  9.639 ms | 166.93 |    0.52 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,054.33 ms |  4.149 ms |  3.881 ms | 107.80 |    0.21 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,170.55 ms |  2.506 ms |  2.344 ms | 113.89 |    0.13 |
