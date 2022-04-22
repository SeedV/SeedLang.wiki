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
|          BenchmarkBytecodeFib |       304.6 μs |     0.66 μs |     0.52 μs |
|       BenchmarkBytecodeForFib |       291.8 μs |     4.85 μs |     7.40 μs |
| BenchmarkBytecodeRecursiveFib | 3,043,980.8 μs | 5,087.63 μs | 5,654.89 μs |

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
|           BenchmarkSyntaxParsePython | 173.0 μs | 1.29 μs | 1.21 μs |
| BenchmarkParsePythonWithSyntaxErrors | 172.5 μs | 0.70 μs | 0.65 μs |
|         BenchmarkSemanticParsePython | 516.5 μs | 5.38 μs | 5.03 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |  Median |
|----------------------------------- |--------:|---------:|---------:|--------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.743 s | 0.0409 s | 0.1207 s | 1.797 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.518 s | 0.0010 s | 0.0009 s | 1.518 s |
|     BenchmarkBytecodeLocalScopeSum | 1.328 s | 0.0014 s | 0.0012 s | 1.328 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.164 s | 0.0009 s | 0.0008 s | 1.164 s |
