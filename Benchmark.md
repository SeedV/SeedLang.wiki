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
|          BenchmarkBytecodeFib |       300.9 μs |     0.80 μs |     0.71 μs |
|       BenchmarkBytecodeForFib |       283.4 μs |     0.38 μs |     0.35 μs |
| BenchmarkBytecodeRecursiveFib | 3,439,552.6 μs | 1,881.87 μs | 1,571.45 μs |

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
|           BenchmarkSyntaxParsePython |  62.89 μs | 0.485 μs | 0.454 μs |
| BenchmarkParsePythonWithSyntaxErrors |  64.24 μs | 0.201 μs | 0.178 μs |
|         BenchmarkSemanticParsePython | 348.02 μs | 1.654 μs | 1.547 μs |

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
|    BenchmarkBytecodeGlobalScopeSum | 1.799 s | 0.0041 s | 0.0038 s |
| BenchmarkBytecodeGlobalScopeForSum | 1.517 s | 0.0012 s | 0.0010 s |
|     BenchmarkBytecodeLocalScopeSum | 1.326 s | 0.0065 s | 0.0058 s |
|  BenchmarkBytecodeLocalScopeForSum | 1.158 s | 0.0008 s | 0.0008 s |
