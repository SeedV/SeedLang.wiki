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
|          BenchmarkFib |       347.9 μs |      2.84 μs |      2.51 μs |
|       BenchmarkForFib |       322.6 μs |      0.20 μs |      0.18 μs |
| BenchmarkRecursiveFib | 3,374,275.3 μs | 56,060.55 μs | 52,439.07 μs |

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
|           BenchmarkSyntaxParsePython | 158.4 μs | 0.91 μs | 0.71 μs |
| BenchmarkParsePythonWithSyntaxErrors | 163.8 μs | 0.56 μs | 0.50 μs |
|         BenchmarkSemanticParsePython | 703.4 μs | 2.23 μs | 1.98 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8370C CPU 2.80GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |    Error |   StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|---------:|---------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    19.06 ms | 0.004 ms | 0.003 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,482.88 ms | 7.065 ms | 6.609 ms |  77.81 |    0.34 |
|                            BenchmarkGlobalScopeForSum | 1,508.52 ms | 1.959 ms | 1.737 ms |  79.15 |    0.10 |
|                                BenchmarkLocalScopeSum | 1,042.39 ms | 2.800 ms | 2.620 ms |  54.69 |    0.14 |
|                             BenchmarkLocalScopeForSum | 1,242.80 ms | 3.033 ms | 2.837 ms |  65.21 |    0.15 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,493.14 ms | 9.192 ms | 8.598 ms | 288.22 |    0.46 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,260.47 ms | 1.979 ms | 1.652 ms | 171.08 |    0.10 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,140.17 ms | 3.121 ms | 2.919 ms | 112.29 |    0.15 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,222.34 ms | 6.174 ms | 5.775 ms | 116.61 |    0.31 |
