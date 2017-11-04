





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks

This report benchmark the performance of colOrderStats() and rowOrderStats() against alternative methods.

## Alternative methods

* apply() + quantile(..., type = 3L)
* Biobase::rowQ()


## Data type "integer"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772833 94.7    2637877 140.9  2637877 140.9
Vcells 3423059 26.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772069 94.7    2637877 140.9  2637877 140.9
Vcells 3421808 26.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.002483| 0.0035265| 0.0072420| 0.0061670| 0.0072895| 0.102742|
|3  |rowQ(t(X))     | 0.018957| 0.0251810| 0.0366443| 0.0322805| 0.0368875| 0.169539|
|2  |apply+quantile | 0.800024| 0.8515305| 0.9683652| 0.9062740| 0.9542045| 3.587365|


|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |rowQ(t(X))     |   7.634716|   7.140508|   5.059985|   5.234393|   5.060361|  1.650143|
|2  |apply+quantile | 322.200564| 241.466185| 133.715709| 146.955408| 130.901228| 34.916246|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 0.002562| 0.0040895| 0.0087007| 0.007013| 0.0085480| 0.105696|
|3  |rowQ           | 0.013414| 0.0184525| 0.0282213| 0.026058| 0.0301315| 0.073374|
|2  |apply+quantile | 0.835838| 0.8968125| 1.0624888| 0.925086| 0.9719715| 3.650068|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.0000000|
|3  |rowQ           |   5.235753|   4.512165|   3.243559|   3.715671|   3.524977|  0.6941985|
|2  |apply+quantile | 326.244340| 219.296369| 122.114900| 131.910167| 113.707475| 34.5336437|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|     max|
|:--|:-------------|-----:|------:|-------:|------:|------:|-------:|
|1  |colOrderStats | 2.483| 3.5265| 7.24197|  6.167| 7.2895| 102.742|
|2  |rowOrderStats | 2.562| 4.0895| 8.70073|  7.013| 8.5480| 105.696|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.031816| 1.159648| 1.201431| 1.137182| 1.172646| 1.028752|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1770660 94.6    2637877 140.9  2637877 140.9
Vcells 3038498 23.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1770653 94.6    2637877 140.9  2637877 140.9
Vcells 3043604 23.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats  | 0.116666| 0.1318555| 0.1409491| 0.140065| 0.148205|  0.209042|
|3  |rowQ(t(X))     | 0.245267| 0.2718450| 0.3075436| 0.300797| 0.326754|  0.480579|
|2  |apply+quantile | 7.593557| 8.0123365| 8.8230803| 8.351082| 8.851347| 13.952139|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.102301|  2.061689|  2.181949|  2.147553|  2.204743|  2.298959|
|2  |apply+quantile | 65.088003| 60.766039| 62.597644| 59.622904| 59.723670| 66.743233|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 0.118890| 0.1338670| 0.1399284| 0.138578| 0.146550|  0.180585|
|3  |rowQ           | 0.233891| 0.2506905| 0.2759593| 0.275133| 0.291172|  0.397914|
|2  |apply+quantile | 7.613994| 8.0081045| 8.9214477| 8.314846| 9.193983| 13.567910|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.967289|  1.872683|  1.972147|  1.985402|  1.986844|  2.203472|
|2  |apply+quantile | 64.042342| 59.821349| 63.757238| 60.001198| 62.736155| 75.133095|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowOrderStats | 118.890| 133.8670| 139.9284| 138.578| 146.550| 180.585|
|1  |colOrderStats | 116.666| 131.8555| 140.9491| 140.065| 148.205| 209.042|


|   |expr          |       min|        lq|     mean|  median|       uq|      max|
|:--|:-------------|---------:|---------:|--------:|-------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9812936| 0.9849739| 1.007294| 1.01073| 1.011293| 1.157582|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772061 94.7    2637877 140.9  2637877 140.9
Vcells 3042648 23.3    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772054 94.7    2637877 140.9  2637877 140.9
Vcells 3047754 23.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.108139| 0.1177295| 0.1263952| 0.1251320| 0.1341390| 0.180338|
|3  |rowQ(t(X))     | 0.229452| 0.2553655| 0.3066950| 0.2749435| 0.2986925| 3.059276|
|2  |apply+quantile | 1.111790| 1.1998280| 1.3192515| 1.2655480| 1.3872985| 4.277503|


