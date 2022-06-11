# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                        Method |           Mean |        Error |       StdDev |
|------------------------------ |---------------:|-------------:|-------------:|
|          BenchmarkBytecodeFib |       404.1 μs |      7.21 μs |      6.39 μs |
|       BenchmarkBytecodeForFib |       381.8 μs |      7.60 μs |      7.80 μs |
| BenchmarkBytecodeRecursiveFib | 4,269,976.8 μs | 81,010.78 μs | 79,563.41 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                               Method |     Mean |    Error |   StdDev |
|------------------------------------- |---------:|---------:|---------:|
|           BenchmarkSyntaxParsePython | 252.1 μs |  4.90 μs |  6.37 μs |
| BenchmarkParsePythonWithSyntaxErrors | 220.2 μs |  4.32 μs |  6.05 μs |
|         BenchmarkSemanticParsePython | 838.0 μs | 16.71 μs | 25.02 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.300
  [Host]     : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT
  DefaultJob : .NET 6.0.5 (6.0.522.21309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|    BenchmarkBytecodeGlobalScopeSum | 2.183 s | 0.0411 s | 0.0422 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.939 s | 0.0374 s | 0.0384 s |
|     BenchmarkBytecodeLocalScopeSum | 1.309 s | 0.0256 s | 0.0285 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.256 s | 0.0246 s | 0.0337 s |
