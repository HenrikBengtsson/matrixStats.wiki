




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3193250 170.6    4823098 257.6  4823098 257.6
Vcells 6342955  48.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191160 170.5    4823098 257.6  4823098 257.6
Vcells 6336949  48.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.002434| 0.003696| 0.0060919| 0.0069665| 0.0077885| 0.016978|
|3  |rowQ(t(X))     | 0.018797| 0.022174| 0.0290948| 0.0251340| 0.0339000| 0.103611|
|2  |apply+quantile | 0.867746| 0.899382| 0.9298710| 0.9267580| 0.9502430| 1.138494|


|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |rowQ(t(X))     |   7.722679|   5.999459|   4.775976|   3.607838|   4.352571|  6.102662|
|2  |apply+quantile | 356.510271| 243.339286| 152.640562| 133.030647| 122.005906| 67.057015|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowOrderStats  | 0.002498| 0.0037715| 0.0060104| 0.0067470| 0.0076280| 0.019545|
|3  |rowQ           | 0.012519| 0.0144680| 0.0203382| 0.0174090| 0.0244240| 0.088388|
|2  |apply+quantile | 0.885998| 0.9016645| 0.9329780| 0.9188075| 0.9370365| 1.705727|


|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |rowQ           |   5.011609|   3.836139|   3.383819|   2.580258|   3.201888|  4.522282|
|2  |apply+quantile | 354.682946| 239.073180| 155.226495| 136.180154| 122.841702| 87.271783|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowOrderStats | 2.498| 3.7715| 6.01043| 6.7470| 7.6280| 19.545|
|1  |colOrderStats | 2.434| 3.6960| 6.09190| 6.9665| 7.7885| 16.978|


|   |expr          |       min|        lq|     mean|   median|       uq|       max|
|:--|:-------------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowOrderStats | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colOrderStats | 0.9743795| 0.9799814| 1.013555| 1.032533| 1.021041| 0.8686621|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3189776 170.4    4823098 257.6  4823098 257.6
Vcells 5953559  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3189763 170.4    4823098 257.6  4823098 257.6
Vcells 5958655  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|       uq|       max|
|:--|:--------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colOrderStats  | 0.121844| 0.1302285| 0.1372436| 0.136965| 0.142417|  0.169145|
|3  |rowQ(t(X))     | 0.306989| 0.3326670| 0.3515309| 0.346761| 0.361769|  0.561045|
|2  |apply+quantile | 9.077356| 9.3726395| 9.8949751| 9.485095| 9.618437| 18.918386|


|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ(t(X))     |  2.519525|  2.554487|  2.561365|  2.531749|  2.540209|   3.316947|
|2  |apply+quantile | 74.499819| 71.970725| 72.097914| 69.251959| 67.537141| 111.847149|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  | 0.127287| 0.133576| 0.1403283| 0.1406430| 0.1451855|  0.168247|
|3  |rowQ           | 0.300513| 0.312590| 0.3245255| 0.3221645| 0.3324895|  0.383038|
|2  |apply+quantile | 9.047872| 9.364345| 9.9313348| 9.4738570| 9.6081285| 19.602779|


|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ           |  2.360909|  2.340166|  2.312616|  2.290654|  2.290101|   2.276641|
|2  |apply+quantile | 71.082452| 70.104996| 70.772125| 67.361028| 66.178293| 116.511908|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats | 121.844| 130.2285| 137.2436| 136.965| 142.4170| 169.145|
|2  |rowOrderStats | 127.287| 133.5760| 140.3283| 140.643| 145.1855| 168.247|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 1.044672| 1.025705| 1.022477| 1.026854| 1.019439| 0.9946909|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190524 170.4    4823098 257.6  4823098 257.6
Vcells 5957320  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190517 170.4    4823098 257.6  4823098 257.6
Vcells 5962426  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.106347| 0.115673| 0.1192427| 0.1191160| 0.1206425| 0.138677|
|3  |rowQ(t(X))     | 0.291482| 0.312715| 0.3211388| 0.3207645| 0.3261930| 0.401142|
|2  |apply+quantile | 1.229266| 1.317547| 1.3569345| 1.3447625| 1.3728130| 2.362577|


