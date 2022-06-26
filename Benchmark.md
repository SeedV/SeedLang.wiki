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
|          BenchmarkFib |       314.5 μs |     0.60 μs |     0.53 μs |
|       BenchmarkForFib |       300.7 μs |     0.16 μs |     0.15 μs |
| BenchmarkRecursiveFib | 3,611,095.8 μs | 3,059.47 μs | 2,388.64 μs |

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
|           BenchmarkSyntaxParsePython | 170.5 μs | 0.62 μs | 0.55 μs |
| BenchmarkParsePythonWithSyntaxErrors | 173.5 μs | 0.41 μs | 0.38 μs |
|         BenchmarkSemanticParsePython | 664.2 μs | 3.53 μs | 3.13 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.301
  [Host]     : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT
  DefaultJob : .NET 6.0.6 (6.0.622.26707), X64 RyuJIT


```
|                                                Method |        Mean |    Error |   StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|---------:|---------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    15.55 ms | 0.240 ms | 0.224 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,858.05 ms | 1.019 ms | 0.851 ms | 119.56 |    1.71 |
|                            BenchmarkGlobalScopeForSum | 1,538.30 ms | 1.383 ms | 1.226 ms |  98.87 |    1.43 |
|                                BenchmarkLocalScopeSum | 1,191.37 ms | 2.148 ms | 1.794 ms |  76.66 |    1.13 |
|                             BenchmarkLocalScopeForSum | 1,116.87 ms | 0.527 ms | 0.440 ms |  71.87 |    1.02 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,114.12 ms | 9.456 ms | 8.845 ms | 393.33 |    5.94 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,286.09 ms | 5.488 ms | 4.865 ms | 211.21 |    3.02 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 1,192.17 ms | 2.256 ms | 2.110 ms |  76.69 |    1.10 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 1,083.81 ms | 1.456 ms | 1.362 ms |  69.72 |    0.98 |
