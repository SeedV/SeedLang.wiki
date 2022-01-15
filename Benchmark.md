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
| BenchmarkBytecodeFib | 3.113 s | 0.0620 s | 0.1210 s |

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
|                 BenchmarkAstSum | 6,570.4 ms | 130.86 ms | 308.45 ms | 6,745.0 ms |
| BenchmarkBytecodeGlobalScopeSum | 1,541.0 ms |   2.03 ms |   1.80 ms | 1,541.6 ms |
|  BenchmarkBytecodeLocalScopeSum |   697.0 ms |   0.37 ms |   0.33 ms |   696.9 ms |
