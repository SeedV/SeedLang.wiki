# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|               Method |    Mean |    Error |   StdDev |
|--------------------- |--------:|---------:|---------:|
| BenchmarkBytecodeFib | 3.019 s | 0.0147 s | 0.0130 s |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|                          Method |       Mean |    Error |  StdDev |
|-------------------------------- |-----------:|---------:|--------:|
|                 BenchmarkAstSum | 6,799.2 ms | 10.46 ms | 9.79 ms |
| BenchmarkBytecodeGlobalScopeSum | 1,755.0 ms |  1.32 ms | 1.17 ms |
|  BenchmarkBytecodeLocalScopeSum |   802.5 ms |  0.27 ms | 0.22 ms |