|   |expr           |       min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.740858|  2.70344|  2.693152|  2.692875|  2.703798|  2.892635|
|2  |apply+quantile | 11.559010| 11.39027| 11.379599| 11.289520| 11.379182| 17.036545|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.110525| 0.1206885| 0.1243866| 0.1239305| 0.127508| 0.154533|
|3  |rowQ           | 0.284666| 0.2942760| 0.3016834| 0.3006160| 0.305827| 0.341362|
|2  |apply+quantile | 1.219869| 1.3223585| 1.3534330| 1.3486780| 1.382354| 1.593349|


|   |expr           |      min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  2.57558|  2.43831|  2.425369|  2.425682|  2.398493|  2.208991|
|2  |apply+quantile | 11.03704| 10.95679| 10.880859| 10.882535| 10.841308| 10.310736|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 106.347| 115.6730| 119.2427| 119.1160| 120.6425| 138.677|
|2  |rowOrderStats | 110.525| 120.6885| 124.3866| 123.9305| 127.5080| 154.533|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.039287| 1.043359| 1.043138| 1.040419| 1.056908| 1.114338|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190743 170.5    4823098 257.6  4823098 257.6
Vcells 5958142  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190730 170.5    4823098 257.6  4823098 257.6
Vcells 5963238  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|          uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|-----------:|----------:|
|1  |colOrderStats  |  0.119304|  0.1288955|  0.1405894|  0.1436965|   0.1500865|   0.173603|
|3  |rowQ(t(X))     |  0.324528|  0.3354070|  0.3591448|  0.3510820|   0.3822105|   0.413224|
|2  |apply+quantile | 87.677277| 90.4335455| 95.9203854| 96.5317375| 100.8818580| 118.161213|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   2.720177|   2.602162|   2.554566|   2.443219|   2.546601|   2.380281|
|2  |apply+quantile | 734.906432| 701.603590| 682.273482| 671.775148| 672.158109| 680.640386|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|        uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowOrderStats  |  0.115926|  0.1276845|  0.1382458|  0.1329435|  0.151160|   0.171577|
|3  |rowQ           |  0.295351|  0.3179725|  0.3351573|  0.3414450|  0.354235|   0.368538|
|2  |apply+quantile | 87.880461| 90.3461325| 96.7912928| 95.0427710| 97.923823| 304.362725|


|   |expr           |        min|         lq|       mean|     median|         uq|         max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.000000|
|3  |rowQ           |   2.547755|   2.490298|   2.424359|   2.568347|   2.343444|    2.147945|
|2  |apply+quantile | 758.073780| 707.573218| 700.139323| 714.911003| 647.815712| 1773.913316|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 115.926| 127.6845| 138.2458| 132.9435| 151.1600| 171.577|
|1  |colOrderStats | 119.304| 128.8955| 140.5893| 143.6965| 150.0865| 173.603|


