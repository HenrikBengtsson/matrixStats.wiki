




[matrixStats]: Benchmark report

---------------------------------------



# sum2() benchmarks

This report benchmark the performance of sum2() against alternative methods.

## Alternative methods

* sum() + [()

as below

```r
> sum2_R <- function(x, na.rm = FALSE, idxs) {
+     sum(x[idxs], na.rm = na.rm)
+ }
```


## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector


#### All elements
```r
> x <- data[["n = 1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081142 164.6    5723390 305.7  5723390 305.7
Vcells 32245101 246.1   56329280 429.8 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|   median|       uq|      max|
|:--|:----|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |sum  | 0.000781| 0.0008215| 0.0008782| 0.000835| 0.000854| 0.004185|
|1  |sum2 | 0.002762| 0.0028190| 0.0032130| 0.002893| 0.002968| 0.032212|


|   |expr |      min|       lq|     mean|   median|      uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |sum2 | 3.536492| 3.431528| 3.658707| 3.464671| 3.47541| 7.697013|
_Figure: Benchmarking of sum2() and sum() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079040 164.5    5723390 305.7  5723390 305.7
Vcells 10610873  81.0   45063424 343.9 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum+[() | 0.001146| 0.0013065| 0.0017813| 0.0014555| 0.0015885| 0.024711|
|1  |sum2    | 0.001957| 0.0020765| 0.0023674| 0.0021400| 0.0022570| 0.021257|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |sum2    | 1.707679| 1.589361| 1.329031| 1.470285| 1.420837| 0.8602242|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079106 164.5    5723390 305.7  5723390 305.7
Vcells 10611025  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |sum+[() | 0.001689| 0.0018250| 0.0021768| 0.001952| 0.0020835| 0.022815|
|1  |sum2    | 0.002305| 0.0023845| 0.0027170| 0.002517| 0.0025940| 0.021952|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |sum2    | 1.364713| 1.306575| 1.248151| 1.289447| 1.24502| 0.962174|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079169 164.5    5723390 305.7  5723390 305.7
Vcells 10611779  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|  median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|-------:|---------:|--------:|
|2  |sum+[() | 0.002493| 0.0026540| 0.0028691| 0.00273| 0.0028410| 0.013520|
|1  |sum2    | 0.003066| 0.0031305| 0.0033999| 0.00327| 0.0033505| 0.015241|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |sum+[() | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2    | 1.229844| 1.17954| 1.185014| 1.197802| 1.179338| 1.127293|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079167 164.5    5723390 305.7  5723390 305.7
Vcells 10611403  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|   median|        uq|      max|
|:--|:----|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |sum  | 0.005386| 0.0055235| 0.0056230| 0.005562| 0.0056605| 0.008987|
|1  |sum2 | 0.012023| 0.0120905| 0.0124289| 0.012141| 0.0122835| 0.035206|


|   |expr |      min|      lq|     mean|   median|       uq|      max|
|:--|:----|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.232269| 2.18892| 2.210367| 2.182848| 2.170038| 3.917436|
_Figure: Benchmarking of sum2() and sum() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079295 164.5    5723390 305.7  5723390 305.7
Vcells 10612461  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.005393| 0.0054875| 0.0058037| 0.005567| 0.0057025| 0.025172|
|2  |sum+[() | 0.005132| 0.0054155| 0.0057922| 0.005619| 0.0058345| 0.011378|


|   |expr    |       min|        lq|      mean|   median|       uq|       max|
|:--|:-------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |sum2    | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 0.9516039| 0.9868793| 0.9980065| 1.009341| 1.023148| 0.4520102|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079358 164.5    5723390 305.7  5723390 305.7
Vcells 10613730  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.009134| 0.0093150| 0.0099556| 0.0093880| 0.0095225| 0.059558|
|2  |sum+[() | 0.009434| 0.0097715| 0.0102428| 0.0099565| 0.0101455| 0.017975|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.032844| 1.049007| 1.028857| 1.060556| 1.065424| 0.3018066|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079421 164.5    5723390 305.7  5723390 305.7
Vcells 10616022  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|        lq|      mean|   median|        uq|      max|
|:--|:-------|-------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.01637| 0.0165100| 0.0171662| 0.016701| 0.0168590| 0.040875|
|2  |sum+[() | 0.01782| 0.0181135| 0.0191977| 0.018280| 0.0185275| 0.076845|


|   |expr    |      min|       lq|     mean|   median|       uq|  max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|----:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00|
|2  |sum+[() | 1.088577| 1.097123| 1.118347| 1.094545| 1.098968| 1.88|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079419 164.5    5723390 305.7  5723390 305.7
Vcells 10615955  81.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.051854| 0.0533200| 0.0537143| 0.0534460| 0.0535790| 0.071443|
|1  |sum2 | 0.105035| 0.1051325| 0.1057919| 0.1052395| 0.1053805| 0.139548|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.025591| 1.971727| 1.969531| 1.969081| 1.966825| 1.953277|
_Figure: Benchmarking of sum2() and sum() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079547 164.5    5723390 305.7  5723390 305.7
Vcells 10622413  81.1   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.038395| 0.0385490| 0.0414932| 0.0386510| 0.0388465| 0.101101|
|2  |sum+[() | 0.044245| 0.0447195| 0.0475054| 0.0450295| 0.0454795| 0.087514|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.152364| 1.160069| 1.144897| 1.165028| 1.170749| 0.8656096|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079610 164.5    5723390 305.7  5723390 305.7
Vcells 10632823  81.2   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.074428| 0.0746535| 0.0797139| 0.0748110| 0.0760515| 0.162670|
|2  |sum+[() | 0.084229| 0.0851325| 0.0888795| 0.0858975| 0.0887555| 0.146054|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.131684| 1.140368| 1.114981| 1.148193| 1.167045| 0.8978546|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079673 164.5    5723390 305.7  5723390 305.7
Vcells 10652865  81.3   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.146530| 0.146721| 0.1477011| 0.1468215| 0.1471635| 0.194790|
|2  |sum+[() | 0.166473| 0.168088| 0.1906056| 0.1687855| 0.2043385| 0.272986|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.136102| 1.14563| 1.290482| 1.149597| 1.388513| 1.401437|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079671 164.5    5723390 305.7  5723390 305.7
Vcells 10652926  81.3   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|      lq|      mean|    median|        uq|      max|
|:--|:----|--------:|-------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.514447| 0.52790| 0.5327692| 0.5281425| 0.5312265| 0.659209|
|1  |sum2 | 1.030471| 1.03079| 1.0340056| 1.0316440| 1.0336380| 1.071825|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.003065| 1.952624| 1.940813| 1.953344| 1.945758| 1.625926|
_Figure: Benchmarking of sum2() and sum() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079799 164.5    5723390 305.7  5723390 305.7
Vcells 10713384  81.8   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.364072| 0.371120| 0.3878222| 0.3841210| 0.3966535| 0.503745|
|2  |sum+[() | 0.437172| 0.577072| 0.6445085| 0.6826995| 0.7092365| 0.876470|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |sum+[() | 1.200784| 1.554947| 1.661866| 1.777303| 1.78805| 1.739908|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079862 164.5    5723390 305.7  5723390 305.7
Vcells 10813428  82.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.723841| 0.7392815| 0.7623994| 0.7527685| 0.7708445| 1.004283|
|2  |sum+[() | 0.856715| 0.8977555| 1.1200979| 1.1527935| 1.3275780| 1.520038|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.183568| 1.214362| 1.469175| 1.531405| 1.722238| 1.513555|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079925 164.5    5723390 305.7  5723390 305.7
Vcells 11013993  84.1   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.446583| 1.452907| 1.481321| 1.458179| 1.471872| 2.061248|
|2  |sum+[() | 1.674704| 1.691540| 1.852006| 1.707576| 1.779578| 5.269759|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.157696| 1.164246| 1.250239| 1.171033| 1.209057| 2.556587|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3079923 164.5    5723390 305.7  5723390 305.7
Vcells 11013617  84.1   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |       min|        lq|      mean|    median|        uq|      max|
|:--|:----|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  |  5.383251|  5.582654|  7.146687|  6.685312|  8.052632| 13.20213|
|1  |sum2 | 10.387254| 10.528917| 11.802869| 11.502989| 12.926134| 14.82679|


|   |expr |     min|       lq|     mean|   median|       uq|      max|
|:--|:----|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.92955| 1.886006| 1.651516| 1.720636| 1.605206| 1.123061|
_Figure: Benchmarking of sum2() and sum() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080051 164.5    5723390 305.7  5723390 305.7
Vcells 11614075  88.7   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 4.351121| 4.635152| 4.962029| 4.728032| 5.087304|  8.300695|
|2  |sum+[() | 7.433352| 8.159976| 8.908962| 8.358014| 8.924226| 16.373546|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.708376| 1.760455| 1.795427| 1.767758| 1.754215| 1.972551|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080114 164.5    5723390 305.7  5723390 305.7
Vcells 12614751  96.3   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |sum2    | 7.577548|  7.898775|  8.081584|  8.017014|  8.110045|  9.759828|
|2  |sum+[() | 9.882564| 10.177157| 12.553577| 12.589379| 13.847139| 19.822396|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.30419| 1.288447| 1.553356| 1.570333| 1.707406| 2.031019|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080177 164.5    5723390 305.7  5723390 305.7
Vcells 14614793 111.6   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 14.78429| 15.72156| 16.07469| 15.94687| 16.16928|  20.35414|
|2  |sum+[() | 17.95182| 19.01709| 26.32007| 22.44965| 26.35965| 276.61038|


|   |expr    |     min|       lq|    mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|-------:|--------:|-------:|--------:|
|1  |sum2    | 1.00000| 1.000000| 1.00000| 1.000000| 1.00000|  1.00000|
|2  |sum+[() | 1.21425| 1.209619| 1.63736| 1.407778| 1.63023| 13.58988|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.8,benchmark.png)




## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector


#### All elements
```r
> x <- data[["n = 1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080175 164.5    5723390 305.7  5723390 305.7
Vcells 20169917 153.9   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.000934| 0.0009520| 0.0010361| 0.0009985| 0.0010330| 0.004495|
|1  |sum2 | 0.002519| 0.0025775| 0.0029948| 0.0026060| 0.0027635| 0.034641|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.697002| 2.707458| 2.890379| 2.609915| 2.675218| 7.706563|
_Figure: Benchmarking of sum2() and sum() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080300 164.6    5723390 305.7  5723390 305.7
Vcells 16171224 123.4   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum+[() | 0.001418| 0.0015385| 0.0017556| 0.0016080| 0.0017555| 0.011970|
|1  |sum2    | 0.001947| 0.0020200| 0.0022699| 0.0021145| 0.0022275| 0.014261|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2    | 1.373061| 1.312967| 1.292947| 1.314988| 1.268869| 1.191395|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080366 164.6    5723390 305.7  5723390 305.7
Vcells 16171373 123.4   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |sum+[() | 0.002012| 0.0025260| 0.0041921| 0.0030580| 0.003893| 0.079076|
|1  |sum2    | 0.002351| 0.0028585| 0.0041400| 0.0032345| 0.003855| 0.056485|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |sum+[() | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |sum2    | 1.168489| 1.131631| 0.9875814| 1.057718| 0.9902389| 0.7143128|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080429 164.6    5723390 305.7  5723390 305.7
Vcells 16171615 123.4   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.003409| 0.0036715| 0.0048382| 0.003920| 0.0044115| 0.055108|
|2  |sum+[() | 0.003295| 0.0035990| 0.0049608| 0.004222| 0.0050310| 0.057359|


|   |expr    |       min|        lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 0.9665591| 0.9802533| 1.025338| 1.077041| 1.140428| 1.040847|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080427 164.6    5723390 305.7  5723390 305.7
Vcells 16171239 123.4   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|   median|        uq|      max|
|:--|:----|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |sum  | 0.007959| 0.0080340| 0.0081424| 0.008073| 0.0081095| 0.012500|
|1  |sum2 | 0.011987| 0.0121405| 0.0126145| 0.012239| 0.0123615| 0.046011|


|   |expr |      min|      lq|     mean|   median|       uq|     max|
|:--|:----|--------:|-------:|--------:|--------:|--------:|-------:|
|2  |sum  | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |sum2 | 1.506094| 1.51114| 1.549232| 1.516041| 1.524323| 3.68088|
_Figure: Benchmarking of sum2() and sum() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080552 164.6    5723390 305.7  5723390 305.7
Vcells 16172292 123.4   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.005497| 0.0056895| 0.0060458| 0.0057755| 0.005895| 0.030099|
|2  |sum+[() | 0.006262| 0.0066080| 0.0074249| 0.0067955| 0.006979| 0.040974|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.139167| 1.161438| 1.22811| 1.176608| 1.183885| 1.361308|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080618 164.6    5723390 305.7  5723390 305.7
Vcells 16174300 123.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.009159| 0.0093945| 0.0099681| 0.009473| 0.0096225| 0.055730|
|2  |sum+[() | 0.011306| 0.0118140| 0.0122809| 0.012106| 0.0123190| 0.019725|


|   |expr    |      min|       lq|    mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.234414| 1.257544| 1.23202| 1.277948| 1.280229| 0.3539386|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080681 164.6    5723390 305.7  5723390 305.7
Vcells 16176342 123.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.016459| 0.016690| 0.0174720| 0.016865| 0.0170295| 0.042606|
|2  |sum+[() | 0.021225| 0.022024| 0.0229217| 0.022477| 0.0229660| 0.051088|


|   |expr    |      min|       lq|     mean|  median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|-------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|
|2  |sum+[() | 1.289568| 1.319593| 1.311911| 1.33276| 1.348601| 1.19908|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080679 164.6    5723390 305.7  5723390 305.7
Vcells 16175966 123.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|       lq|      mean|    median|        uq|      max|
|:--|:----|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.077685| 0.077893| 0.0833665| 0.0780185| 0.0782440| 0.250447|
|1  |sum2 | 0.105054| 0.105233| 0.1091405| 0.1053270| 0.1054865| 0.246366|


|   |expr |      min|       lq|     mean|   median|       uq|       max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |sum2 | 1.352307| 1.350994| 1.309165| 1.350026| 1.348174| 0.9837051|
_Figure: Benchmarking of sum2() and sum() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080804 164.6    5723390 305.7  5723390 305.7
Vcells 16182419 123.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.038670| 0.0388440| 0.0397613| 0.0389165| 0.039069| 0.099101|
|2  |sum+[() | 0.054928| 0.0557745| 0.0585947| 0.0569870| 0.057706| 0.099882|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |sum+[() | 1.420429| 1.435859| 1.473662| 1.46434| 1.477028| 1.007881|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080870 164.6    5723390 305.7  5723390 305.7
Vcells 16192468 123.6   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.074466| 0.0746515| 0.0770171| 0.0748595| 0.0764760| 0.119067|
|2  |sum+[() | 0.102433| 0.1056070| 0.1104562| 0.1078395| 0.1093065| 0.191072|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.375567| 1.414667| 1.434178| 1.440559| 1.429291| 1.604744|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080933 164.6    5723390 305.7  5723390 305.7
Vcells 16213606 123.7   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.146434| 0.1479785| 0.1533944| 0.1521760| 0.154570| 0.220522|
|2  |sum+[() | 0.196653| 0.2034340| 0.2094441| 0.2088305| 0.213671| 0.264422|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.342946| 1.374754| 1.365396| 1.372296| 1.382357| 1.199073|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3080931 164.6    5723390 305.7  5723390 305.7
Vcells 16213230 123.7   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|   median|        uq|      max|
|:--|:----|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |sum  | 0.798130| 0.8343495| 0.8479741| 0.848028| 0.8543105| 0.918909|
|1  |sum2 | 1.043682| 1.0612225| 1.0794555| 1.082615| 1.0903230| 1.146105|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.307659| 1.271916| 1.272982| 1.276627| 1.276261| 1.247245|
_Figure: Benchmarking of sum2() and sum() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081056 164.6    5723390 305.7  5723390 305.7
Vcells 16273683 124.2   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.509371| 0.5598865| 0.5945953| 0.5945620| 0.6272115| 0.699298|
|2  |sum+[() | 0.724946| 0.8166950| 1.0964260| 0.8849485| 1.3098295| 7.015955|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 1.423218| 1.45868| 1.843987| 1.488404| 2.088338| 10.03285|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081122 164.6    5723390 305.7  5723390 305.7
Vcells 16373732 125.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.814910| 0.8609115| 0.8936942| 0.8912385| 0.9227855| 1.044218|
|2  |sum+[() | 1.228733| 1.2797225| 1.7503215| 1.4389945| 2.0270940| 7.203524|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.507814| 1.486474| 1.958524| 1.614601| 2.196712| 6.898487|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081185 164.6    5723390 305.7  5723390 305.7
Vcells 16573774 126.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.497763| 1.580045| 1.620057| 1.614112| 1.634708| 2.497266|
|2  |sum+[() | 2.218278| 2.323535| 3.305912| 3.750474| 3.852588| 8.516491|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.481061| 1.47055| 2.040615| 2.323552| 2.356744| 3.410326|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081183 164.6    5723390 305.7  5723390 305.7
Vcells 16573398 126.5   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |       min|        lq|     mean|    median|        uq|      max|
|:--|:----|---------:|---------:|--------:|---------:|---------:|--------:|
|2  |sum  |  8.217628|  8.583901|  8.94995|  8.784591|  9.075253| 10.94660|
|1  |sum2 | 10.524320| 10.832161| 11.22741| 11.114149| 11.415923| 13.54715|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.280701| 1.261916| 1.254466| 1.265187| 1.257918| 1.237567|
_Figure: Benchmarking of sum2() and sum() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081308 164.6    5723390 305.7  5723390 305.7
Vcells 17173851 131.1   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 6.739139|  6.964702|  7.151697|  7.03451|  7.132903| 10.62253|
|2  |sum+[() | 9.220388| 10.414706| 13.452904| 14.50384| 15.127835| 20.24194|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.368185| 1.495356| 1.881079| 2.061813| 2.120852| 1.905566|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081374 164.6    5723390 305.7  5723390 305.7
Vcells 18175253 138.7   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|     mean|    median|       uq|      max|
|:--|:-------|---------:|---------:|--------:|---------:|--------:|--------:|
|1  |sum2    |  8.901781|  9.455058| 10.37116|  9.941918| 10.53021| 19.13891|
|2  |sum+[() | 14.446936| 21.649690| 23.51852| 22.738309| 24.31897| 37.24435|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.622926| 2.289747| 2.267685| 2.287115| 2.309447| 1.946002|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3081437 164.6    5723390 305.7  5723390 305.7
Vcells 20175295 154.0   36050740 275.1 86252176 658.1
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 16.73084| 17.78444| 18.15862| 17.94930| 18.24247|  21.02023|
|2  |sum+[() | 37.35974| 41.71731| 50.72570| 46.94932| 49.62509| 285.74009|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 2.232987| 2.34572| 2.793478| 2.615664| 2.720306| 13.59357|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.8,benchmark.png)




## Appendix

### Session information
```r
R version 3.6.1 Patched (2019-08-27 r77078)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 18.04.3 LTS

Matrix products: default
BLAS:   /home/hb/software/R-devel/R-3-6-branch/lib/R/lib/libRblas.so
LAPACK: /home/hb/software/R-devel/R-3-6-branch/lib/R/lib/libRlapack.so

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[4] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[7] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] network_1.15         assertthat_0.2.1     highr_0.8           
 [7] stats4_3.6.1         blob_1.2.0           robustbase_0.93-5   
[10] pillar_1.4.2         RSQLite_2.1.2        backports_1.1.4     
[13] lattice_0.20-38      glue_1.3.1           digest_0.6.20       
[16] colorspace_1.4-1     sandwich_2.5-1       Matrix_1.2-17       
[19] XML_3.98-1.20        lpSolve_5.6.13.3     pkgconfig_2.0.2     
[22] genefilter_1.66.0    purrr_0.3.2          ergm_3.10.4         
[25] xtable_1.8-4         mvtnorm_1.0-11       scales_1.0.0        
[28] tibble_2.1.3         annotate_1.62.0      IRanges_2.18.2      
[31] TH.data_1.0-10       withr_2.1.2          BiocGenerics_0.30.0 
[34] lazyeval_0.2.2       mime_0.7             survival_2.44-1.1   
[37] magrittr_1.5         crayon_1.3.4         statnet.common_4.3.0
[40] memoise_1.1.0        laeken_0.5.0         R.cache_0.13.0      
[43] MASS_7.3-51.4        R.rsp_0.43.1         tools_3.6.1         
[46] multcomp_1.4-10      S4Vectors_0.22.1     trust_0.1-7         
[49] munsell_0.5.0        AnnotationDbi_1.46.1 compiler_3.6.1      
[52] rlang_0.4.0          grid_3.6.1           RCurl_1.95-4.12     
[55] cwhmisc_6.6          rappdirs_0.3.1       labeling_0.3        
[58] bitops_1.0-6         base64enc_0.1-3      boot_1.3-23         
[61] gtable_0.3.0         codetools_0.2-16     DBI_1.0.0           
[64] markdown_1.1         R6_2.4.0             zoo_1.8-6           
[67] dplyr_0.8.3          bit_1.1-14           zeallot_0.1.0       
[70] parallel_3.6.1       Rcpp_1.0.2           vctrs_0.2.0         
[73] DEoptimR_1.0-8       tidyselect_0.2.5     xfun_0.9            
[76] coda_0.19-3         
```
Total processing time was 1.16 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('sum2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 18:52:42 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



