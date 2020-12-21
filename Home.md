# Sample output
```
# JMH version: 1.27
# VM version: JDK 1.8.0_241, Java HotSpot(TM) 64-Bit Server VM, 25.241-b07
# VM invoker: /Library/Java/JavaVirtualMachines/jdk1.8.0_241.jdk/Contents/Home/jre/bin/java
# VM options: -javaagent:/Applications/IntelliJ IDEA.app/Contents/lib/idea_rt.jar=59867:/Applications/IntelliJ IDEA.app/Contents/bin -Dfile.encoding=UTF-8
# JMH blackhole mode: full blackhole + dont-inline hint
# Warmup: 3 iterations, 10 s each
# Measurement: 3 iterations, 10 s each
# Timeout: 60 s per iteration
# Threads: 1 thread, will synchronize iterations
# Benchmark mode: Throughput, ops/time
# Benchmark: com.netbase.MyBenchmarks.benchContinuousByteStringSplitter

# Run progress: 0.00% complete, ETA 00:12:00
# Warmup Fork: 1 of 1
# Warmup Iteration   1: 2878285.505 ops/s
# Warmup Iteration   2: 6135129.861 ops/s
# Warmup Iteration   3: 6145560.620 ops/s
Iteration   1: 6070248.952 ops/s
Iteration   2: 6087346.051 ops/s
Iteration   3: 6084225.268 ops/s

# Run progress: 8.33% complete, ETA 00:11:27
# Fork: 1 of 5
# Warmup Iteration   1: 5958777.533 ops/s
# Warmup Iteration   2: 6138718.700 ops/s
# Warmup Iteration   3: 6111211.830 ops/s
Iteration   1: 6117498.395 ops/s
Iteration   2: 6122555.385 ops/s
Iteration   3: 6156946.806 ops/s

# Run progress: 16.67% complete, ETA 00:10:17
# Fork: 2 of 5
# Warmup Iteration   1: 5016030.227 ops/s
# Warmup Iteration   2: 5172583.899 ops/s
# Warmup Iteration   3: 5224265.261 ops/s
Iteration   1: 5182104.798 ops/s
Iteration   2: 5178785.306 ops/s
Iteration   3: 5193055.258 ops/s

# Run progress: 25.00% complete, ETA 00:09:13
# Fork: 3 of 5
# Warmup Iteration   1: 5023219.030 ops/s
# Warmup Iteration   2: 5139417.203 ops/s
# Warmup Iteration   3: 5213311.796 ops/s
Iteration   1: 5233137.938 ops/s
Iteration   2: 5232990.368 ops/s
Iteration   3: 5245274.740 ops/s

# Run progress: 33.33% complete, ETA 00:08:11
# Fork: 4 of 5
# Warmup Iteration   1: 5874041.509 ops/s
# Warmup Iteration   2: 6077917.078 ops/s
# Warmup Iteration   3: 6047521.295 ops/s
Iteration   1: 6077193.788 ops/s
Iteration   2: 6060903.898 ops/s
Iteration   3: 6059328.493 ops/s

# Run progress: 41.67% complete, ETA 00:07:09
# Fork: 5 of 5
# Warmup Iteration   1: 5762329.374 ops/s
# Warmup Iteration   2: 5994147.763 ops/s
# Warmup Iteration   3: 6015915.925 ops/s
Iteration   1: 5950441.122 ops/s
Iteration   2: 5985219.874 ops/s
Iteration   3: 5990427.183 ops/s


Result "com.netbase.MyBenchmarks.benchContinuousByteStringSplitter":
  5719057.557 ±(99.9%) 463003.222 ops/s [Average]
  (min, avg, max) = (5178785.306, 5719057.557, 6156946.806), stdev = 433093.501
  CI (99.9%): [5256054.335, 6182060.778] (assumes normal distribution)


# JMH version: 1.27
# VM version: JDK 1.8.0_241, Java HotSpot(TM) 64-Bit Server VM, 25.241-b07
# VM invoker: /Library/Java/JavaVirtualMachines/jdk1.8.0_241.jdk/Contents/Home/jre/bin/java
# VM options: -javaagent:/Applications/IntelliJ IDEA.app/Contents/lib/idea_rt.jar=59867:/Applications/IntelliJ IDEA.app/Contents/bin -Dfile.encoding=UTF-8
# JMH blackhole mode: full blackhole + dont-inline hint
# Warmup: 3 iterations, 10 s each
# Measurement: 3 iterations, 10 s each
# Timeout: 60 s per iteration
# Threads: 1 thread, will synchronize iterations
# Benchmark mode: Throughput, ops/time
# Benchmark: com.netbase.MyBenchmarks.benchContinuousByteStringSplitterRevise

# Run progress: 50.00% complete, ETA 00:06:07
# Warmup Fork: 1 of 1
# Warmup Iteration   1: 6902825.528 ops/s
# Warmup Iteration   2: 7465407.947 ops/s
# Warmup Iteration   3: 7410316.964 ops/s
Iteration   1: 7408453.042 ops/s
Iteration   2: 7348094.063 ops/s
Iteration   3: 7447671.424 ops/s

# Run progress: 58.33% complete, ETA 00:05:06
# Fork: 1 of 5
# Warmup Iteration   1: 6979590.836 ops/s
# Warmup Iteration   2: 7351107.875 ops/s
# Warmup Iteration   3: 7268557.360 ops/s
Iteration   1: 7224626.281 ops/s
Iteration   2: 7294958.064 ops/s
Iteration   3: 7292690.610 ops/s

# Run progress: 66.67% complete, ETA 00:04:04
# Fork: 2 of 5
# Warmup Iteration   1: 6927450.001 ops/s
# Warmup Iteration   2: 7360837.355 ops/s
# Warmup Iteration   3: 7341953.883 ops/s
Iteration   1: 7299705.754 ops/s
Iteration   2: 7323940.058 ops/s
Iteration   3: 7248125.373 ops/s

# Run progress: 75.00% complete, ETA 00:03:03
# Fork: 3 of 5
# Warmup Iteration   1: 7018391.303 ops/s
# Warmup Iteration   2: 7141519.099 ops/s
# Warmup Iteration   3: 7067798.893 ops/s
Iteration   1: 6969913.824 ops/s
Iteration   2: 7087737.535 ops/s
Iteration   3: 7136244.941 ops/s

# Run progress: 83.33% complete, ETA 00:02:02
# Fork: 4 of 5
# Warmup Iteration   1: 7056287.270 ops/s
# Warmup Iteration   2: 7574427.773 ops/s
# Warmup Iteration   3: 7542355.450 ops/s
Iteration   1: 7391460.459 ops/s
Iteration   2: 7384996.020 ops/s
Iteration   3: 7341391.462 ops/s

# Run progress: 91.67% complete, ETA 00:01:01
# Fork: 5 of 5
# Warmup Iteration   1: 6880097.387 ops/s
# Warmup Iteration   2: 7330503.823 ops/s
# Warmup Iteration   3: 7359344.864 ops/s
Iteration   1: 7458244.310 ops/s
Iteration   2: 7534724.973 ops/s
Iteration   3: 7444307.877 ops/s


Result "com.netbase.MyBenchmarks.benchContinuousByteStringSplitterRevise":
  7295537.836 ±(99.9%) 158520.453 ops/s [Average]
  (min, avg, max) = (6969913.824, 7295537.836, 7534724.973), stdev = 148280.130
  CI (99.9%): [7137017.383, 7454058.289] (assumes normal distribution)


# Run complete. Total time: 00:12:13

REMEMBER: The numbers below are just data. To gain reusable insights, you need to follow up on
why the numbers are the way they are. Use profilers (see -prof, -lprof), design factorial
experiments, perform baseline and negative tests that provide experimental control, make sure
the benchmarking environment is safe on JVM/OS/HW level, ask for reviews from the domain experts.
Do not assume the numbers tell you what you want them to tell.

Benchmark                                              Mode  Cnt        Score        Error  Units
MyBenchmarks.benchContinuousByteStringSplitter        thrpt   15  5719057.557 ± 463003.222  ops/s
MyBenchmarks.benchContinuousByteStringSplitterRevise  thrpt   15  7295537.836 ± 158520.453  ops/s
```
