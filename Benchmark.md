# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       448.2 μs |      2.99 μs |      2.65 μs |
|       BenchmarkForFib |       413.9 μs |      4.18 μs |      3.91 μs |
| BenchmarkRecursiveFib | 4,579,302.9 μs | 40,210.72 μs | 35,645.76 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                               Method |     Mean |    Error |  StdDev |
|------------------------------------- |---------:|---------:|--------:|
|           BenchmarkSyntaxParsePython | 213.8 μs |  2.20 μs | 1.84 μs |
| BenchmarkParsePythonWithSyntaxErrors | 214.0 μs |  2.72 μs | 2.41 μs |
|         BenchmarkSemanticParsePython | 870.2 μs | 10.65 μs | 9.97 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    18.55 ms |  0.193 ms |  0.171 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 2,308.95 ms | 18.849 ms | 17.631 ms | 124.59 |    1.62 |
|                            BenchmarkGlobalScopeForSum | 1,972.53 ms |  8.712 ms |  7.275 ms | 106.35 |    0.99 |
|                                BenchmarkLocalScopeSum | 1,809.75 ms | 24.199 ms | 22.636 ms |  97.56 |    1.92 |
|                             BenchmarkLocalScopeForSum | 1,677.44 ms |  8.843 ms |  7.839 ms |  90.46 |    1.06 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 7,314.93 ms | 33.296 ms | 27.803 ms | 394.39 |    3.64 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,290.40 ms | 28.261 ms | 26.436 ms | 231.31 |    2.37 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 3,393.52 ms | 23.700 ms | 22.169 ms | 183.10 |    2.33 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 3,431.99 ms | 17.522 ms | 16.390 ms | 185.02 |    1.73 |
