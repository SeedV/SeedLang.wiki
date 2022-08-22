# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       442.0 μs |      6.65 μs |      5.19 μs |
|       BenchmarkForFib |       407.7 μs |      5.15 μs |      4.56 μs |
| BenchmarkRecursiveFib | 4,535,417.1 μs | 44,150.29 μs | 41,298.21 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 213.5 μs |  1.47 μs |  1.38 μs |
| BenchmarkParsePythonWithSyntaxErrors | 213.9 μs |  3.56 μs |  3.33 μs |
|         BenchmarkSemanticParsePython | 874.7 μs | 15.56 μs | 12.99 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    18.36 ms |  0.285 ms |  0.267 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 2,214.05 ms | 15.566 ms | 12.998 ms | 120.57 |    1.76 |
|                            BenchmarkGlobalScopeForSum | 1,933.24 ms | 19.888 ms | 18.603 ms | 105.32 |    1.98 |
|                                BenchmarkLocalScopeSum | 1,783.29 ms | 24.887 ms | 23.280 ms |  97.16 |    2.18 |
|                             BenchmarkLocalScopeForSum | 1,679.72 ms | 16.145 ms | 15.102 ms |  91.51 |    1.81 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 7,209.75 ms | 45.983 ms | 43.013 ms | 392.78 |    5.99 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,220.64 ms | 23.449 ms | 19.581 ms | 229.85 |    3.69 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 3,330.32 ms | 29.521 ms | 27.614 ms | 181.44 |    3.23 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 3,393.24 ms | 20.502 ms | 19.177 ms | 184.86 |    2.99 |
