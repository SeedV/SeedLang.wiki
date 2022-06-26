# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                Method |           Mean |       Error |      StdDev |
|---------------------- |---------------:|------------:|------------:|
|          BenchmarkFib |       313.5 μs |     0.89 μs |     0.75 μs |
|       BenchmarkForFib |       304.2 μs |     0.29 μs |     0.28 μs |
| BenchmarkRecursiveFib | 3,573,086.6 μs | 6,568.93 μs | 5,823.18 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 174.8 μs | 0.71 μs | 0.55 μs |
| BenchmarkParsePythonWithSyntaxErrors | 176.9 μs | 0.60 μs | 0.56 μs |
|         BenchmarkSemanticParsePython | 664.4 μs | 2.40 μs | 2.24 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    15.47 ms |  0.113 ms |  0.100 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,867.98 ms |  3.636 ms |  3.223 ms | 120.78 |    0.91 |
|                            BenchmarkGlobalScopeForSum | 1,549.92 ms |  2.026 ms |  1.692 ms | 100.14 |    0.63 |
|                                BenchmarkLocalScopeSum | 1,197.89 ms |  3.420 ms |  3.199 ms |  77.48 |    0.53 |
|                             BenchmarkLocalScopeForSum | 1,118.69 ms |  1.985 ms |  1.759 ms |  72.33 |    0.46 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,263.86 ms | 20.529 ms | 19.202 ms | 404.94 |    3.26 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,433.34 ms |  9.980 ms |  8.334 ms | 286.44 |    1.97 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 1,155.64 ms |  6.685 ms |  5.926 ms |  74.72 |    0.66 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 1,086.25 ms |  1.248 ms |  1.167 ms |  70.23 |    0.49 |
