# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=macOS Monterey 12.1 (21C52) [Darwin 21.2.0]
Apple M1, 1 CPU, 8 logical and 8 physical cores
.NET SDK=6.0.100
  [Host]     : .NET 6.0.0 (6.0.21.52210), Arm64 RyuJIT
  DefaultJob : .NET 6.0.0 (6.0.21.52210), Arm64 RyuJIT


```
|               Method |    Mean |    Error |   StdDev |
|--------------------- |--------:|---------:|---------:|
| BenchmarkBytecodeFib | 1.960 s | 0.0090 s | 0.0080 s |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=macOS Monterey 12.1 (21C52) [Darwin 21.2.0]
Apple M1, 1 CPU, 8 logical and 8 physical cores
.NET SDK=6.0.100
  [Host]     : .NET 6.0.0 (6.0.21.52210), Arm64 RyuJIT
  DefaultJob : .NET 6.0.0 (6.0.21.52210), Arm64 RyuJIT


```
|                          Method |       Mean |    Error |   StdDev |
|-------------------------------- |-----------:|---------:|---------:|
|                 BenchmarkAstSum | 3,217.5 ms | 15.96 ms | 14.15 ms |
| BenchmarkBytecodeGlobalScopeSum |   754.2 ms |  8.92 ms |  7.90 ms |
|  BenchmarkBytecodeLocalScopeSum |   401.6 ms |  2.06 ms |  1.92 ms |
