





[matrixStats]: Benchmark report

---------------------------------------



# colOrderStats() and rowOrderStats() benchmarks

This report benchmark the performance of colOrderStats() and rowOrderStats() against alternative methods.

## Alternative methods

* apply() + quantile(..., type=3L)
* Biobase::rowQ()


## Data type "integer"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768377 41.1    1442291 77.1  1168576  62.5
Vcells 977841  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 767788 41.1    1442291 77.1  1442291  77.1
Vcells 976557  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.011635| 0.0136355| 0.0179458| 0.0165995| 0.018737| 0.141562|
|3  |rowQ(t(X))     | 0.076677| 0.0817255| 0.0920952| 0.0881340| 0.095370| 0.212818|
|2  |apply+quantile | 2.427175| 2.4747525| 2.6360960| 2.5234040| 2.667750| 6.750971|


|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |rowQ(t(X))     |   6.590202|   5.993583|   5.131846|   5.309437|   5.089929|  1.503355|
|2  |apply+quantile | 208.609798| 181.493345| 146.891920| 152.016868| 142.378716| 47.689147|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  | 0.012013| 0.014080| 0.0187750| 0.0170985| 0.018208| 0.244110|
|3  |rowQ           | 0.061275| 0.065191| 0.0727861| 0.0715695| 0.076840| 0.164978|
|2  |apply+quantile | 2.422703| 2.460110| 2.5869616| 2.4817105| 2.677176| 6.802973|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.0000000|
|3  |rowQ           |   5.100724|   4.630043|   3.876754|   4.185718|   4.220123|  0.6758347|
|2  |apply+quantile | 201.673437| 174.723757| 137.787497| 145.142001| 147.032925| 27.8684732|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x10,benchmark.png)
![](figures/rowOrderStats,integer,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|      lq|     mean|  median|     uq|     max|
|:-------------|------:|-------:|--------:|-------:|------:|-------:|
|colOrderStats | 11.635| 13.6355| 17.94582| 16.5995| 18.737| 141.562|
|rowOrderStats | 12.013| 14.0800| 18.77501| 17.0985| 18.208| 244.110|


|expr          |      min|       lq|     mean|   median|        uq|      max|
|:-------------|--------:|--------:|--------:|--------:|---------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|rowOrderStats | 1.032488| 1.032599| 1.046205| 1.030061| 0.9717671| 1.724403|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 767985 41.1    1442291 77.1  1442291  77.1
Vcells 977775  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 767978 41.1    1442291 77.1  1442291  77.1
Vcells 982881  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|    median|       uq|       max|
|:--|:--------------|---------:|----------:|----------:|---------:|--------:|---------:|
|1  |colOrderStats  |  0.451954|  0.4619405|  0.4787964|  0.476584|  0.48677|  0.597491|
|3  |rowQ(t(X))     |  1.252061|  1.2883560|  1.3304728|  1.333838|  1.36926|  1.422077|
|2  |apply+quantile | 24.949607| 25.1965055| 26.0200401| 25.353666| 25.55367| 31.419573|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.770328|  2.789009|  2.778786|  2.798747|  2.812951|  2.380081|
|2  |apply+quantile | 55.203864| 54.544915| 54.344686| 53.198736| 52.496392| 52.585851|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|        uq|       max|
|:--|:--------------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |rowOrderStats  |  0.471038|  0.478695|  0.5005794|  0.4939375|  0.514475|  0.600852|
|3  |rowQ           |  1.168521|  1.191134|  1.3859898|  1.2296040|  1.244042| 17.836824|
|2  |apply+quantile | 24.976470| 25.225703| 26.0932702| 25.3769265| 25.620739| 32.151578|


|   |expr           |       min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|3  |rowQ           |  2.480736|  2.488295|  2.768771|  2.489392|  2.41808| 29.68589|
|2  |apply+quantile | 53.024321| 52.696816| 52.126131| 51.376797| 49.79977| 53.50998|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x100,benchmark.png)
![](figures/rowOrderStats,integer,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|      uq|     max|
|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|colOrderStats | 451.954| 461.9405| 478.7964| 476.5840| 486.770| 597.491|
|rowOrderStats | 471.038| 478.6950| 500.5795| 493.9375| 514.475| 600.852|


|expr          |      min|      lq|     mean|   median|       uq|      max|
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.042226| 1.03627| 1.045495| 1.036412| 1.056916| 1.005625|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768017 41.1    1442291 77.1  1442291  77.1
Vcells 978253  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768010 41.1    1442291 77.1  1442291  77.1
Vcells 983359  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colOrderStats  | 0.423534| 0.442738| 0.4508454| 0.451511| 0.4596185| 0.493973|
|3  |rowQ(t(X))     | 1.208964| 1.235409| 1.3343463| 1.243950| 1.2574740| 5.630078|
|2  |apply+quantile | 3.779090| 3.808044| 3.9143497| 3.823433| 3.8429195| 8.178039|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ(t(X))     | 2.854467| 2.790384| 2.959654| 2.755081| 2.735908| 11.39754|
|2  |apply+quantile | 8.922755| 8.601122| 8.682244| 8.468084| 8.361107| 16.55564|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowOrderStats  | 0.449839| 0.479659| 0.484429| 0.484369| 0.4895845| 0.535658|
|3  |rowQ           | 1.116518| 1.135725| 1.186780| 1.142060| 1.1508955| 5.388417|
|2  |apply+quantile | 3.792780| 3.825769| 3.975566| 3.841238| 3.8592050| 8.251919|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ           | 2.482039| 2.367775| 2.449853| 2.357829| 2.350760| 10.05944|
|2  |apply+quantile | 8.431417| 7.976019| 8.206706| 7.930395| 7.882613| 15.40520|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x10,benchmark.png)
![](figures/rowOrderStats,integer,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|  median|       uq|     max|
|:-------------|-------:|-------:|--------:|-------:|--------:|-------:|
|colOrderStats | 423.534| 442.738| 450.8454| 451.511| 459.6185| 493.973|
|rowOrderStats | 449.839| 479.659| 484.4290| 484.369| 489.5845| 535.658|


|expr          |      min|       lq|    mean|   median|       uq|      max|
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.062108| 1.083392| 1.07449| 1.072773| 1.065198| 1.084387|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768056 41.1    1442291 77.1  1442291  77.1
Vcells 978944  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768049 41.1    1442291 77.1  1442291  77.1
Vcells 984050  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|        mean|      median|         uq|        max|
|:--|:--------------|----------:|----------:|-----------:|-----------:|----------:|----------:|
|1  |colOrderStats  |   0.440689|   0.445853|   0.4639927|   0.4667055|   0.477324|   0.519249|
|3  |rowQ(t(X))     |   1.184019|   1.217767|   1.2682259|   1.2562115|   1.319830|   1.365402|
|2  |apply+quantile | 242.194256| 247.575802| 253.6643870| 250.1532320| 256.468469| 401.482301|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   2.686745|   2.731321|   2.733289|   2.691658|   2.765062|   2.629571|
|2  |apply+quantile | 549.580897| 555.285714| 546.699126| 535.998037| 537.304785| 773.198024|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|        mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|-----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   0.450389|   0.456330|   0.4858896|   0.474343|   0.524398|   0.561084|
|3  |rowQ           |   1.094304|   1.124742|   1.1662588|   1.184799|   1.197119|   1.263168|
|2  |apply+quantile | 242.250800| 247.329001| 253.9128720| 251.403946| 257.603078| 407.044447|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   2.429686|   2.464756|   2.400254|   2.497767|   2.282845|   2.251299|
|2  |apply+quantile | 537.870152| 541.995926| 522.573134| 530.004546| 491.235814| 725.460799|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,10x1000,benchmark.png)
![](figures/rowOrderStats,integer,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|   median|      uq|     max|
|:-------------|-------:|-------:|--------:|--------:|-------:|-------:|
|colOrderStats | 440.689| 445.853| 463.9927| 466.7055| 477.324| 519.249|
|rowOrderStats | 450.389| 456.330| 485.8896| 474.3430| 524.398| 561.084|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.022011| 1.023499| 1.047192| 1.016365| 1.098621| 1.080568|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768090 41.1    1442291 77.1  1442291  77.1
Vcells 979398  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768083 41.1    1442291 77.1  1442291  77.1
Vcells 1029504  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |   4.398276|   4.464887|   4.561205|   4.493201|   4.516224|   5.27985|
|3  |rowQ(t(X))     |  11.943788|  12.314589|  13.376038|  12.413619|  12.732933|  20.04486|
|2  |apply+quantile | 257.417049| 262.171769| 269.941859| 265.912792| 271.999063| 422.31920|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  2.715561|  2.758097|  2.932566|  2.762756|  2.819376|  3.796483|
|2  |apply+quantile | 58.526807| 58.718574| 59.182131| 59.181148| 60.227091| 79.986969|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   4.651688|   4.71272|   4.917186|   4.772622|   5.144008|   6.138906|
|3  |rowQ           |  10.977007|  11.18938|  13.761124|  11.421838|  11.553052| 162.664489|
|2  |apply+quantile | 258.675464| 262.52144| 268.887135| 265.428935| 270.171603| 414.204163|


|   |expr           |      min|        lq|      mean|  median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|-------:|---------:|--------:|
|1  |rowOrderStats  |  1.00000|  1.000000|  1.000000|  1.0000|  1.000000|  1.00000|
|3  |rowQ           |  2.35979|  2.374293|  2.798577|  2.3932|  2.245924| 26.49731|
|2  |apply+quantile | 55.60895| 55.704860| 54.683137| 55.6149| 52.521614| 67.47198|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,100x1000,benchmark.png)
![](figures/rowOrderStats,integer,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 4.398276| 4.464887| 4.561205| 4.493201| 4.516224| 5.279850|
|rowOrderStats | 4.651688| 4.712720| 4.917186| 4.772622| 5.144008| 6.138906|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.057616| 1.055507| 1.078045| 1.062188| 1.139006| 1.162705|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 768126 41.1    1442291 77.1  1442291  77.1
Vcells 979951  7.5    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768119 41.1    1442291 77.1  1442291  77.1
Vcells 1030057  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  4.376662|  4.651562|  4.690995|  4.687693|  4.729776|   4.849275|
|3  |rowQ(t(X))     | 11.908384| 12.349695| 15.014826| 12.563622| 16.405566| 145.771155|
|2  |apply+quantile | 37.234585| 37.430525| 38.976757| 37.595627| 41.633227|  42.941540|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 2.720883| 2.654956| 3.200776| 2.680129| 3.468571| 30.060402|
|2  |apply+quantile | 8.507530| 8.046871| 8.308847| 8.020069| 8.802368|  8.855249|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|     mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |rowOrderStats  |  4.851489|  4.929537|  5.05502|  4.990796|  5.191857|   5.961097|
|3  |rowQ           | 11.153741| 11.336175| 15.38119| 11.445428| 15.602840| 146.369185|
|2  |apply+quantile | 37.408109| 37.672611| 38.94676| 37.854517| 41.500405|  42.897269|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 2.299035| 2.299643| 3.042756| 2.293307| 3.005252| 24.554069|
|2  |apply+quantile | 7.710645| 7.642221| 7.704571| 7.584866| 7.993364|  7.196204|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on integer+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,integer,1000x100,benchmark.png)
![](figures/rowOrderStats,integer,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 4.376662| 4.651562| 4.690995| 4.687693| 4.729776| 4.849275|
|rowOrderStats | 4.851489| 4.929537| 5.055020| 4.990796| 5.191857| 5.961097|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.108491| 1.059759| 1.077601| 1.064659| 1.097696| 1.229276|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,integer,1000x100,benchmark.png)