|   |expr           |       min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     |  2.121825|  2.169087|  2.426476|  2.197228|  2.226739| 16.96412|
|2  |apply+quantile | 10.281120| 10.191396| 10.437509| 10.113704| 10.342246| 23.71937|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.110525| 0.1235170| 0.1325516| 0.1325555| 0.139870| 0.177393|
|3  |rowQ           | 0.223168| 0.2444655| 0.2912494| 0.2608020| 0.278815| 3.045748|
|2  |apply+quantile | 1.163720| 1.2455695| 1.3528857| 1.3109775| 1.379840| 4.280212|


|   |expr           |       min|        lq|      mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ           |  2.019163|  1.979205|  2.197253| 1.967493| 1.993387| 17.16949|
|2  |apply+quantile | 10.529021| 10.084195| 10.206482| 9.890027| 9.865157| 24.12842|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colOrderStats | 108.139| 117.7295| 126.3952| 125.1320| 134.139| 180.338|
|2  |rowOrderStats | 110.525| 123.5170| 132.5516| 132.5555| 139.870| 177.393|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.022064| 1.049159| 1.048707| 1.059325| 1.042724| 0.9836696|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772162 94.7    2637877 140.9  2637877 140.9
Vcells 3043392 23.3    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772155 94.7    2637877 140.9  2637877 140.9
Vcells 3048498 23.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|          uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|-----------:|----------:|
|1  |colOrderStats  |  0.111648|  0.1331200|  0.1436958|  0.1436715|   0.1551590|   0.162942|
|3  |rowQ(t(X))     |  0.249210|  0.2974195|  0.3157942|  0.3086685|   0.3410315|   0.424283|
|2  |apply+quantile | 79.334186| 87.4270275| 96.4674316| 95.7305895| 103.0753595| 233.842067|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.00000|
|3  |rowQ(t(X))     |   2.232105|   2.234221|   2.197658|   2.148432|   2.197949|    2.60389|
|2  |apply+quantile | 710.574180| 656.753512| 671.330906| 666.315793| 664.320855| 1435.12457|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |  0.112113|  0.1317385|  0.1406159|  0.1397485|  0.1502805|   0.186704|
|3  |rowQ           |  0.229056|  0.2604705|  0.2795421|  0.2800420|  0.2987320|   0.341443|
|2  |apply+quantile | 78.854130| 83.7147550| 93.4145317| 91.6847540| 99.9531530| 236.555316|


|   |expr           |        min|         lq|       mean|   median|         uq|         max|
|:--|:--------------|----------:|----------:|----------:|--------:|----------:|-----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.0000|   1.000000|    1.000000|
|3  |rowQ           |   2.043081|   1.977178|   1.987984|   2.0039|   1.987829|    1.828793|
|2  |apply+quantile | 703.345107| 635.461577| 664.324292| 656.0697| 665.110597| 1267.007220|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 112.113| 131.7385| 140.6159| 139.7485| 150.2805| 186.704|
|1  |colOrderStats | 111.648| 133.1200| 143.6958| 143.6715| 155.1590| 162.942|


|   |expr          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9958524| 1.010487| 1.021903| 1.028072| 1.032463| 0.872729|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772279 94.7    2637877 140.9  2637877 140.9
Vcells 3043908 23.3    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772272 94.7    2637877 140.9  2637877 140.9
Vcells 3094014 23.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|         uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|----------:|----------:|
|1  |colOrderStats  |  1.154708|  1.264009|  1.333965|  1.329378|   1.419168|   1.574301|
|3  |rowQ(t(X))     |  2.299299|  2.495752|  2.681445|  2.669936|   2.821584|   3.360148|
|2  |apply+quantile | 83.804218| 89.159396| 96.970433| 94.663380| 101.211984| 239.462211|


|   |expr           |       min|        lq|      mean|   median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|--------:|---------:|----------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|3  |rowQ(t(X))     |  1.991238|  1.974473|  2.010132|  2.00841|  1.988196|   2.134375|
|2  |apply+quantile | 72.576113| 70.536994| 72.693394| 71.20878| 71.317831| 152.107006|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|         uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|----------:|----------:|
|1  |rowOrderStats  |  1.173616|  1.242151|  1.314717|  1.308276|   1.387706|   1.502904|
|3  |rowQ           |  2.208921|  2.299168|  2.484491|  2.409487|   2.582466|   6.068017|
|2  |apply+quantile | 83.760761| 90.084411| 96.719482| 95.875036| 100.536478| 238.056834|


