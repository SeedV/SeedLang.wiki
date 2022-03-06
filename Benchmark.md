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
|          BenchmarkBytecodeFib |       295.0 μs |     0.46 μs |     0.41 μs |
|       BenchmarkBytecodeForFib |       279.5 μs |     0.44 μs |     0.39 μs |
| BenchmarkBytecodeRecursiveFib | 3,350,152.3 μs | 1,721.47 μs | 1,344.01 μs |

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
|                 BenchmarkParsePython | 346.2 μs | 0.52 μs | 0.49 μs |
| BenchmarkParsePythonWithSyntaxErrors | 303.3 μs | 0.67 μs | 0.60 μs |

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
|                    BenchmarkAstSum | 6.843 s | 0.0043 s | 0.0040 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.833 s | 0.0030 s | 0.0027 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.483 s | 0.0008 s | 0.0007 s |
|     BenchmarkBytecodeLocalScopeSum | 1.384 s | 0.0024 s | 0.0020 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.145 s | 0.0008 s | 0.0006 s |
