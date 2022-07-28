# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |        Error |        StdDev |
|---------------------- |---------------:|-------------:|--------------:|
|          BenchmarkFib |       442.8 μs |      8.81 μs |      10.49 μs |
|       BenchmarkForFib |       401.3 μs |      7.67 μs |       7.18 μs |
| BenchmarkRecursiveFib | 4,453,848.0 μs | 88,703.61 μs | 112,181.67 μs |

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
|           BenchmarkSyntaxParsePython | 210.7 μs |  2.84 μs |  2.37 μs |
| BenchmarkParsePythonWithSyntaxErrors | 213.5 μs |  4.05 μs |  4.16 μs |
|         BenchmarkSemanticParsePython | 848.8 μs | 16.33 μs | 22.90 μs |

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
|                                    BenchmarkCSharpSum |    15.98 ms |   0.289 ms |   0.270 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 2,155.11 ms |  31.897 ms |  29.836 ms | 134.93 |    3.39 |
|                            BenchmarkGlobalScopeForSum | 1,883.99 ms |  37.447 ms |  49.990 ms | 118.40 |    3.81 |
|                                BenchmarkLocalScopeSum | 1,672.88 ms |  29.070 ms |  25.769 ms | 104.67 |    1.76 |
|                             BenchmarkLocalScopeForSum | 1,579.96 ms |  26.256 ms |  24.560 ms |  98.91 |    2.32 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 7,332.24 ms | 146.571 ms | 156.829 ms | 460.41 |   12.41 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,201.04 ms |  83.187 ms |  89.009 ms | 262.82 |    6.84 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 3,282.39 ms |  63.125 ms |  67.543 ms | 205.43 |    5.75 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 3,248.41 ms |  49.981 ms |  46.752 ms | 203.38 |    5.14 |
