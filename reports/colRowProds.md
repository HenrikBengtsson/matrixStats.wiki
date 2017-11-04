





[matrixStats]: Benchmark report

---------------------------------------



# colProds() and rowProds() benchmarks

This report benchmark the performance of colProds() and rowProds() against alternative methods.

## Alternative methods

* colProds()/rowProds() using method="expSumLog"
* apply() + prod()
* apply() + product()


## Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         x <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     dim(x) <- c(nrow, ncol)
+     x
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = "double")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.011502| 0.0122835| 0.0127376| 0.0127185| 0.0130745| 0.015245|
|2  |colProds w/ expSumLog | 0.019107| 0.0202205| 0.0229789| 0.0206890| 0.0215875| 0.203214|
|3  |apply+prod            | 0.024454| 0.0256495| 0.0274596| 0.0264115| 0.0271320| 0.084458|
|4  |apply+product         | 0.032808| 0.0345240| 0.0370053| 0.0355995| 0.0366810| 0.120888|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colProds w/ expSumLog | 1.661189| 1.646151| 1.804026| 1.626686| 1.651115| 13.329879|
|3  |apply+prod            | 2.126065| 2.088126| 2.155792| 2.076621| 2.075185|  5.540046|
|4  |apply+product         | 2.852374| 2.810600| 2.905207| 2.799033| 2.805537|  7.929682|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.011142| 0.0119885| 0.0147890| 0.0124670| 0.0129125| 0.232202|
|2  |rowProds w/ expSumLog | 0.018689| 0.0197170| 0.0208256| 0.0206540| 0.0216100| 0.027474|
|3  |apply+prod            | 0.024220| 0.0257280| 0.0265767| 0.0263885| 0.0272245| 0.034754|
|4  |apply+product         | 0.033239| 0.0344950| 0.0365360| 0.0352425| 0.0365800| 0.089967|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowProds w/ expSumLog | 1.677347| 1.644659| 1.408187| 1.656694| 1.673572| 0.1183194|
|3  |apply+prod            | 2.173757| 2.146057| 1.797064| 2.116668| 2.108383| 0.1496714|
|4  |apply+product         | 2.983217| 2.877341| 2.470493| 2.826863| 2.832914| 0.3874514|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x10,benchmark.png)
![](figures/rowProds w/ direct,10x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowProds w/ direct | 11.142| 11.9885| 14.78897| 12.4670| 12.9125| 232.202|
|1  |colProds w/ direct | 11.502| 12.2835| 12.73759| 12.7185| 13.0745|  15.245|


|   |expr               |     min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.03231| 1.024607| 0.8612899| 1.020173| 1.012546| 0.065654|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.126283| 0.1352465| 0.1475945| 0.1434575| 0.1617000| 0.184806|
|3  |apply+prod            | 0.173872| 0.1886020| 0.2549364| 0.2050495| 0.2195925| 5.055047|
|2  |colProds w/ expSumLog | 0.414955| 0.4582115| 0.4899435| 0.4957510| 0.5133230| 0.639078|
|4  |apply+product         | 0.470268| 0.5029085| 0.5935564| 0.5416445| 0.5789155| 5.416139|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.376844| 1.394506| 1.727275| 1.429340| 1.358024| 27.353262|
|2  |colProds w/ expSumLog | 3.285913| 3.387973| 3.319524| 3.455734| 3.174539|  3.458102|
|4  |apply+product         | 3.723922| 3.718459| 4.021534| 3.775644| 3.580182| 29.307160|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.115122| 0.1267410| 0.1396427| 0.1416650| 0.1496725| 0.185481|
|3  |apply+prod            | 0.172791| 0.1884715| 0.2560019| 0.2105240| 0.2232850| 5.133056|
|2  |rowProds w/ expSumLog | 0.408052| 0.4364815| 0.4751150| 0.4701320| 0.5031515| 0.658496|
|4  |apply+product         | 0.471594| 0.5076030| 0.5965634| 0.5526005| 0.5792515| 5.491749|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.500938| 1.487060| 1.833264| 1.486069| 1.491824| 27.674295|
|2  |rowProds w/ expSumLog | 3.544518| 3.443886| 3.402362| 3.318618| 3.361683|  3.550207|
|4  |apply+product         | 4.096472| 4.005042| 4.272069| 3.900755| 3.870126| 29.608148|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x100,benchmark.png)
![](figures/rowProds w/ direct,100x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowProds w/ direct | 115.122| 126.7410| 139.6427| 141.6650| 149.6725| 185.481|
|1  |colProds w/ direct | 126.283| 135.2465| 147.5945| 143.4575| 161.7000| 184.806|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.096949| 1.067109| 1.056944| 1.012653| 1.080359| 0.9963608|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colProds w/ direct    | 0.065691| 0.0716635| 0.1020725| 0.0753630| 0.0803975| 2.648194|
|3  |apply+prod            | 0.105366| 0.1142515| 0.1209002| 0.1183955| 0.1267380| 0.160260|
|2  |colProds w/ expSumLog | 0.313701| 0.3394225| 0.3634677| 0.3613380| 0.3826035| 0.429608|
|4  |apply+product         | 0.352139| 0.3771410| 0.4256424| 0.3927050| 0.4279895| 2.829193|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.603964| 1.594277| 1.184455| 1.571003| 1.576392| 0.0605167|
|2  |colProds w/ expSumLog | 4.775403| 4.736337| 3.560879| 4.794634| 4.758898| 0.1622268|
|4  |apply+product         | 5.360537| 5.262665| 4.170003| 5.210846| 5.323418| 1.0683481|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.052761| 0.0596610| 0.0650802| 0.0649790| 0.0682345| 0.103449|
|3  |apply+prod            | 0.102454| 0.1141995| 0.1251755| 0.1233135| 0.1332735| 0.190064|
|2  |rowProds w/ expSumLog | 0.301938| 0.3219615| 0.3794902| 0.3584155| 0.3712290| 2.807349|
|4  |apply+product         | 0.350303| 0.3851805| 0.4375463| 0.4234685| 0.4353700| 3.115307|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.941851| 1.914140| 1.923404| 1.897744| 1.953169|  1.837273|
|2  |rowProds w/ expSumLog | 5.722750| 5.396515| 5.831116| 5.515867| 5.440488| 27.137517|
|4  |apply+product         | 6.639431| 6.456152| 6.723186| 6.517005| 6.380497| 30.114424|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x10 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x10,benchmark.png)
![](figures/rowProds w/ direct,1000x10,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean| median|      uq|      max|
|:--|:------------------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowProds w/ direct | 52.761| 59.6610|  65.0802| 64.979| 68.2345|  103.449|
|1  |colProds w/ direct | 65.691| 71.6635| 102.0725| 75.363| 80.3975| 2648.194|


|   |expr               |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|1  |colProds w/ direct | 1.245067| 1.201178| 1.56841| 1.159806| 1.178253| 25.59903|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|     mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colProds w/ direct    | 0.782475| 0.8662445| 0.923348| 0.903488| 0.9720215| 1.497978|
|3  |apply+prod            | 0.969560| 1.0449460| 1.119551| 1.086417| 1.1400490| 3.395123|
|2  |colProds w/ expSumLog | 1.450679| 1.6056450| 1.710980| 1.688534| 1.7710535| 3.503429|
|4  |apply+product         | 1.688304| 1.8580260| 2.013936| 1.955274| 2.0257145| 4.496552|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.239094| 1.206295| 1.212491| 1.202470| 1.172864| 2.266471|
|2  |colProds w/ expSumLog | 1.853962| 1.853570| 1.853018| 1.868906| 1.822031| 2.338772|
|4  |apply+product         | 2.157646| 2.144921| 2.181124| 2.164139| 2.084022| 3.001748|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.767820| 0.8418505| 0.9082135| 0.877509| 0.9159715| 3.432851|
|3  |apply+prod            | 0.950729| 1.0594210| 1.1598921| 1.091439| 1.1309540| 3.352763|
|2  |rowProds w/ expSumLog | 1.483504| 1.6244355| 1.7174999| 1.677456| 1.7296480| 3.894768|
|4  |apply+product         | 1.716196| 1.7951485| 1.9147941| 1.931394| 1.9859710| 2.412625|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |apply+prod            | 1.238219| 1.258443| 1.277114| 1.243792| 1.234704| 0.9766701|
|2  |rowProds w/ expSumLog | 1.932099| 1.929601| 1.891075| 1.911612| 1.888321| 1.1345578|
|4  |apply+product         | 2.235154| 2.132384| 2.108308| 2.200996| 2.168158| 0.7028050|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 10x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,10x1000,benchmark.png)
![](figures/rowProds w/ direct,10x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowProds w/ direct | 767.820| 841.8505| 908.2135| 877.509| 915.9715| 3432.851|
|1  |colProds w/ direct | 782.475| 866.2445| 923.3480| 903.488| 972.0215| 1497.978|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colProds w/ direct | 1.019087| 1.028977| 1.016664| 1.029605| 1.061192| 0.4363656|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.243553| 1.407421| 2.177964| 1.504216| 1.640443|  6.583370|
|3  |apply+prod            | 1.670248| 1.792604| 2.108277| 1.902000| 2.067449|  6.868367|
|2  |colProds w/ expSumLog | 4.140984| 4.558600| 5.298165| 4.917973| 5.140428|  9.796237|
|4  |apply+product         | 4.582812| 5.037426| 5.765465| 5.388962| 5.692383| 10.483233|


|   |expr                  |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.343126| 1.273680| 0.9680035| 1.264446| 1.260299| 1.043290|
|2  |colProds w/ expSumLog | 3.329962| 3.238974| 2.4326231| 3.269459| 3.133561| 1.488028|
|4  |apply+product         | 3.685257| 3.579189| 2.6471810| 3.582572| 3.470028| 1.592381|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowProds w/ direct    | 1.266274| 1.411685| 1.756900| 1.512798| 1.610039|   7.277054|
|3  |apply+prod            | 1.743755| 1.951718| 2.835161| 2.165612| 2.327513|   7.237736|
|2  |rowProds w/ expSumLog | 4.194451| 4.697400| 6.579943| 4.982046| 5.197664| 145.005480|
|4  |apply+product         | 4.834140| 5.464842| 6.260962| 5.730798| 5.916888|  14.593573|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.377076| 1.382545| 1.613729| 1.431527| 1.445625|  0.994597|
|2  |rowProds w/ expSumLog | 3.312435| 3.327513| 3.745200| 3.293265| 3.228285| 19.926399|
|4  |apply+product         | 3.817610| 3.871148| 3.563641| 3.788210| 3.674997|  2.005423|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 100x1000 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,100x1000,benchmark.png)
![](figures/rowProds w/ direct,100x1000,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 1.243553| 1.407421| 2.177964| 1.504216| 1.640443| 6.583370|
|2  |rowProds w/ direct | 1.266274| 1.411685| 1.756900| 1.512798| 1.610039| 7.277054|


|   |expr               |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colProds w/ direct | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowProds w/ direct | 1.018271| 1.00303| 0.806671| 1.005706| 0.981466| 1.105369|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> colStats <- microbenchmark(`colProds w/ direct` = colProds(X, method = "direct", na.rm = FALSE), 
+     `colProds w/ expSumLog` = colProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 2L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 2L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
> X <- t(X)
> rowStats <- microbenchmark(`rowProds w/ direct` = rowProds(X, method = "direct", na.rm = FALSE), 
+     `rowProds w/ expSumLog` = rowProds(X, method = "expSumLog", na.rm = FALSE), `apply+prod` = apply(X, 
+         MARGIN = 1L, FUN = prod, na.rm = FALSE), `apply+product` = apply(X, MARGIN = 1L, FUN = product, 
+         na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |colProds w/ direct    | 0.623319| 0.6617100| 0.7809916| 0.7088915| 0.7449625|   3.225709|
|3  |apply+prod            | 0.901930| 0.9639955| 2.7246805| 1.0229205| 1.1240010| 138.843748|
|2  |colProds w/ expSumLog | 3.105010| 3.3136395| 3.6050095| 3.3927625| 3.5259380|   6.334613|
|4  |apply+product         | 3.439923| 3.5913160| 4.1260527| 3.7042300| 4.1148535|   6.728765|


|   |expr                  |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |apply+prod            | 1.446980| 1.456825| 3.488745| 1.442986| 1.508802| 43.042862|
|2  |colProds w/ expSumLog | 4.981414| 5.007691| 4.615939| 4.786011| 4.733041|  1.963789|
|4  |apply+product         | 5.518720| 5.427326| 5.283095| 5.225384| 5.523571|  2.085980|
_Table: Benchmarking of rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                  |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowProds w/ direct    | 0.542231| 0.599052| 0.8167647| 0.6444195| 0.6912145| 3.200423|
|3  |apply+prod            | 0.932103| 1.034139| 1.3089922| 1.0923305| 1.1651040| 3.758751|
|2  |rowProds w/ expSumLog | 3.060571| 3.243961| 3.5565550| 3.3777455| 3.5160140| 6.740078|
|4  |apply+product         | 3.450435| 3.700431| 4.2749136| 3.8849260| 4.1985770| 6.760718|


|   |expr                  |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowProds w/ direct    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |apply+prod            | 1.719015| 1.726293| 1.602655| 1.695061| 1.685590| 1.174454|
|2  |rowProds w/ expSumLog | 5.644404| 5.415158| 4.354442| 5.241532| 5.086719| 2.105996|
|4  |apply+product         | 6.363404| 6.177145| 5.233960| 6.028567| 6.074203| 2.112445|
_Figure: Benchmarking of colProds w/ direct(), colProds w/ expSumLog(), apply+prod() and apply+product() on 1000x100 data  as well as rowProds w/ direct(), rowProds w/ expSumLog(), apply+prod() and apply+product() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colProds w/ direct,1000x100,benchmark.png)
![](figures/rowProds w/ direct,1000x100,benchmark.png)
_Table: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 542.231| 599.052| 816.7647| 644.4195| 691.2145| 3200.423|
|1  |colProds w/ direct | 623.319| 661.710| 780.9916| 708.8915| 744.9625| 3225.709|


|   |expr               |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |rowProds w/ direct | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colProds w/ direct | 1.149545| 1.104595| 0.9562015| 1.100047| 1.077759| 1.007901|
_Figure: Benchmarking of colProds w/ direct() and rowProds w/ direct() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colProds w/ direct_vs_rowProds w/ direct,1000x100,benchmark.png)



## Appendix

### Session information
```r
R version 3.4.2 (2017-09-28)
Platform: x86_64-pc-linux-gnu (64-bit)
Running under: Ubuntu 16.04.3 LTS

Matrix products: default
BLAS: /usr/lib/atlas-base/atlas/libblas.so.3.0
LAPACK: /usr/lib/atlas-base/atlas/liblapack.so.3.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C               LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8    LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C             LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-2.1  matrixStats_0.52.2-9000 ggplot2_2.2.1           knitr_1.17             
[5] R.devices_2.15.1-9000   R.utils_2.6.0           R.oo_1.21.0             R.methodsS3_1.7.1      

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.13        compiler_3.4.2      plyr_1.8.4          highr_0.6.1         base64enc_0.1-4    
 [6] tools_3.4.2         digest_0.6.12       tibble_1.3.4        gtable_0.2.0        R.cache_0.12.0     
[11] lattice_0.20-35     rlang_0.1.2         Matrix_1.2-11       parallel_3.4.2      mvtnorm_1.0-6      
[16] R.rsp_0.41.0-9000   grid_3.4.2          prompt_1.0.0        Biobase_2.36.2      survival_2.41-3    
[21] multcomp_1.4-7      TH.data_1.0-8       BiocGenerics_0.22.1 scales_0.5.0        clisymbols_1.2.0   
[26] codetools_0.2-15    splines_3.4.2       MASS_7.3-47         mime_0.5.1          memuse_3.0-1       
[31] colorspace_1.3-2    labeling_0.3        sandwich_2.4-0      lazyeval_0.2.1      munsell_0.4.3      
[36] markdown_0.8.1      crayon_1.3.4        Cairo_1.5-9         zoo_1.8-0          
```
Total processing time was 15.28 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colProds')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:15:26 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



