# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       347.8 μs |      0.25 μs |      0.22 μs |
|       BenchmarkForFib |       328.9 μs |      3.36 μs |      3.14 μs |
| BenchmarkRecursiveFib | 3,259,731.3 μs | 14,228.33 μs | 12,613.05 μs |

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
|           BenchmarkSyntaxParsePython | 161.4 μs | 0.83 μs | 0.78 μs |
| BenchmarkParsePythonWithSyntaxErrors | 161.0 μs | 0.73 μs | 0.68 μs |
|         BenchmarkSemanticParsePython | 685.6 μs | 1.04 μs | 0.87 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    19.05 ms |  0.002 ms |  0.001 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,471.70 ms |  3.081 ms |  2.731 ms |  77.25 |    0.15 |
|                            BenchmarkGlobalScopeForSum | 1,504.10 ms |  2.936 ms |  2.603 ms |  78.92 |    0.12 |
|                                BenchmarkLocalScopeSum | 1,043.27 ms |  1.836 ms |  1.534 ms |  54.75 |    0.08 |
|                             BenchmarkLocalScopeForSum | 1,240.15 ms |  3.193 ms |  2.987 ms |  65.10 |    0.16 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,516.70 ms | 18.601 ms | 15.533 ms | 289.53 |    0.82 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,254.23 ms |  4.375 ms |  4.093 ms | 170.73 |    0.15 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,086.13 ms |  3.108 ms |  2.907 ms | 109.49 |    0.17 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,207.53 ms |  3.780 ms |  3.351 ms | 115.87 |    0.17 |
