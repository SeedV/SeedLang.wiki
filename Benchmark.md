# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       121.0 μs |      2.23 μs |      4.02 μs |
| BenchmarkBytecodeRecursiveFib | 3,027,184.4 μs | 14,129.59 μs | 13,216.83 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|                          Method |       Mean |    Error |   StdDev |
|-------------------------------- |-----------:|---------:|---------:|
|                 BenchmarkAstSum | 6,437.4 ms | 16.33 ms | 13.63 ms |
| BenchmarkBytecodeGlobalScopeSum | 1,560.6 ms |  4.96 ms |  4.14 ms |
|  BenchmarkBytecodeLocalScopeSum |   711.7 ms |  1.89 ms |  1.67 ms |
