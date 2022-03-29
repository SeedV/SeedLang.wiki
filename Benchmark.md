# Benchmark

## Fibonacci

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                        Method |           Mean |       Error |      StdDev |
|------------------------------ |---------------:|------------:|------------:|
|          BenchmarkBytecodeFib |       300.3 μs |     0.26 μs |     0.24 μs |
|       BenchmarkBytecodeForFib |       283.6 μs |     3.23 μs |     3.02 μs |
| BenchmarkBytecodeRecursiveFib | 3,526,165.0 μs | 5,048.07 μs | 4,721.97 μs |

## Parser

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                               Method |      Mean |    Error |   StdDev |
|------------------------------------- |----------:|---------:|---------:|
|           BenchmarkSyntaxParsePython |  64.54 μs | 0.786 μs | 0.735 μs |
| BenchmarkParsePythonWithSyntaxErrors |  66.25 μs | 0.787 μs | 0.697 μs |
|         BenchmarkSemanticParsePython | 352.76 μs | 6.306 μs | 5.898 μs |

## Sum

``` ini

BenchmarkDotNet=v0.13.1, OS=ubuntu 20.04
Intel Xeon Platinum 8272CL CPU 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET SDK=6.0.201
  [Host]     : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT
  DefaultJob : .NET 6.0.3 (6.0.322.12309), X64 RyuJIT


```
|                             Method |    Mean |    Error |   StdDev |
|----------------------------------- |--------:|---------:|---------:|
|                    BenchmarkAstSum | 7.109 s | 0.0282 s | 0.0264 s |
|    BenchmarkBytecodeGlobalScopeSum | 1.782 s | 0.0016 s | 0.0015 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.504 s | 0.0066 s | 0.0061 s |
|     BenchmarkBytecodeLocalScopeSum | 1.334 s | 0.0044 s | 0.0037 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.167 s | 0.0014 s | 0.0012 s |
