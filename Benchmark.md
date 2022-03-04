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
|          BenchmarkBytecodeFib |       290.2 μs |     0.43 μs |     0.34 μs |
|       BenchmarkBytecodeForFib |       274.5 μs |     0.27 μs |     0.21 μs |
| BenchmarkBytecodeRecursiveFib | 3,252,117.5 μs | 4,929.21 μs | 4,369.62 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|                 BenchmarkParsePython | 334.7 μs | 2.55 μs | 2.39 μs |
| BenchmarkParsePythonWithSyntaxErrors | 295.0 μs | 2.13 μs | 1.89 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.200
  [Host]     : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT
  DefaultJob : .NET 6.0.2 (6.0.222.6406), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 6.706 s | 0.0137 s | 0.0129 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.798 s | 0.0004 s | 0.0003 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.457 s | 0.0011 s | 0.0010 s |
|     BenchmarkBytecodeLocalScopeSum | 1.268 s | 0.0046 s | 0.0041 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.048 s | 0.0010 s | 0.0009 s |
