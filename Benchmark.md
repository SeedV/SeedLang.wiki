# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       354.2 μs |      1.69 μs |      1.58 μs |
|       BenchmarkForFib |       327.7 μs |      0.61 μs |      0.54 μs |
| BenchmarkRecursiveFib | 3,584,901.9 μs | 15,579.16 μs | 13,009.30 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 166.6 μs | 0.76 μs | 0.71 μs |
| BenchmarkParsePythonWithSyntaxErrors | 170.3 μs | 0.46 μs | 0.41 μs |
|         BenchmarkSemanticParsePython | 700.0 μs | 1.15 μs | 1.08 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.302
  [Host]     : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT
  DefaultJob : .NET 6.0.7 (6.0.722.32202), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    15.45 ms |  0.209 ms |  0.196 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,902.62 ms |  3.000 ms |  2.806 ms | 123.15 |    1.63 |
|                            BenchmarkGlobalScopeForSum | 1,565.23 ms |  1.102 ms |  0.860 ms | 101.50 |    1.30 |
|                                BenchmarkLocalScopeSum | 1,405.09 ms |  3.563 ms |  3.158 ms |  90.99 |    1.18 |
|                             BenchmarkLocalScopeForSum | 1,334.24 ms |  0.665 ms |  0.519 ms |  86.52 |    1.08 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,775.29 ms | 96.766 ms | 90.515 ms | 373.81 |    7.38 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,410.58 ms | 68.131 ms | 81.105 ms | 219.45 |    5.33 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,758.50 ms | 11.654 ms | 10.331 ms | 178.64 |    2.42 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,703.81 ms |  6.251 ms |  5.541 ms | 175.10 |    2.20 |
