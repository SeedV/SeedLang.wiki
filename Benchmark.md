# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       327.5 μs |      6.47 μs |      6.05 μs |
|       BenchmarkForFib |       307.7 μs |      5.74 μs |      5.37 μs |
| BenchmarkRecursiveFib | 3,299,028.1 μs | 53,597.53 μs | 47,512.82 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                               Method |     Mean |    Error |  StdDev |
|------------------------------------- |---------:|---------:|--------:|
|           BenchmarkSyntaxParsePython | 161.9 μs |  3.04 μs | 4.56 μs |
| BenchmarkParsePythonWithSyntaxErrors | 167.4 μs |  2.99 μs | 3.32 μs |
|         BenchmarkSemanticParsePython | 657.4 μs | 10.17 μs | 8.49 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                                                Method |        Mean |      Error |     StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|-----------:|-----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    13.13 ms |   0.254 ms |   0.339 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,753.59 ms |  29.736 ms |  27.815 ms | 134.08 |    4.03 |
|                            BenchmarkGlobalScopeForSum | 1,422.63 ms |  19.681 ms |  18.410 ms | 108.78 |    2.98 |
|                                BenchmarkLocalScopeSum | 1,304.88 ms |  24.569 ms |  30.173 ms |  99.46 |    4.10 |
|                             BenchmarkLocalScopeForSum | 1,222.60 ms |  17.549 ms |  16.415 ms |  93.48 |    2.59 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,318.72 ms | 101.748 ms | 149.141 ms | 406.94 |   12.29 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,024.20 ms |  51.003 ms |  54.573 ms | 229.40 |    7.26 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,521.83 ms |  38.179 ms |  33.845 ms | 192.90 |    4.39 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,482.94 ms |  28.528 ms |  22.273 ms | 189.10 |    3.78 |
