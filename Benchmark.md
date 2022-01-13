# Benchmark

## Fibonacci


## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|                          Method |       Mean |     Error |    StdDev |     Median |
|-------------------------------- |-----------:|----------:|----------:|-----------:|
|                 BenchmarkAstSum | 6,513.6 ms | 129.28 ms | 345.08 ms | 6,776.4 ms |
| BenchmarkBytecodeGlobalScopeSum | 1,586.2 ms |  30.93 ms |  44.36 ms | 1,574.4 ms |
|  BenchmarkBytecodeLocalScopeSum |   794.8 ms |   0.20 ms |   0.19 ms |   794.8 ms |
