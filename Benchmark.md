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
|          BenchmarkFib |       312.8 μs |     0.27 μs |     0.24 μs |
|       BenchmarkForFib |       300.2 μs |     0.23 μs |     0.21 μs |
| BenchmarkRecursiveFib | 3,590,575.7 μs | 2,880.79 μs | 2,249.13 μs |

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
|           BenchmarkSyntaxParsePython | 173.4 μs | 0.76 μs | 0.71 μs |
| BenchmarkParsePythonWithSyntaxErrors | 175.0 μs | 0.66 μs | 0.62 μs |
|         BenchmarkSemanticParsePython | 671.7 μs | 1.99 μs | 1.77 μs |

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
|                                    BenchmarkCSharpSum |    15.45 ms |  0.122 ms |  0.115 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,890.80 ms |  1.631 ms |  1.362 ms | 122.21 |    0.90 |
|                            BenchmarkGlobalScopeForSum | 1,565.14 ms |  2.112 ms |  1.872 ms | 101.23 |    0.75 |
|                                BenchmarkLocalScopeSum | 1,196.71 ms |  4.864 ms |  4.312 ms |  77.40 |    0.67 |
|                             BenchmarkLocalScopeForSum | 1,109.22 ms |  1.339 ms |  1.187 ms |  71.75 |    0.51 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,126.36 ms | 21.757 ms | 19.287 ms | 396.26 |    2.80 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 4,377.38 ms | 11.617 ms | 10.298 ms | 283.13 |    2.16 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 1,206.64 ms |  2.314 ms |  2.052 ms |  78.05 |    0.62 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 1,080.56 ms |  1.431 ms |  1.339 ms |  69.92 |    0.52 |
