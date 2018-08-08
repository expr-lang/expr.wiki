```
Benchmark_expr-8   	 1000000	      1865 ns/op
Benchmark_otto-8   	  300000	      4679 ns/op
Benchmark_goja-8   	  200000	      8568 ns/op
```

You can run benchmarks locally by `go test -bench=.` command.

* [bench_test.go](https://github.com/antonmedv/expr/blob/master/bench_test.go)