|   |expr           |      min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ           |  1.88215|  1.850957|  1.889754|  1.841727|  1.860961|   4.037528|
|2  |apply+quantile | 71.36982| 72.522914| 73.566793| 73.283494| 72.447993| 158.397898|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.173616| 1.242151| 1.314717| 1.308276| 1.387706| 1.502904|
|1  |colOrderStats | 1.154708| 1.264009| 1.333965| 1.329378| 1.419168| 1.574301|


|   |expr          |       min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9838891| 1.017597| 1.014641| 1.01613| 1.022672| 1.047506|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772382 94.7    2637877 140.9  2637877 140.9
Vcells 3044498 23.3    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772375 94.7    2637877 140.9  2637877 140.9
Vcells 3094604 23.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  1.072313|  1.116986|  1.182334|  1.163375|  1.225389|   1.532931|
|3  |rowQ(t(X))     |  2.263594|  2.429173|  4.508953|  2.560291|  3.147576| 144.117263|
|2  |apply+quantile | 10.634901| 11.101239| 12.155814| 11.606406| 12.768820|  16.700392|


|   |expr           |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000|  1.000000| 1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     | 2.110945| 2.174757|  3.813604| 2.200744|  2.568633| 94.01419|
|2  |apply+quantile | 9.917721| 9.938566| 10.281203| 9.976496| 10.420213| 10.89442|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.113496|  1.150929|  1.212842|  1.196445|  1.241629|  1.594919|
|3  |rowQ           |  2.124703|  2.243930|  2.817334|  2.331368|  2.483454|  6.970964|
|2  |apply+quantile | 10.658325| 11.137724| 12.072162| 11.547130| 12.360706| 15.752139|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|3  |rowQ           | 1.908137| 1.949668| 2.322919| 1.94858| 2.000157| 4.370732|
|2  |apply+quantile | 9.571947| 9.677156| 9.953613| 9.65120| 9.955229| 9.876451|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.072313| 1.116986| 1.182334| 1.163375| 1.225389| 1.532931|
|2  |rowOrderStats | 1.113496| 1.150929| 1.212842| 1.196445| 1.241629| 1.594919|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.038406| 1.030388| 1.025804| 1.028426| 1.013253| 1.040438|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x100,benchmark.png)



## Data type "double"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772499 94.7    2637877 140.9  2637877 140.9
Vcells 3160326 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772483 94.7    2637877 140.9  2637877 140.9
Vcells 3160517 24.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.003087| 0.0041615| 0.0066734| 0.0064715| 0.0079570| 0.019132|
|3  |rowQ(t(X))     | 0.011246| 0.0148660| 0.0238290| 0.0216380| 0.0255920| 0.088947|
|2  |apply+quantile | 0.798330| 0.8710080| 0.9479384| 0.9087025| 0.9452125| 3.442790|


|   |expr           |        min|        lq|      mean|     median|         uq|        max|
|:--|:--------------|----------:|---------:|---------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.00000|   1.00000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   3.643019|   3.57227|   3.57073|   3.343583|   3.216287|   4.649122|
|2  |apply+quantile | 258.610301| 209.30145| 142.04644| 140.416055| 118.790059| 179.949300|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.002834| 0.003824| 0.0063361| 0.0065665| 0.007677| 0.016270|
|3  |rowQ           | 0.006040| 0.008177| 0.0132860| 0.0114710| 0.016546| 0.045913|
|2  |apply+quantile | 0.759942| 0.828459| 0.9167630| 0.8828625| 0.917413| 4.074530|


|   |expr           |        min|         lq|      mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|---------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   2.131263|   2.138337|   2.09686|   1.746897|   2.155269|   2.821942|
|2  |apply+quantile | 268.151729| 216.647228| 144.68816| 134.449478| 119.501498| 250.432084|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colOrderStats | 3.087| 4.1615| 6.67344| 6.4715| 7.957| 19.132|
|2  |rowOrderStats | 2.834| 3.8240| 6.33613| 6.5665| 7.677| 16.270|