|   |expr          |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colOrderStats | 1.029139| 1.009484| 1.016952| 1.080884| 0.9928983| 1.011808|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190936 170.5    4823098 257.6  4823098 257.6
Vcells 5958697  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3190929 170.5    4823098 257.6  4823098 257.6
Vcells 6008803  45.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |  1.205482|  1.285957|   1.329385|   1.322246|   1.355018|   1.588914|
|3  |rowQ(t(X))     |  2.998669|  3.202528|   3.343354|   3.282983|   3.431697|   4.666091|
|2  |apply+quantile | 92.299391| 98.157263| 106.144226| 103.378046| 111.666882| 144.888474|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.487527|  2.490385|  2.514963|  2.482884|  2.532583|  2.936654|
|2  |apply+quantile | 76.566378| 76.330129| 79.844607| 78.183671| 82.409858| 91.187109|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |  1.347399|   1.430736|   1.493232|   1.459618|   1.523731|   1.996183|
|3  |rowQ           |  3.020068|   3.230211|   3.407223|   3.294358|   3.528186|   4.289370|
|2  |apply+quantile | 98.553588| 103.284573| 114.254401| 111.774709| 121.672569| 146.462285|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  2.241406|  2.257727|  2.281777|  2.257001|  2.315491|  2.148786|
|2  |apply+quantile | 73.143581| 72.189819| 76.514843| 76.578056| 79.851739| 73.371171|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.205482| 1.285957| 1.329385| 1.322246| 1.355018| 1.588914|
|2  |rowOrderStats | 1.347399| 1.430736| 1.493232| 1.459618| 1.523731| 1.996183|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.117726| 1.112585| 1.12325| 1.103893| 1.124509| 1.256319|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191145 170.5    4823098 257.6  4823098 257.6
Vcells 5959386  45.5   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191138 170.5    4823098 257.6  4823098 257.6
Vcells 6009492  45.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  1.013368|  1.222130|  1.234063|  1.242713|  1.256867|   1.323438|
|3  |rowQ(t(X))     |  3.075740|  3.219963|  3.300611|  3.292895|  3.342881|   4.043822|
|2  |apply+quantile | 11.181655| 13.159024| 16.025919| 13.329567| 13.477047| 247.378878|


|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowQ(t(X))     |  3.035166|  2.634714|  2.674588|  2.649764|  2.659694|   3.055543|
|2  |apply+quantile | 11.034151| 10.767287| 12.986301| 10.726187| 10.722731| 186.921396|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.259296|  1.341737|  1.441354|  1.395722|  1.483566|  1.900028|
|3  |rowQ           |  2.958563|  3.135051|  3.320132|  3.252936|  3.436283|  4.795084|
|2  |apply+quantile | 12.665212| 13.843672| 15.335730| 14.715383| 15.420272| 30.410937|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  2.349378|  2.336562|  2.303481|  2.330648|  2.316233|  2.523691|
|2  |apply+quantile | 10.057375| 10.317728| 10.639807| 10.543209| 10.394062| 16.005520|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.013368| 1.222130| 1.234063| 1.242713| 1.256867| 1.323438|
|2  |rowOrderStats | 1.259296| 1.341737| 1.441354| 1.395722| 1.483566| 1.900028|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.242684| 1.097867| 1.167974| 1.123125| 1.180368| 1.435676|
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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191374 170.5    4823098 257.6  4823098 257.6
Vcells 6075293  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191358 170.5    4823098 257.6  4823098 257.6
Vcells 6075484  46.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  | 0.003537| 0.0049310| 0.0105978| 0.0091700| 0.0149400| 0.035927|
|3  |rowQ(t(X))     | 0.011322| 0.0145585| 0.0267038| 0.0228445| 0.0356465| 0.075578|
|2  |apply+quantile | 0.953435| 1.0050355| 1.1342393| 1.0331975| 1.1111235| 2.205218|


|   |expr           |        min|         lq|       mean|     median|        uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|---------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |   3.201018|   2.952444|   2.519758|   2.491221|  2.385977|  2.103655|
|2  |apply+quantile | 269.560362| 203.819813| 107.026421| 112.671483| 74.372390| 61.380522|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.003106| 0.0045595| 0.0076680| 0.0079550| 0.008914| 0.034122|
|3  |rowQ           | 0.005244| 0.0063275| 0.0104056| 0.0086115| 0.012233| 0.055356|
|2  |apply+quantile | 0.946304| 0.9792785| 1.0172961| 0.9892755| 1.002126| 1.626054|


