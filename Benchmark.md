# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|               Method |    Mean |    Error |   StdDev |
|--------------------- |--------:|---------:|---------:|
| BenchmarkBytecodeFib | 3.278 s | 0.0476 s | 0.0398 s |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.101
  [Host]     : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT
  DefaultJob : .NET 6.0.1 (6.0.121.56705), X64 RyuJIT


```
|                          Method |       Mean |     Error |   StdDev |
|-------------------------------- |-----------:|----------:|---------:|
|                 BenchmarkAstSum | 6,287.1 ms | 108.52 ms | 96.20 ms |
| BenchmarkBytecodeGlobalScopeSum | 1,676.9 ms |  27.14 ms | 24.06 ms |
|  BenchmarkBytecodeLocalScopeSum |   811.2 ms |  11.78 ms | 11.02 ms |
