# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       301.7 μs |     0.17 μs |     0.15 μs |
|       BenchmarkBytecodeForFib |       288.3 μs |     0.44 μs |     0.39 μs |
| BenchmarkBytecodeRecursiveFib | 3,428,583.9 μs | 5,874.63 μs | 5,495.13 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 172.7 μs | 0.77 μs | 0.68 μs |
| BenchmarkParsePythonWithSyntaxErrors | 172.0 μs | 0.72 μs | 0.64 μs |
|         BenchmarkSemanticParsePython | 565.5 μs | 1.21 μs | 1.07 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.802 s | 0.0039 s | 0.0035 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.523 s | 0.0005 s | 0.0004 s |
|     BenchmarkBytecodeLocalScopeSum | 1.392 s | 0.0020 s | 0.0018 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.175 s | 0.0007 s | 0.0006 s |