|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |rowQ           |   1.688345|   1.387762|   1.357025|   1.082527|   1.372336|  1.622297|
|2  |apply+quantile | 304.669672| 214.777607| 132.668416| 124.358957| 112.421640| 47.654123|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|     mean| median|     uq|    max|
|:--|:-------------|-----:|------:|--------:|------:|------:|------:|
|2  |rowOrderStats | 3.106| 4.5595|  7.66796|  7.955|  8.914| 34.122|
|1  |colOrderStats | 3.537| 4.9310| 10.59775|  9.170| 14.940| 35.927|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 1.138764| 1.081478| 1.382082| 1.152734| 1.676015| 1.052898|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191569 170.5    4823098 257.6  4823098 257.6
Vcells 6076292  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191556 170.5    4823098 257.6  4823098 257.6
Vcells 6086388  46.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |  0.193281|  0.2059700|  0.2139784|  0.2138095|  0.2212845|  0.262420|
|3  |rowQ(t(X))     |  0.304331|  0.3204465|  0.3420494|  0.3355240|  0.3510730|  0.560201|
|2  |apply+quantile | 10.016844| 10.1991900| 10.7760332| 10.2800990| 10.3910245| 18.920093|


|   |expr           |       min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |rowQ(t(X))     |  1.574552|  1.555792|  1.598523|  1.569266|  1.586523|  2.13475|
|2  |apply+quantile | 51.825291| 49.517842| 50.360383| 48.080647| 46.957760| 72.09852|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|         lq|       mean|     median|        uq|       max|
|:--|:--------------|--------:|----------:|----------:|----------:|---------:|---------:|
|1  |rowOrderStats  | 0.200141|  0.2083835|  0.2207594|  0.2176555|  0.227570|  0.299369|
|3  |rowQ           | 0.233240|  0.2428345|  0.2609924|  0.2567785|  0.268907|  0.366392|
|2  |apply+quantile | 9.913168| 10.2288905| 11.1232706| 10.3919750| 10.837988| 20.864739|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.165378|  1.165325|  1.182248|  1.179747|  1.181645|  1.223881|
|2  |apply+quantile | 49.530921| 49.086854| 50.386385| 47.745060| 47.624856| 69.695723|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colOrderStats | 193.281| 205.9700| 213.9784| 213.8095| 221.2845| 262.420|
|2  |rowOrderStats | 200.141| 208.3835| 220.7594| 217.6555| 227.5700| 299.369|


|   |expr          |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.035492| 1.011718| 1.03169| 1.017988| 1.028405| 1.140801|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191774 170.5    4823098 257.6  4823098 257.6
Vcells 6077365  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191767 170.5    4823098 257.6  4823098 257.6
Vcells 6087471  46.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colOrderStats  | 0.186167| 0.197932| 0.2146492| 0.206385| 0.222205| 0.330496|
|3  |rowQ(t(X))     | 0.306571| 0.321705| 0.3538150| 0.334683| 0.358889| 0.700712|
|2  |apply+quantile | 1.559055| 1.643335| 1.9076662| 1.728111| 2.009463| 4.236322|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 1.646753| 1.625331| 1.648340| 1.621644| 1.615126|  2.120183|
|2  |apply+quantile | 8.374497| 8.302523| 8.887365| 8.373239| 9.043282| 12.818073|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 0.180192| 0.1995800| 0.2174095| 0.209993| 0.2320335| 0.316002|
|3  |rowQ           | 0.212208| 0.2310925| 0.2537557| 0.245640| 0.2694445| 0.349201|
|2  |apply+quantile | 1.371800| 1.5104315| 1.7085907| 1.629476| 1.8085785| 2.715474|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ           | 1.177677| 1.157894| 1.167178| 1.169753| 1.161231| 1.105060|
|2  |apply+quantile | 7.612991| 7.568050| 7.858858| 7.759668| 7.794472| 8.593218|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colOrderStats | 186.167| 197.932| 214.6492| 206.385| 222.2050| 330.496|
|2  |rowOrderStats | 180.192| 199.580| 217.4095| 209.993| 232.0335| 316.002|


