# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       332.8 μs |      6.56 μs |     10.22 μs |
|       BenchmarkForFib |       324.1 μs |      6.31 μs |      9.25 μs |
| BenchmarkRecursiveFib | 3,607,421.5 μs | 71,811.03 μs | 76,837.00 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 206.1 μs |  3.97 μs |  5.16 μs |
| BenchmarkParsePythonWithSyntaxErrors | 193.6 μs |  3.52 μs |  4.58 μs |
|         BenchmarkSemanticParsePython | 678.4 μs | 13.22 μs | 15.74 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                                                Method |        Mean |      Error |     StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|-----------:|-----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    13.64 ms |   0.270 ms |   0.412 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,795.03 ms |  35.004 ms |  44.269 ms | 131.74 |    5.48 |
|                            BenchmarkGlobalScopeForSum | 1,541.17 ms |  30.556 ms |  40.791 ms | 113.26 |    4.49 |
|                                BenchmarkLocalScopeSum | 1,110.98 ms |  21.530 ms |  27.229 ms |  81.53 |    3.19 |
|                             BenchmarkLocalScopeForSum | 1,047.42 ms |  19.020 ms |  15.883 ms |  77.51 |    2.48 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,052.12 ms | 119.027 ms | 211.570 ms | 447.09 |   22.14 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,290.69 ms |  84.987 ms | 163.741 ms | 314.15 |   16.71 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 1,114.28 ms |  17.238 ms |  14.395 ms |  82.47 |    2.98 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 1,018.31 ms |  16.748 ms |  15.666 ms |  74.98 |    2.26 |
