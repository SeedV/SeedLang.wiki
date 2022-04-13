# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                        Method |           Mean |        Error |        StdDev |
|------------------------------ |---------------:|-------------:|--------------:|
|          BenchmarkBytecodeFib |       282.5 μs |      4.30 μs |       3.59 μs |
|       BenchmarkBytecodeForFib |       268.3 μs |      3.64 μs |       3.23 μs |
| BenchmarkBytecodeRecursiveFib | 3,727,716.9 μs | 73,816.19 μs | 172,542.96 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                               Method |     Mean |   Error |  StdDev |
|------------------------------------- |---------:|--------:|--------:|
|           BenchmarkSyntaxParsePython | 185.8 μs | 3.61 μs | 3.37 μs |
| BenchmarkParsePythonWithSyntaxErrors | 188.3 μs | 1.75 μs | 1.64 μs |
|         BenchmarkSemanticParsePython | 610.8 μs | 8.88 μs | 8.30 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8171M CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.202
  [Host]     : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT
  DefaultJob : .NET 6.0.4 (6.0.422.16404), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 1.961 s | 0.0247 s | 0.0231 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.724 s | 0.0335 s | 0.0359 s |
|     BenchmarkBytecodeLocalScopeSum | 1.542 s | 0.0188 s | 0.0176 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.303 s | 0.0259 s | 0.0243 s |
