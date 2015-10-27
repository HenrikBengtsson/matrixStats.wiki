





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMedians() and rowWeightedMedians() benchmarks

This report benchmark the performance of colWeightedMedians() and rowWeightedMedians() against alternative methods.

## Alternative methods

* apply() + weightedMedian()


## Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685313 90.1    2637877 140.9  2637877 140.9
Vcells 1707021 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685088 90.0    2637877 140.9  2637877 140.9
Vcells 1706054 13.1    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.262929| 0.2660265| 0.2726861| 0.2675595| 0.2704435| 0.691898|
|1  |colWeightedMedians   | 0.292670| 0.2956705| 0.3003969| 0.2971790| 0.2998000| 0.553667|


|   |expr                 |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colWeightedMedians   | 1.113114| 1.111433| 1.101621| 1.110702| 1.10855| 0.8002148|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 0.264047| 0.2663895| 0.2701344| 0.267822| 0.270802| 0.409374|
|1  |rowWeightedMedians   | 0.291751| 0.2962540| 0.3012539| 0.297553| 0.300065| 0.610272|


|   |expr                 |      min|       lq|   mean|  median|      uq|      max|
|:--|:--------------------|--------:|--------:|------:|-------:|-------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000| 1.00000| 1.00000| 1.000000|
|1  |rowWeightedMedians   | 1.104921| 1.112108| 1.1152| 1.11101| 1.10806| 1.490744|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x10,benchmark.png)
![](figures/rowWeightedMedians,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |     min|       lq|     mean|  median|      uq|     max|
|:------------------|-------:|--------:|--------:|-------:|-------:|-------:|
|colWeightedMedians | 292.670| 295.6705| 300.3969| 297.179| 299.800| 553.667|
|rowWeightedMedians | 291.751| 296.2540| 301.2539| 297.553| 300.065| 610.272|


|expr               |       min|       lq|     mean|   median|       uq|      max|
|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowWeightedMedians | 0.9968599| 1.001974| 1.002853| 1.001259| 1.000884| 1.102237|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685360 90.1    2637877 140.9  2637877 140.9
Vcells 1707500 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685354 90.1    2637877 140.9  2637877 140.9
Vcells 1717543 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 3.836505| 3.868329| 4.088689| 3.882597| 3.895120| 10.66509|
|1  |colWeightedMedians   | 4.038510| 4.073131| 4.092300| 4.088426| 4.104681|  4.28004|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colWeightedMedians   | 1.052653| 1.052944| 1.000883| 1.053013| 1.053801| 0.4013132|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 3.848636| 3.874890| 4.092818| 3.884828| 3.898617| 10.627755|
|1  |rowWeightedMedians   | 4.046913| 4.078539| 4.094999| 4.091824| 4.105142|  4.358006|


|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowWeightedMedians   | 1.051519| 1.052556| 1.000533| 1.053283| 1.052974| 0.4100589|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x100,benchmark.png)
![](figures/rowWeightedMedians,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|      max|
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 4.038510| 4.073131| 4.092300| 4.088426| 4.104681| 4.280040|
|rowWeightedMedians | 4.046913| 4.078539| 4.094999| 4.091824| 4.105142| 4.358006|


|expr               |      min|       lq|    mean|   median|       uq|      max|
|:------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colWeightedMedians | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowWeightedMedians | 1.002081| 1.001328| 1.00066| 1.000831| 1.000112| 1.018216|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685393 90.1    2637877 140.9  2637877 140.9
Vcells 1708629 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685387 90.1    2637877 140.9  2637877 140.9
Vcells 1718672 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 2.365387| 2.380828| 2.489013| 2.393797| 2.409327| 7.066310|
|1  |colWeightedMedians   | 2.457830| 2.471076| 2.535319| 2.481639| 2.503686| 7.165582|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.039082| 1.037906| 1.018604| 1.036696| 1.039164| 1.014049|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 2.367036| 2.382439| 2.450062| 2.397836| 2.418388| 7.078497|
|1  |rowWeightedMedians   | 2.461370| 2.476058| 2.588850| 2.484977| 2.511664| 7.208728|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.039853| 1.039295| 1.056647| 1.036341| 1.038569| 1.018398|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x10,benchmark.png)
![](figures/rowWeightedMedians,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |     min|       lq|     mean|   median|       uq|      max|
|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 2.45783| 2.471076| 2.535319| 2.481639| 2.503686| 7.165582|
|rowWeightedMedians | 2.46137| 2.476058| 2.588850| 2.484977| 2.511664| 7.208728|


|expr               |     min|       lq|     mean|   median|       uq|      max|
|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowWeightedMedians | 1.00144| 1.002016| 1.021114| 1.001345| 1.003186| 1.006021|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685434 90.1    2637877 140.9  2637877 140.9
Vcells 1708360 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685422 90.1    2637877 140.9  2637877 140.9
Vcells 1718393 13.2    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 21.17153| 21.41556| 21.94643| 21.51429| 21.64450| 26.34097|
|1  |colWeightedMedians   | 23.10693| 23.30682| 23.95119| 23.41055| 23.61945| 37.68881|


|   |expr                 |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.091415| 1.088312| 1.091348| 1.08814| 1.091245| 1.430806|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 21.17690| 21.42599| 21.91165| 21.51314| 21.67914|  26.49623|
|1  |rowWeightedMedians   | 23.03842| 23.31232| 26.73378| 23.42320| 23.66856| 311.49715|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowWeightedMedians   | 1.087904| 1.088039| 1.220071| 1.088785| 1.091766| 11.75628|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x1000,benchmark.png)
![](figures/rowWeightedMedians,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|       max|
|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colWeightedMedians | 23.10693| 23.30682| 23.95119| 23.41055| 23.61945|  37.68881|
|rowWeightedMedians | 23.03842| 23.31232| 26.73378| 23.42320| 23.66856| 311.49715|


|expr               |       min|       lq|     mean|  median|       uq|      max|
|:------------------|---------:|--------:|--------:|-------:|--------:|--------:|
|colWeightedMedians | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowWeightedMedians | 0.9970352| 1.000236| 1.116178| 1.00054| 1.002079| 8.264976|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685464 90.1    2637877 140.9  2637877 140.9
Vcells 1708846 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685458 90.1    2637877 140.9  2637877 140.9
Vcells 1808889 13.9    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 38.16875| 38.38798| 40.36923| 38.62533| 44.55810| 45.87462|
|1  |colWeightedMedians   | 40.04128| 40.28220| 41.41913| 40.44735| 40.84153| 47.81280|


|   |expr                 |      min|       lq|     mean|   median|        uq|     max|
|:--|:--------------------|--------:|--------:|--------:|--------:|---------:|-------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|
|1  |colWeightedMedians   | 1.049059| 1.049344| 1.026007| 1.047172| 0.9165905| 1.04225|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |apply+weigthedMedian | 39.44644| 39.66635| 44.05287| 39.96955| 40.7231| 322.6844|
|1  |rowWeightedMedians   | 41.36129| 41.61121| 43.52618| 41.85113| 45.3830|  49.4896|


|   |expr                 |      min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|-------:|---------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowWeightedMedians   | 1.048543| 1.04903| 0.9880443| 1.047075| 1.114429| 0.1533684|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x1000,benchmark.png)
![](figures/rowWeightedMedians,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|     max|
|:------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colWeightedMedians | 40.04128| 40.28220| 41.41913| 40.44735| 40.84153| 47.8128|
|rowWeightedMedians | 41.36129| 41.61121| 43.52618| 41.85113| 45.38300| 49.4896|


|expr               |      min|       lq|     mean|   median|       uq|     max|
|:------------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowWeightedMedians | 1.032966| 1.032993| 1.050871| 1.034706| 1.111198| 1.03507|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685501 90.1    2637877 140.9  2637877 140.9
Vcells 1710294 13.1    3344261  25.6 46816319 357.2
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685495 90.1    2637877 140.9  2637877 140.9
Vcells 1810337 13.9    3344261  25.6 46816319 357.2
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, 
+     w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1, FUN = weightedMedian, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 23.45084| 23.53243| 24.56378| 23.57469| 23.76378|  28.53178|
|1  |colWeightedMedians   | 23.66718| 23.80789| 27.58370| 23.85949| 23.94571| 304.74072|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colWeightedMedians   | 1.009225| 1.011705| 1.122942| 1.012081| 1.007656| 10.68075|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 23.82717| 23.90907| 25.01770| 23.96038| 24.17604|  28.98706|
|1  |rowWeightedMedians   | 24.14759| 24.23033| 28.10108| 24.33761| 24.64999| 305.92253|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowWeightedMedians   | 1.013448| 1.013437| 1.123248| 1.015744| 1.019604| 10.55376|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x100,benchmark.png)
![](figures/rowWeightedMedians,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |      min|       lq|     mean|   median|       uq|      max|
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 23.66718| 23.80789| 27.58370| 23.85949| 23.94571| 304.7407|
|rowWeightedMedians | 24.14759| 24.23033| 28.10108| 24.33761| 24.64999| 305.9225|


|expr               |      min|       lq|     mean|   median|       uq|      max|
|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowWeightedMedians | 1.020299| 1.017744| 1.018757| 1.020039| 1.029412| 1.003878|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.2.2 Patched (2015-10-26 r69575)
Platform: x86_64-pc-linux-gnu (64-bit)

locale:
[1] C

attached base packages:
[1] methods   stats     graphics  grDevices utils     datasets  base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.15.0  
[4] ggplot2_1.0.1        knitr_1.11           R.devices_2.13.1    
[7] R.utils_2.1.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.1          plyr_1.8.3           highr_0.5.1         
 [4] base64enc_0.1-3      tools_3.2.2          digest_0.6.8        
 [7] annotate_1.48.0      RSQLite_1.0.0        gtable_0.1.2        
[10] R.cache_0.11.0       DBI_0.3.1            parallel_3.2.2      
[13] proto_0.3-10         R.rsp_0.20.0         genefilter_1.52.0   
[16] stringr_1.0.0        S4Vectors_0.8.0      IRanges_2.4.1       
[19] stats4_3.2.2         grid_3.2.2           Biobase_2.30.0      
[22] AnnotationDbi_1.32.0 survival_2.38-3      XML_3.98-1.3        
[25] reshape2_1.4.1       magrittr_1.5         splines_3.2.2       
[28] scales_0.3.0         MASS_7.3-44          BiocGenerics_0.16.0 
[31] mime_0.4             colorspace_1.2-6     xtable_1.7-4        
[34] labeling_0.3         stringi_1.0-1        munsell_0.4.2       
```
Total processing time was 53.86 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colWeightedMedians')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:59:28 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