## Data type "double"

### Data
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
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768173 41.1    1442291 77.1  1442291  77.1
Vcells 1095731  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768157 41.1    1442291 77.1  1442291  77.1
Vcells 1095922  8.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.014307| 0.0158960| 0.0186472| 0.0185015| 0.021000| 0.035779|
|3  |rowQ(t(X))     | 0.043399| 0.0462845| 0.0527687| 0.0516860| 0.055947| 0.141251|
|2  |apply+quantile | 2.423762| 2.4538170| 2.5856826| 2.4758755| 2.678097| 6.656587|


|   |expr           |       min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   3.03341|   2.911707|   2.829852|   2.793611|   2.664143|   3.947875|
|2  |apply+quantile | 169.41092| 154.366948| 138.663616| 133.820258| 127.528405| 186.047318|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 0.014440| 0.0162930| 0.0187478| 0.018808| 0.020366| 0.032944|
|3  |rowQ           | 0.028489| 0.0313825| 0.0363348| 0.035130| 0.038969| 0.089373|
|2  |apply+quantile | 2.424067| 2.4524585| 2.5839542| 2.476187| 2.676966| 6.681019|


|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ           |   1.972922|   1.926134|   1.938089|   1.867822|   1.913434|   2.712876|
|2  |apply+quantile | 167.871676| 150.522218| 137.827282| 131.656077| 131.442895| 202.799265|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x10,benchmark.png)
![](figures/rowOrderStats,double,10x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |    min|     lq|     mean|  median|     uq|    max|
|:-------------|------:|------:|--------:|-------:|------:|------:|
|colOrderStats | 14.307| 15.896| 18.64716| 18.5015| 21.000| 35.779|
|rowOrderStats | 14.440| 16.293| 18.74777| 18.8080| 20.366| 32.944|


|expr          |      min|       lq|     mean|   median|        uq|       max|
|:-------------|--------:|--------:|--------:|--------:|---------:|---------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|rowOrderStats | 1.009296| 1.024975| 1.005396| 1.016566| 0.9698095| 0.9207636|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768201 41.1    1442291 77.1  1442291  77.1
Vcells 1096610  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768194 41.1    1442291 77.1  1442291  77.1
Vcells 1106716  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|         lq|       mean|     median|         uq|       max|
|:--|:--------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colOrderStats  |  0.756339|  0.7703505|  0.7820012|  0.7780005|  0.7976025|  0.826999|
|3  |rowQ(t(X))     |  1.015181|  1.0285100|  1.0721174|  1.0599600|  1.1112370|  1.173095|
|2  |apply+quantile | 25.811714| 26.0141215| 27.1159000| 26.1757530| 26.5041395| 45.207137|


|   |expr           |      min|       lq|      mean|    median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.00000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.34223|  1.33512|  1.370992|  1.362416|  1.393222|  1.418496|
|2  |apply+quantile | 34.12718| 33.76920| 34.675013| 33.644905| 33.229760| 54.664077|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|       mean|     median|        uq|       max|
|:--|:--------------|---------:|---------:|----------:|----------:|---------:|---------:|
|1  |rowOrderStats  |  0.770118|  0.785694|  0.8057805|  0.7989670|  0.828456|  0.861216|
|3  |rowQ           |  0.941991|  0.956987|  0.9839553|  0.9874605|  1.007426|  1.034334|
|2  |apply+quantile | 25.787801| 26.044246| 26.9122065| 26.1859915| 26.460839| 32.761941|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.223178|  1.218015|  1.221121|  1.235921|  1.216028|  1.201016|
|2  |apply+quantile | 33.485519| 33.148078| 33.398930| 32.774810| 31.939946| 38.041491|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x100,benchmark.png)
![](figures/rowOrderStats,double,100x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|       uq|     max|
|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|colOrderStats | 756.339| 770.3505| 782.0012| 778.0005| 797.6025| 826.999|
|rowOrderStats | 770.118| 785.6940| 805.7805| 798.9670| 828.4560| 861.216|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.018218| 1.019918| 1.030408| 1.026949| 1.038683| 1.041375|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768233 41.1    1442291 77.1  1442291  77.1
Vcells 1097567  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768226 41.1    1442291 77.1  1442291  77.1
Vcells 1107673  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colOrderStats  | 0.668417| 0.6743215| 0.6793605| 0.6772995| 0.682368| 0.720931|
|3  |rowQ(t(X))     | 0.925047| 0.9388445| 0.9482536| 0.9469960| 0.954237| 1.013586|
|2  |apply+quantile | 4.169339| 4.1979680| 4.3960229| 4.2121635| 4.235990| 8.708049|


|   |expr           |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colOrderStats  | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |rowQ(t(X))     | 1.383937| 1.39228| 1.395803| 1.398194| 1.398420|  1.40594|
|2  |apply+quantile | 6.237632| 6.22547| 6.470825| 6.219056| 6.207779| 12.07889|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowOrderStats  | 0.689461| 0.695655| 0.7026559| 0.699232| 0.707450| 0.757694|
|3  |rowQ           | 0.851726| 0.862390| 0.8703979| 0.868591| 0.874928| 0.917177|
|2  |apply+quantile | 4.169451| 4.209693| 4.3632676| 4.224285| 4.238661| 8.728958|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 1.235351| 1.239681| 1.238726| 1.242207| 1.236735|  1.210485|
|2  |apply+quantile | 6.047407| 6.051409| 6.209679| 6.041320| 5.991464| 11.520426|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x10 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x10,benchmark.png)
![](figures/rowOrderStats,double,1000x10,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|      uq|     max|
|:-------------|-------:|--------:|--------:|--------:|-------:|-------:|
|colOrderStats | 668.417| 674.3215| 679.3605| 677.2995| 682.368| 720.931|
|rowOrderStats | 689.461| 695.6550| 702.6559| 699.2320| 707.450| 757.694|


|expr          |      min|       lq|    mean|   median|       uq|      max|
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.031483| 1.031637| 1.03429| 1.032382| 1.036757| 1.050994|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768272 41.1    1442291 77.1  1442291  77.1
Vcells 1097594  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768265 41.1    1442291 77.1  1442291  77.1
Vcells 1107700  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|        mean|      median|          uq|        max|
|:--|:--------------|----------:|----------:|-----------:|-----------:|-----------:|----------:|
|1  |colOrderStats  |   0.704549|   0.711268|   0.7287103|   0.7253555|   0.7417125|   0.813084|
|3  |rowQ(t(X))     |   0.951710|   0.965290|   1.0096335|   0.9802535|   1.0617260|   1.094947|
|2  |apply+quantile | 242.923261| 248.171204| 255.3149540| 252.7139060| 259.7305895| 402.237072|


|   |expr           |        min|        lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|---------:|----------:|----------:|----------:|----------:|
|1  |colOrderStats  |   1.000000|   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowQ(t(X))     |   1.350807|   1.35714|   1.385507|   1.351411|   1.431452|   1.346659|
|2  |apply+quantile | 344.792571| 348.91378| 350.365517| 348.400069| 350.176908| 494.705433|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|          lq|        mean|      median|          uq|        max|
|:--|:--------------|----------:|-----------:|-----------:|-----------:|-----------:|----------:|
|1  |rowOrderStats  |   0.707347|   0.7155770|   0.7483681|   0.7297980|   0.7860275|   0.860300|
|3  |rowQ           |   0.878659|   0.8926375|   0.9231706|   0.9354115|   0.9482865|   0.974962|
|2  |apply+quantile | 243.952040| 250.3683625| 256.9844948| 253.8544175| 260.6032040| 410.451545|


|   |expr           |       min|         lq|       mean|    median|         uq|        max|
|:--|:--------------|---------:|----------:|----------:|---------:|----------:|----------:|
|1  |rowOrderStats  |   1.00000|   1.000000|   1.000000|   1.00000|   1.000000|   1.000000|
|3  |rowQ           |   1.24219|   1.247437|   1.233578|   1.28174|   1.206429|   1.133281|
|2  |apply+quantile | 344.88312| 349.883189| 343.393185| 347.84203| 331.544639| 477.102807|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+10x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,10x1000,benchmark.png)
![](figures/rowOrderStats,double,10x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|   median|       uq|     max|
|:-------------|-------:|-------:|--------:|--------:|--------:|-------:|
|colOrderStats | 704.549| 711.268| 728.7103| 725.3555| 741.7125| 813.084|
|rowOrderStats | 707.347| 715.577| 748.3681| 729.7980| 786.0275| 860.300|


|expr          |      min|       lq|     mean|   median|       uq|     max|
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowOrderStats | 1.003971| 1.006058| 1.026976| 1.006125| 1.059747| 1.05807|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768306 41.1    1442291 77.1  1442291  77.1
Vcells 1098748  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768299 41.1    1442291 77.1  1442291  77.1
Vcells 1198854  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|        lq|       mean|     median|        uq|        max|
|:--|:--------------|----------:|---------:|----------:|----------:|---------:|----------:|
|1  |colOrderStats  |   7.422024|   7.46435|   7.542806|   7.537932|   7.57770|   7.849143|
|3  |rowQ(t(X))     |   9.887441|  10.22550|  10.788134|  10.291486|  10.50436|  33.626239|
|2  |apply+quantile | 262.766363| 267.26089| 275.516852| 271.310292| 275.74673| 430.064039|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ(t(X))     |  1.332176|  1.369911|  1.430255|  1.365293|  1.386221|  4.284065|
|2  |apply+quantile | 35.403599| 35.804979| 36.527105| 35.992671| 36.389238| 54.791210|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |        min|         lq|       mean|     median|         uq|        max|
|:--|:--------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowOrderStats  |   7.559830|   7.581339|   7.754665|   7.622255|   8.025867|   8.345178|
|3  |rowQ           |   9.142714|   9.207705|   9.348409|   9.262130|   9.305946|  17.832830|
|2  |apply+quantile | 262.786317| 268.281004| 278.401924| 272.964216| 277.852208| 427.986582|


|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowQ           |  1.209381|  1.214522|  1.205521|  1.215143|  1.159494|  2.136902|
|2  |apply+quantile | 34.760877| 35.387021| 35.901219| 35.811478| 34.619588| 51.285495|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+100x1000 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,100x1000,benchmark.png)
![](figures/rowOrderStats,double,100x1000,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 7.422024| 7.464350| 7.542806| 7.537932| 7.577700| 7.849143|
|rowOrderStats | 7.559830| 7.581339| 7.754665| 7.622255| 8.025867| 8.345178|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.018567| 1.015673| 1.028088| 1.011187| 1.059143| 1.063196|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768342 41.1    1442291 77.1  1442291  77.1
Vcells 1098772  8.4    2720218 20.8 46816319 357.2
> probs <- 0.3
> which <- round(probs * nrow(X))
> colStats <- microbenchmark(colOrderStats = colOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), `rowQ(t(X))` = rowQ(t(X), which = which), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  768335 41.1    1442291 77.1  1442291  77.1
Vcells 1198878  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowOrderStats = rowOrderStats(X, 
+     which = which, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1, FUN = quantile, probs = probs, na.rm = FALSE, 
+     type = 3), rowQ = rowQ(X, which = which), unit = "ms")
```


_Table: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|        max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colOrderStats  |  7.631198|  7.661613|  7.703938|  7.684685|  7.745951|   8.142279|
|3  |rowQ(t(X))     | 10.215910| 10.349074| 10.886711| 10.392943| 10.841669|  15.378282|
|2  |apply+quantile | 41.942935| 42.216831| 46.053649| 46.344009| 46.875141| 177.400053|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ(t(X))     | 1.338703| 1.350770| 1.413136| 1.352423| 1.399656|  1.888695|
|2  |apply+quantile | 5.496245| 5.510175| 5.977936| 6.030697| 6.051567| 21.787518|
_Table: Benchmarking of rowOrderStats(), apply+quantile() and rowQ() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|      mean|    median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowOrderStats  |  7.923698|  7.959344|  8.222280|  7.988342|  8.555843|  12.40817|
|3  |rowQ           |  9.633654|  9.698602|  9.967573|  9.740778|  9.793852|  14.22089|
|2  |apply+quantile | 42.427376| 42.754582| 46.486602| 45.257609| 47.464876| 177.94056|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowOrderStats  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowQ           | 1.215803| 1.218518| 1.212264| 1.219374| 1.144698|  1.146091|
|2  |apply+quantile | 5.354492| 5.371622| 5.653736| 5.665457| 5.547657| 14.340602|
_Figure: Benchmarking of colOrderStats(), apply+quantile() and rowQ(t(X))() on double+1000x100 data  as well as rowOrderStats(), apply+quantile() and rowQ() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colOrderStats,double,1000x100,benchmark.png)
![](figures/rowOrderStats,double,1000x100,benchmark.png)
_Table: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|       max|
|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colOrderStats | 7.631198| 7.661613| 7.703938| 7.684685| 7.745951|  8.142279|
|rowOrderStats | 7.923698| 7.959344| 8.222280| 7.988342| 8.555843| 12.408165|


|expr          |      min|      lq|     mean|   median|       uq|      max|
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colOrderStats | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowOrderStats | 1.038329| 1.03886| 1.067283| 1.039515| 1.104557| 1.523918|
_Figure: Benchmarking of colOrderStats() and rowOrderStats() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colOrderStats_vs_rowOrderStats,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.1         magrittr_1.5        BiocGenerics_0.16.0
 [4] MASS_7.3-44         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.11.0      stringr_1.0.0       highr_0.5.1        
[10] plyr_1.8.3          tools_3.2.2         parallel_3.2.2     
[13] grid_3.2.2          Biobase_2.30.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-3     mime_0.4            labeling_0.3       
[22] stringi_1.0-1       scales_0.3.0        proto_0.3-10       
```
Total processing time was 4.69 mins.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:46:41 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



