# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       347.9 μs |      0.48 μs |      0.40 μs |
|       BenchmarkForFib |       338.0 μs |      0.64 μs |      0.57 μs |
| BenchmarkRecursiveFib | 3,620,445.8 μs | 15,789.29 μs | 12,327.24 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 150.8 μs | 0.25 μs | 0.23 μs |
| BenchmarkParsePythonWithSyntaxErrors | 154.9 μs | 0.91 μs | 0.85 μs |
|         BenchmarkSemanticParsePython | 635.7 μs | 2.34 μs | 2.07 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    15.36 ms |  0.303 ms |  0.598 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,657.29 ms |  2.286 ms |  2.245 ms | 109.98 |    6.87 |
|                            BenchmarkGlobalScopeForSum | 1,550.39 ms |  0.788 ms |  0.615 ms |  99.51 |    2.51 |
|                                BenchmarkLocalScopeSum | 1,433.18 ms |  6.700 ms |  5.939 ms |  93.69 |    4.71 |
|                             BenchmarkLocalScopeForSum | 1,328.10 ms |  3.597 ms |  3.364 ms |  87.49 |    5.15 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,115.55 ms |  6.979 ms |  5.828 ms | 396.45 |   17.00 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,464.21 ms |  2.991 ms |  2.798 ms | 228.19 |   13.00 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,847.55 ms | 14.638 ms | 12.976 ms | 186.19 |   10.32 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,807.59 ms |  2.501 ms |  2.218 ms | 183.55 |    9.43 |
