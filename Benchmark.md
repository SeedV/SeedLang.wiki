# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |       Error |      StdDev |
|---------------------- |---------------:|------------:|------------:|
|          BenchmarkFib |       346.1 μs |     0.23 μs |     0.22 μs |
|       BenchmarkForFib |       325.6 μs |     0.29 μs |     0.24 μs |
| BenchmarkRecursiveFib | 3,619,364.0 μs | 5,980.59 μs | 5,301.64 μs |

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
|           BenchmarkSyntaxParsePython | 169.3 μs | 0.44 μs | 0.41 μs |
| BenchmarkParsePythonWithSyntaxErrors | 171.3 μs | 0.74 μs | 0.70 μs |
|         BenchmarkSemanticParsePython | 703.1 μs | 0.95 μs | 0.84 μs |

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
|                                    BenchmarkCSharpSum |    15.30 ms |  0.199 ms |  0.186 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 1,871.30 ms |  3.893 ms |  3.039 ms | 122.09 |    1.53 |
|                            BenchmarkGlobalScopeForSum | 1,552.48 ms |  0.693 ms |  0.541 ms | 101.29 |    1.23 |
|                                BenchmarkLocalScopeSum | 1,404.89 ms |  5.881 ms |  5.501 ms |  91.82 |    1.18 |
|                             BenchmarkLocalScopeForSum | 1,331.46 ms |  1.867 ms |  1.746 ms |  87.02 |    1.09 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 5,818.07 ms | 32.500 ms | 30.400 ms | 380.24 |    4.90 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,333.56 ms |  8.866 ms |  7.859 ms | 217.76 |    2.89 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 2,789.69 ms | 18.879 ms | 17.659 ms | 182.33 |    2.85 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 2,747.09 ms | 12.028 ms | 10.663 ms | 179.45 |    2.06 |
