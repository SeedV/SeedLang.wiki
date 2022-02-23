# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       255.1 μs |     0.20 μs |     0.18 μs |
|       BenchmarkBytecodeForFib |       242.3 μs |     0.41 μs |     0.34 μs |
| BenchmarkBytecodeRecursiveFib | 3,310,176.8 μs | 5,514.37 μs | 5,158.15 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |  Median |
|----------------------------------- |--------:|---------:|---------:|--------:|
|                    BenchmarkAstSum | 6.697 s | 0.0107 s | 0.0095 s | 6.694 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.801 s | 0.0014 s | 0.0011 s | 1.801 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.314 s | 0.0276 s | 0.0813 s | 1.241 s |
|     BenchmarkBytecodeLocalScopeSum | 1.262 s | 0.0008 s | 0.0006 s | 1.261 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.041 s | 0.0008 s | 0.0007 s | 1.041 s |
