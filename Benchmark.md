# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                Method |           Mean |        Error |       StdDev |
|---------------------- |---------------:|-------------:|-------------:|
|          BenchmarkFib |       407.6 μs |      7.58 μs |      9.03 μs |
|       BenchmarkForFib |       393.1 μs |      7.78 μs |     10.91 μs |
| BenchmarkRecursiveFib | 4,155,601.8 μs | 36,132.17 μs | 33,798.05 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 195.2 μs |  3.77 μs |  5.41 μs |
| BenchmarkParsePythonWithSyntaxErrors | 201.1 μs |  3.97 μs |  5.17 μs |
|         BenchmarkSemanticParsePython | 804.6 μs | 15.54 μs | 20.20 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v3 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.400
  [Host]     : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT
  DefaultJob : .NET 6.0.8 (6.0.822.36306), X64 RyuJIT


```
|                                                Method |        Mean |     Error |    StdDev |  Ratio | RatioSD |
|------------------------------------------------------ |------------:|----------:|----------:|-------:|--------:|
|                                    BenchmarkCSharpSum |    16.54 ms |  0.315 ms |  0.280 ms |   1.00 |    0.00 |
|                               BenchmarkGlobalScopeSum | 2,024.04 ms | 33.592 ms | 31.422 ms | 122.31 |    2.47 |
|                            BenchmarkGlobalScopeForSum | 1,765.58 ms | 29.908 ms | 24.974 ms | 106.68 |    2.73 |
|                                BenchmarkLocalScopeSum | 1,605.12 ms | 31.970 ms | 39.262 ms |  98.02 |    3.30 |
|                             BenchmarkLocalScopeForSum | 1,550.53 ms | 22.514 ms | 21.059 ms |  93.86 |    2.08 |
|    BenchmarkGlobalScopeSumWithVariableTrackingEnabled | 6,523.88 ms | 49.788 ms | 46.572 ms | 394.61 |    7.42 |
| BenchmarkGlobalScopeForSumWithVariableTrackingEnabled | 3,819.94 ms | 58.683 ms | 54.892 ms | 231.11 |    5.20 |
|     BenchmarkLocalScopeSumWithVariableTrackingEnabled | 3,021.97 ms | 44.975 ms | 42.070 ms | 182.88 |    4.13 |
|  BenchmarkLocalScopeForSumWithVariableTrackingEnabled | 3,125.94 ms | 34.726 ms | 32.482 ms | 189.12 |    3.52 |