|   |expr          |       min|       lq|    mean|   median|       uq|       max|
|:--|:-------------|---------:|--------:|-------:|--------:|--------:|---------:|
|1  |colOrderStats | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowOrderStats | 0.9679052| 1.008326| 1.01286| 1.017482| 1.044232| 0.9561447|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191993 170.5    4823098 257.6  4823098 257.6
Vcells 6077519  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3191980 170.5    4823098 257.6  4823098 257.6
Vcells 6087615  46.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|        mean|      median|          uq|        max|
|:--|:--------------|---------:|---------:|-----------:|-----------:|-----------:|----------:|
|1  |colOrderStats  |  0.194473|  0.203225|   0.2190574|   0.2153895|   0.2245425|   0.335563|
|3  |rowQ(t(X))     |  0.256850|  0.267311|   0.2965928|   0.2789295|   0.3160045|   0.484302|
|2  |apply+quantile | 92.526607| 95.271957| 101.8872475| 102.2269335| 106.4873975| 128.164622|


|   |expr           |        min|         lq|      mean|   median|         uq|        max|
|:--|:--------------|----------:|----------:|---------:|--------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.00000|   1.0000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.320749|   1.315345|   1.35395|   1.2950|   1.407326|   1.443252|
|2  |apply+quantile | 475.781250| 468.800379| 465.11667| 474.6143| 474.241614| 381.939076|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|        mean|     median|          uq|        max|
|:--|:--------------|---------:|---------:|-----------:|----------:|-----------:|----------:|
|1  |rowOrderStats  |  0.182170|  0.197863|   0.2076466|  0.2048565|   0.2173645|   0.239058|
|3  |rowQ           |  0.216663|  0.239094|   0.2531380|  0.2535435|   0.2663555|   0.294590|
|2  |apply+quantile | 91.555927| 93.875607| 101.1541976| 99.9906140| 102.3485580| 311.158423|


|   |expr           |        min|         lq|       mean|     median|         uq|         max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.000000|
|3  |rowQ           |   1.189345|   1.208382|   1.219081|   1.237664|   1.225386|    1.232295|
|2  |apply+quantile | 502.585096| 474.447504| 487.145984| 488.100763| 470.861424| 1301.602218|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowOrderStats | 182.170| 197.863| 207.6466| 204.8565| 217.3645| 239.058|
|1  |colOrderStats | 194.473| 203.225| 219.0574| 215.3895| 224.5425| 335.563|


|   |expr          |      min|     lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|------:|--------:|--------:|--------:|--------:|
|2  |rowOrderStats | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colOrderStats | 1.067536| 1.0271| 1.054953| 1.051416| 1.033023| 1.403689|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3192186 170.5    4823098 257.6  4823098 257.6
Vcells 6078767  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3192179 170.5    4823098 257.6  4823098 257.6
Vcells 6178873  47.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |  1.917546|   2.013183|   2.051111|   2.033535|   2.074846|   2.804037|
|3  |rowQ(t(X))     |  3.012317|   3.183234|   3.283598|   3.244915|   3.340215|   4.320397|
|2  |apply+quantile | 99.405169| 100.829081| 107.102974| 108.594638| 112.144874| 127.340952|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.570923|  1.581194|  1.600887|  1.595701|  1.609862|  1.540777|
|2  |apply+quantile | 51.839783| 50.084396| 52.217043| 53.401903| 54.049734| 45.413435|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |  1.939539|  2.016872|   2.050265|   2.051573|   2.069054|   2.265305|
|3  |rowQ           |  2.249691|  2.318383|   2.389086|   2.356289|   2.463405|   2.614851|
|2  |apply+quantile | 96.792780| 98.714134| 105.085872| 106.244776| 110.389891| 125.259991|


|   |expr           |      min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.15991|  1.149495|  1.165258|  1.148528|  1.190595|  1.154304|
|2  |apply+quantile | 49.90504| 48.944174| 51.254784| 51.786970| 53.352832| 55.294978|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.917546| 2.013183| 2.051111| 2.033535| 2.074846| 2.804037|
|2  |rowOrderStats | 1.939539| 2.016872| 2.050265| 2.051573| 2.069054| 2.265305|