|   |expr          |       min|        lq|      mean|  median|        uq|       max|
|:--|:-------------|---------:|---------:|---------:|-------:|---------:|---------:|
|1  |colOrderStats | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowOrderStats | 0.9180434| 0.9188994| 0.9494549| 1.01468| 0.9648109| 0.8504077|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772598 94.7    2637877 140.9  2637877 140.9
Vcells 3161248 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772591 94.7    2637877 140.9  2637877 140.9
Vcells 3171354 24.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  | 0.171673| 0.1864395| 0.1984298| 0.1965315| 0.2066840|  0.265399|
|3  |rowQ(t(X))     | 0.216364| 0.2326495| 0.2609696| 0.2583150| 0.2778605|  0.407848|
|2  |apply+quantile | 7.783775| 8.0672835| 8.9159807| 8.3438075| 9.1665890| 16.744896|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.260326|  1.247855|  1.315173|  1.314369|  1.344374|  1.536735|
|2  |apply+quantile | 45.340706| 43.270249| 44.932679| 42.455319| 44.350743| 63.093290|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  | 0.170462| 0.1818340| 0.1938955| 0.1911740| 0.2030930|  0.237946|
|3  |rowQ           | 0.199777| 0.2145095| 0.2346708| 0.2332105| 0.2522335|  0.326729|
|2  |apply+quantile | 7.774803| 8.0649920| 8.7851658| 8.3636965| 8.7981340| 13.149473|


|   |expr           |       min|      lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|-------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.0000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.171974|  1.1797|  1.210295|  1.219886|  1.241961|  1.373123|
|2  |apply+quantile | 45.610183| 44.3536| 45.308773| 43.749132| 43.320715| 55.262425|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowOrderStats | 170.462| 181.8340| 193.8955| 191.1740| 203.093| 237.946|
|1  |colOrderStats | 171.673| 186.4395| 198.4298| 196.5315| 206.684| 265.399|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 1.007104| 1.025328| 1.023385| 1.028024| 1.017682| 1.115375|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772709 94.7    2637877 140.9  2637877 140.9
Vcells 3162258 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772702 94.7    2637877 140.9  2637877 140.9
Vcells 3172364 24.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.150890| 0.158105| 0.1739049| 0.1684315| 0.1882445| 0.223191|
|3  |rowQ(t(X))     | 0.199138| 0.212092| 0.2274109| 0.2216320| 0.2416145| 0.289260|
|2  |apply+quantile | 1.155550| 1.229529| 1.3765375| 1.2829910| 1.4175640| 4.301315|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ(t(X))     | 1.319756| 1.341463| 1.307674| 1.315858| 1.283514|  1.29602|
|2  |apply+quantile | 7.658228| 7.776664| 7.915461| 7.617287| 7.530441| 19.27190|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.156528| 0.1656320| 0.1798423| 0.1755795| 0.1923835| 0.231977|
|3  |rowQ           | 0.182820| 0.1951705| 0.2115758| 0.2068900| 0.2246025| 0.277206|
|2  |apply+quantile | 1.158979| 1.2204155| 1.3643125| 1.2752850| 1.3826160| 4.336043|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 1.167970| 1.178338| 1.176452| 1.178327| 1.167473|  1.194972|
|2  |apply+quantile | 7.404292| 7.368235| 7.586159| 7.263291| 7.186770| 18.691694|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 150.890| 158.105| 173.9049| 168.4315| 188.2445| 223.191|
|2  |rowOrderStats | 156.528| 165.632| 179.8423| 175.5795| 192.3835| 231.977|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.037365| 1.047608| 1.034142| 1.042439| 1.021987| 1.039365|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772810 94.7    2637877 140.9  2637877 140.9
Vcells 3162323 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772803 94.7    2637877 140.9  2637877 140.9
Vcells 3172429 24.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |  0.163538|  0.1911295|  0.2023267|  0.2016755|   0.214763|   0.246550|
|3  |rowQ(t(X))     |  0.217242|  0.2612715|  0.2784495|  0.2766860|   0.299433|   0.348224|
|2  |apply+quantile | 78.549986| 84.4247095| 95.0395103| 94.3243405| 101.466842| 227.769299|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.328388|   1.366987|   1.376237|   1.371937|   1.394249|   1.412387|
|2  |apply+quantile | 480.316416| 441.714699| 469.732844| 467.703516| 472.459604| 923.825995|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|        uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowOrderStats  |  0.173961|  0.1889995|  0.2000156|  0.2003675|  0.209735|   0.232456|
|3  |rowQ           |  0.200247|  0.2251255|  0.2450495|  0.2441085|  0.262011|   0.419532|
|2  |apply+quantile | 79.050796| 85.4881825| 92.5984231| 90.9177485| 96.639055| 238.167157|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.00000|
|3  |rowQ           |   1.151103|   1.191143|   1.225152|   1.218304|   1.249248|    1.80478|
|2  |apply+quantile | 454.416772| 452.319622| 462.955889| 453.754968| 460.767423| 1024.56877|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowOrderStats | 173.961| 188.9995| 200.0156| 200.3675| 209.735| 232.456|
|1  |colOrderStats | 163.538| 191.1295| 202.3267| 201.6755| 214.763| 246.550|


