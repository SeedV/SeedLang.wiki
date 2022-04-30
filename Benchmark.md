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
|          BenchmarkBytecodeFib |       303.5 μs |     0.44 μs |     0.34 μs |
|       BenchmarkBytecodeForFib |       290.2 μs |     0.27 μs |     0.22 μs |
| BenchmarkBytecodeRecursiveFib | 3,440,055.6 μs | 6,996.78 μs | 6,202.46 μs |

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
|           BenchmarkSyntaxParsePython | 174.1 μs | 0.33 μs | 0.29 μs |
| BenchmarkParsePythonWithSyntaxErrors | 173.2 μs | 0.21 μs | 0.16 μs |
|         BenchmarkSemanticParsePython | 567.4 μs | 1.14 μs | 1.01 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.799 s | 0.0063 s | 0.0059 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.502 s | 0.0016 s | 0.0015 s |
|     BenchmarkBytecodeLocalScopeSum | 1.316 s | 0.0015 s | 0.0014 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.197 s | 0.0009 s | 0.0008 s |
