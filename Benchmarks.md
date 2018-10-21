```
Benchmark_expr-8   	 1000000	      1677 ns/op
Benchmark_otto-8   	  300000	      4950 ns/op
Benchmark_goja-8   	  200000	      8647 ns/op
```

You can run benchmarks locally by `go test -bench=.` command.

* [bench_test.go](https://gist.github.com/antonmedv/2a7ccbc59406936d5f29c1e615c4ed0b)