|   |expr          |       min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 0.9400843| 1.01127| 1.011554| 1.006528| 1.023973| 1.060631|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772927 94.7    2637877 140.9  2637877 140.9
Vcells 3163531 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1772920 94.7    2637877 140.9  2637877 140.9
Vcells 3263637 24.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|         uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|----------:|----------:|
|1  |colOrderStats  |  1.650566|  1.761748|  1.871514|  1.845994|   2.012795|   2.246172|
|3  |rowQ(t(X))     |  2.144095|  2.298221|  2.494865|  2.413092|   2.625450|   6.248669|
|2  |apply+quantile | 85.825824| 89.523550| 99.098000| 95.832998| 102.916287| 249.555840|


|   |expr           |       min|        lq|      mean|    median|       uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|   1.000000|
|3  |rowQ(t(X))     |  1.299006|  1.304512|  1.333073|  1.307205|  1.30438|   2.781919|
|2  |apply+quantile | 51.997814| 50.815199| 52.950717| 51.914049| 51.13103| 111.102729|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|         uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|----------:|----------:|
|1  |rowOrderStats  |  1.678250|  1.810253|  1.944991|  1.913962|   2.073384|   2.220365|
|3  |rowQ           |  1.925048|  2.117797|  2.256858|  2.271215|   2.381102|   2.596950|
|2  |apply+quantile | 85.234783| 92.614954| 99.144424| 97.305923| 103.294495| 240.178438|


|   |expr           |       min|       lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ           |  1.147057|  1.16989|  1.160344|  1.186657|  1.148413|   1.169605|
|2  |apply+quantile | 50.787894| 51.16132| 50.974244| 50.840063| 49.819267| 108.170701|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.650566| 1.761748| 1.871514| 1.845994| 2.012795| 2.246172|
|2  |rowOrderStats | 1.678250| 1.810253| 1.944991| 1.913962| 2.073384| 2.220365|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.016772| 1.027533| 1.039261| 1.036819| 1.030102| 0.9885107|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1773030 94.7    2637877 140.9  2637877 140.9
Vcells 3163598 24.2    5986528  45.7 55745682 425.4
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1773023 94.7    2637877 140.9  2637877 140.9
Vcells 3263704 25.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  1.657644|  1.733796|  1.830617|  1.806384|  1.894040|   2.265582|
|3  |rowQ(t(X))     |  2.128345|  2.292007|  2.623658|  2.374124|  2.509716|   6.259901|
|2  |apply+quantile | 11.471213| 11.814303| 14.404286| 12.249477| 14.276087| 149.444272|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 1.283958| 1.321959| 1.433209| 1.314296| 1.325060|  2.763043|
|2  |apply+quantile | 6.920191| 6.814123| 7.868540| 6.781214| 7.537375| 65.962862|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.715178|  1.809654|  1.886948|  1.873479|  1.957451|  2.396433|
|3  |rowQ           |  1.926487|  2.053393|  2.169311|  2.103518|  2.205996|  5.218952|
|2  |apply+quantile | 11.508642| 11.843010| 13.115816| 12.275756| 15.031811| 17.216042|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ           | 1.123199| 1.134688| 1.149640| 1.122787| 1.126974| 2.177800|
|2  |apply+quantile | 6.709882| 6.544351| 6.950808| 6.552383| 7.679277| 7.184028|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.657644| 1.733796| 1.830617| 1.806384| 1.894040| 2.265582|
|2  |rowOrderStats | 1.715178| 1.809654| 1.886948| 1.873479| 1.957451| 2.396433|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowOrderStats | 1.034708| 1.043752| 1.030772| 1.037143| 1.03348| 1.057756|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
Total processing time was 1.75 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colOrderStats')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:14:52 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