|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowOrderStats | 1.011469| 1.001832| 0.9995872| 1.008871| 0.9972085| 0.8078727|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3192395 170.5    4823098 257.6  4823098 257.6
Vcells 6078907  46.4   18742341 143.0 61159414 466.7
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), `rowQ(t(X))` = rowQ(t(X), 
+     which = which), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3192388 170.5    4823098 257.6  4823098 257.6
Vcells 6179013  47.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE, type = 3L), rowQ = rowQ(X, which = which), 
+     unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.839371|  1.904063|  1.953577|  1.948624|  1.979178|  2.330262|
|3  |rowQ(t(X))     |  2.434341|  2.488882|  2.563042|  2.536939|  2.619251|  2.823331|
|2  |apply+quantile | 13.243753| 13.419605| 13.936682| 13.486498| 13.611275| 21.852193|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ(t(X))     | 1.323464| 1.307142| 1.311974| 1.301913| 1.323404| 1.211594|
|2  |apply+quantile | 7.200153| 7.047877| 7.133931| 6.921035| 6.877238| 9.377569|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.888140|  1.956096|  1.991488|  1.973385|  2.019529|  2.408764|
|3  |rowQ           |  2.143839|  2.218549|  2.271107|  2.263949|  2.321903|  2.451611|
|2  |apply+quantile | 13.124966| 13.313049| 13.832896| 13.383266| 13.502840| 22.035101|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQ           | 1.135424| 1.134172| 1.140407| 1.147242| 1.149725| 1.017788|
|2  |apply+quantile | 6.951267| 6.805929| 6.946010| 6.781883| 6.686134| 9.147887|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.839371| 1.904063| 1.953577| 1.948624| 1.979178| 2.330262|
|2  |rowOrderStats | 1.888140| 1.956096| 1.991488| 1.973385| 2.019529| 2.408764|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowOrderStats | 1.026514| 1.027327| 1.019406| 1.012707| 1.020388| 1.033688|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
[1] grid      stats     graphics  grDevices utils     datasets  methods  
[8] base     

other attached packages:
 [1] genefilter_1.66.0       laeken_0.5.0            ergm_3.10.4            
 [4] network_1.15            cwhmisc_6.6             lattice_0.20-38        
 [7] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[10] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[13] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] assertthat_0.2.1     highr_0.8            stats4_3.6.1        
 [7] blob_1.2.0           robustbase_0.93-5    pillar_1.4.2        
[10] RSQLite_2.1.2        backports_1.1.4      glue_1.3.1          
[13] digest_0.6.20        colorspace_1.4-1     sandwich_2.5-1      
[16] Matrix_1.2-17        XML_3.98-1.20        lpSolve_5.6.13.3    
[19] pkgconfig_2.0.2      purrr_0.3.2          xtable_1.8-4        
[22] mvtnorm_1.0-11       scales_1.0.0         tibble_2.1.3        
[25] annotate_1.62.0      IRanges_2.18.2       TH.data_1.0-10      
[28] withr_2.1.2          BiocGenerics_0.30.0  lazyeval_0.2.2      
[31] mime_0.7             survival_2.44-1.1    magrittr_1.5        
[34] crayon_1.3.4         statnet.common_4.3.0 memoise_1.1.0       
[37] R.cache_0.13.0       MASS_7.3-51.4        R.rsp_0.43.1        
[40] tools_3.6.1          multcomp_1.4-10      S4Vectors_0.22.1    
[43] trust_0.1-7          munsell_0.5.0        AnnotationDbi_1.46.1
[46] compiler_3.6.1       rlang_0.4.0          RCurl_1.95-4.12     
[49] rappdirs_0.3.1       labeling_0.3         bitops_1.0-6        
[52] base64enc_0.1-3      boot_1.3-23          gtable_0.3.0        
[55] codetools_0.2-16     DBI_1.0.0            markdown_1.1        
[58] R6_2.4.0             zoo_1.8-6            dplyr_0.8.3         
[61] bit_1.1-14           zeallot_0.1.0        parallel_3.6.1      
[64] Rcpp_1.0.2           vctrs_0.2.0          DEoptimR_1.0-8      
[67] tidyselect_0.2.5     xfun_0.9             coda_0.19-3         
```
Total processing time was 2.04 mins.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:12:16 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



