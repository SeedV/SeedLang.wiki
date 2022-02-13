# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.102
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |        Error |        StdDev |         Median |
|------------------------------ |---------------:|-------------:|--------------:|---------------:|
|          BenchmarkBytecodeFib |       242.5 μs |      0.56 μs |       0.55 μs |       242.5 μs |
|       BenchmarkBytecodeForFib |       253.5 μs |      5.03 μs |      14.26 μs |       264.6 μs |
| BenchmarkBytecodeRecursiveFib | 3,057,719.2 μs | 62,677.49 μs | 184,806.00 μs | 3,008,241.1 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.102
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |       Mean |    Error |   StdDev |
|----------------------------------- |-----------:|---------:|---------:|
|                    BenchmarkAstSum | 6,248.9 ms | 53.07 ms | 49.64 ms |
|    BenchmarkBytecodeGlobalScopeSum | 1,569.6 ms |  3.44 ms |  3.05 ms |
| BenchmarkBytecodeGlobalScopeForSum | 1,251.4 ms |  3.43 ms |  3.21 ms |
|     BenchmarkBytecodeLocalScopeSum |   681.3 ms |  0.95 ms |  0.89 ms |
|  BenchmarkBytecodeLocalScopeForSum |   824.3 ms |  4.84 ms |  4.52 ms |
