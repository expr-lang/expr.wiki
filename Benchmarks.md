```
Benchmark_expr-8   	  500000	      3050 ns/op
Benchmark_otto-8   	  300000	      4665 ns/op
Benchmark_goja-8   	  200000	      8739 ns/op
```

You can run benchmarks locally by `go test -bench=.` command.

* [bench_test.go](https://github.com/antonmedv/expr/blob/master/bench_test.go)