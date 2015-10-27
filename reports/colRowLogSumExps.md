





[matrixStats]: Benchmark report

---------------------------------------



# colLogSumExps() and rowLogSumExps() benchmarks

This report benchmark the performance of colLogSumExps() and rowLogSumExps() against alternative methods.

## Alternative methods

* apply() + matrixStats::logSumExp()
* apply() + logSumExp0()

where

```r
> logSumExp0 <- function(lx, ...) {
+     iMax <- which.max(lx)
+     log1p(sum(exp(lx[-iMax] - lx[iMax]))) + lx[iMax]
+ }
```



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
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614633 32.9    1168576 62.5  1168576  62.5
Vcells 940183  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613856 32.8    1168576 62.5  1168576  62.5
Vcells 938322  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|        uq|      max|
|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colLogSumExps    | 0.021603| 0.0231835| 0.0253809| 0.0240860| 0.0246865| 0.157689|
|apply+logSumExp  | 0.151455| 0.1551380| 0.1598627| 0.1564030| 0.1589130| 0.296541|
|apply+logSumExp0 | 0.183373| 0.1891535| 0.1934301| 0.1908005| 0.1932685| 0.339828|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+logSumExp  | 7.010832| 6.691742| 6.298555| 6.493523| 6.437243| 1.880543|
|apply+logSumExp0 | 8.488312| 8.158971| 7.621101| 7.921635| 7.828915| 2.155052|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|    median|        uq|      max|
|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowLogSumExps    | 0.019093| 0.0208515| 0.0237651| 0.0216225| 0.0223355| 0.197662|
|apply+logSumExp  | 0.152193| 0.1545265| 0.1576119| 0.1561380| 0.1583850| 0.182673|
|apply+logSumExp0 | 0.183964| 0.1883550| 0.1931197| 0.1910675| 0.1938320| 0.314480|


|expr             |      min|       lq|     mean|   median|       uq|       max|
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|apply+logSumExp  | 7.971141| 7.410810| 6.632074| 7.221089| 7.091178| 0.9241685|
|apply+logSumExp0 | 9.635154| 9.033163| 8.126189| 8.836513| 8.678203| 1.5909988|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x10 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x10,benchmark.png)
![](figures/rowLogSumExps,10x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowLogSumExps | 19.093| 20.8515| 23.76510| 21.6225| 22.3355| 197.662|
|1  |colLogSumExps | 21.603| 23.1835| 25.38086| 24.0860| 24.6865| 157.689|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colLogSumExps | 1.131462| 1.111838| 1.067989| 1.113932| 1.105258| 0.7977709|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613997 32.8    1168576 62.5  1168576  62.5
Vcells 939582  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613991 32.8    1168576 62.5  1168576  62.5
Vcells 949625  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |     min|       lq|      mean|    median|       uq|      max|
|:----------------|-------:|--------:|---------:|---------:|--------:|--------:|
|colLogSumExps    | 0.53781| 0.541286| 0.5487394| 0.5458045| 0.554663| 0.610999|
|apply+logSumExp  | 1.99801| 2.012726| 2.0863514| 2.0191425| 2.026072| 8.504148|
|apply+logSumExp0 | 2.78179| 2.801223| 3.0078718| 2.8115415| 2.825816| 9.261298|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+logSumExp  | 3.715085| 3.718414| 3.802081| 3.699388| 3.652797| 13.91843|
|apply+logSumExp0 | 5.172440| 5.175125| 5.481421| 5.151188| 5.094653| 15.15763|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|   median|       uq|      max|
|:----------------|--------:|--------:|---------:|--------:|--------:|--------:|
|rowLogSumExps    | 0.567474| 0.570313| 0.5776429| 0.574467| 0.582923| 0.618946|
|apply+logSumExp  | 2.002817| 2.024388| 2.1045263| 2.030863| 2.045299| 8.507529|
|apply+logSumExp0 | 2.791393| 2.812642| 3.0206397| 2.825814| 2.843703| 9.339817|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+logSumExp  | 3.529355| 3.549609| 3.643300| 3.535213| 3.508695| 13.74519|
|apply+logSumExp0 | 4.918979| 4.931751| 5.229251| 4.919019| 4.878351| 15.08987|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x100 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x100,benchmark.png)
![](figures/rowLogSumExps,100x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|      lq|     mean|   median|      uq|     max|
|:-------------|-------:|-------:|--------:|--------:|-------:|-------:|
|colLogSumExps | 537.810| 541.286| 548.7394| 545.8045| 554.663| 610.999|
|rowLogSumExps | 567.474| 570.313| 577.6429| 574.4670| 582.923| 618.946|


|expr          |      min|       lq|     mean|   median|      uq|      max|
|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowLogSumExps | 1.055157| 1.053626| 1.052673| 1.052514| 1.05095| 1.013007|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614029 32.8    1168576 62.5  1168576  62.5
Vcells 940064  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614023 32.8    1168576 62.5  1168576  62.5
Vcells 950107  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|       lq|      mean|   median|       uq|      max|
|:----------------|--------:|--------:|---------:|--------:|--------:|--------:|
|colLogSumExps    | 0.528507| 0.531909| 0.5381506| 0.535726| 0.543712| 0.571321|
|apply+logSumExp  | 1.116867| 1.124554| 1.2057342| 1.130818| 1.135862| 4.781904|
|apply+logSumExp0 | 1.621274| 1.647577| 1.6988239| 1.661862| 1.671389| 5.333900|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+logSumExp  | 2.113249| 2.114186| 2.240515| 2.110813| 2.089087| 8.369908|
|apply+logSumExp0 | 3.067649| 3.097479| 3.156782| 3.102074| 3.074034| 9.336082|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |      min|        lq|      mean|   median|       uq|      max|
|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowLogSumExps    | 0.543526| 0.5466415| 0.5526587| 0.549705| 0.558092| 0.645064|
|apply+logSumExp  | 1.120663| 1.1262125| 1.1326952| 1.133393| 1.137784| 1.154842|
|apply+logSumExp0 | 1.619922| 1.6489570| 1.8105173| 1.665117| 1.677660| 5.322782|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+logSumExp  | 2.061839| 2.060240| 2.049538| 2.061821| 2.038702| 1.790275|
|apply+logSumExp0 | 2.980395| 3.016524| 3.276013| 3.029110| 3.006064| 8.251556|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x10 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x10,benchmark.png)
![](figures/rowLogSumExps,1000x10,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|  median|      uq|     max|
|:-------------|-------:|--------:|--------:|-------:|-------:|-------:|
|colLogSumExps | 528.507| 531.9090| 538.1506| 535.726| 543.712| 571.321|
|rowLogSumExps | 543.526| 546.6415| 552.6587| 549.705| 558.092| 645.064|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowLogSumExps | 1.028418| 1.027697| 1.026959| 1.026094| 1.026448| 1.129074|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614068 32.8    1168576 62.5  1168576  62.5
Vcells 940760  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614062 32.8    1168576 62.5  1168576  62.5
Vcells 950803  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|        lq|       mean|     median|         uq|      max|
|:----------------|---------:|---------:|----------:|----------:|----------:|--------:|
|colLogSumExps    |  0.614541|  0.627925|  0.6411312|  0.6382155|  0.6526345|  0.68226|
|apply+logSumExp  | 10.165077| 10.292171| 10.6912392| 10.3507490| 10.4256750| 14.14527|
|apply+logSumExp0 | 13.432925| 13.655556| 13.9077876| 13.7141940| 13.8159630| 17.94375|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+logSumExp  | 16.54093| 16.39076| 16.67559| 16.21827| 15.97475| 20.73296|
|apply+logSumExp0 | 21.85847| 21.74711| 21.69258| 21.48834| 21.16953| 26.30046|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|         lq|       mean|     median|        uq|      max|
|:----------------|---------:|----------:|----------:|----------:|---------:|--------:|
|rowLogSumExps    |  0.631772|  0.6471955|  0.6595471|  0.6549455|  0.669628|  0.76469|
|apply+logSumExp  | 10.123423| 10.3358325| 10.5357388| 10.3905285| 10.448621| 14.19012|
|apply+logSumExp0 | 13.484901| 13.6888880| 14.1188448| 13.7544700| 13.847625| 17.44599|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowLogSumExps    |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+logSumExp  | 16.02386| 15.97019| 15.97420| 15.86472| 15.60362| 18.55669|
|apply+logSumExp0 | 21.34457| 21.15109| 21.40688| 21.00094| 20.67958| 22.81446|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 10x1000 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,10x1000,benchmark.png)
![](figures/rowLogSumExps,10x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |     min|       lq|     mean|   median|       uq|    max|
|:-------------|-------:|--------:|--------:|--------:|--------:|------:|
|colLogSumExps | 614.541| 627.9250| 641.1312| 638.2155| 652.6345| 682.26|
|rowLogSumExps | 631.772| 647.1955| 659.5471| 654.9455| 669.6280| 764.69|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowLogSumExps | 1.028039| 1.030689| 1.028724| 1.026214| 1.026038| 1.120819|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614102 32.8    1168576 62.5  1168576  62.5
Vcells 941215  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614096 32.8    1168576 62.5  1168576  62.5
Vcells 1041258  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|       lq|     mean|    median|       uq|        max|
|:----------------|---------:|--------:|--------:|---------:|--------:|----------:|
|colLogSumExps    |  5.208969|  5.27681|  5.32326|  5.305859|  5.32944|   5.793645|
|apply+logSumExp  | 19.595961| 19.76349| 22.02134| 19.852334| 19.99666| 127.453575|
|apply+logSumExp0 | 27.612143| 27.77798| 30.23189| 28.222643| 33.12762|  35.032250|


|expr             |      min|       lq|     mean|   median|       uq|       max|
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|apply+logSumExp  | 3.761965| 3.745348| 4.136814| 3.741587| 3.752113| 21.998858|
|apply+logSumExp0 | 5.300885| 5.264162| 5.679205| 5.319147| 6.215965|  6.046668|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|       lq|      mean|    median|        uq|        max|
|:----------------|---------:|--------:|---------:|---------:|---------:|----------:|
|rowLogSumExps    |  5.569532|  5.60410|  5.934932|  5.836316|  6.275322|   6.501856|
|apply+logSumExp  | 19.732580| 19.96933| 22.699410| 20.450412| 21.534285| 129.363385|
|apply+logSumExp0 | 27.659448| 28.50522| 31.130280| 29.704771| 34.012470|  35.983741|


|expr             |      min|       lq|     mean|   median|       uq|      max|
|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+logSumExp  | 3.542951| 3.563343| 3.824713| 3.503994| 3.431582| 19.89638|
|apply+logSumExp0 | 4.966207| 5.086494| 5.245264| 5.089645| 5.420035|  5.53438|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 100x1000 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,100x1000,benchmark.png)
![](figures/rowLogSumExps,100x1000,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|      lq|     mean|   median|       uq|      max|
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colLogSumExps | 5.208969| 5.27681| 5.323260| 5.305859| 5.329440| 5.793645|
|rowLogSumExps | 5.569532| 5.60410| 5.934932| 5.836316| 6.275322| 6.501856|


|expr          |     min|       lq|     mean|   median|       uq|      max|
|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowLogSumExps | 1.06922| 1.062024| 1.114905| 1.099976| 1.177482| 1.122239|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 614138 32.8    1168576 62.5  1168576  62.5
Vcells 941762  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colLogSumExps = colLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 2, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 2, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  614132 32.8    1168576 62.5  1168576  62.5
Vcells 1041805  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowLogSumExps = rowLogSumExps(X, 
+     na.rm = FALSE), `apply+logSumExp` = apply(X, MARGIN = 1, 
+     FUN = logSumExp, na.rm = FALSE), `apply+logSumExp0` = apply(X, 
+     MARGIN = 1, FUN = logSumExp0, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|        lq|      mean|    median|        uq|        max|
|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|colLogSumExps    |  5.094241|  5.127231|  5.149472|  5.145942|  5.165262|   5.290323|
|apply+logSumExp  | 10.676341| 10.750725| 12.494299| 10.794116| 10.857347| 116.830888|
|apply+logSumExp0 | 15.933569| 16.054634| 17.428110| 16.178849| 19.493558|  19.978814|


|expr             |      min|       lq|     mean|   median|       uq|       max|
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|apply+logSumExp  | 2.095767| 2.096789| 2.426326| 2.097598| 2.101993| 22.083886|
|apply+logSumExp0 | 3.127761| 3.131248| 3.384446| 3.144002| 3.773972|  3.776483|
_Table: Benchmarking of rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr             |       min|        lq|      mean|    median|        uq|       max|
|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowLogSumExps    |  5.373227|  5.392285|  5.480558|  5.417395|  5.545685|   5.81343|
|apply+logSumExp  | 11.050054| 11.120223| 11.939836| 11.241997| 11.390833|  14.91490|
|apply+logSumExp0 | 16.306695| 16.515613| 18.951227| 16.629658| 19.893396| 122.50503|


|expr             |      min|       lq|     mean|   median|       uq|       max|
|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowLogSumExps    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|apply+logSumExp  | 2.056502| 2.062247| 2.178580| 2.075166| 2.053999|  2.565593|
|apply+logSumExp0 | 3.034805| 3.062823| 3.457901| 3.069678| 3.587185| 21.072763|
_Figure: Benchmarking of colLogSumExps(), apply+logSumExp() and apply+logSumExp0() on 1000x100 data  as well as rowLogSumExps(), apply+logSumExp() and apply+logSumExp0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colLogSumExps,1000x100,benchmark.png)
![](figures/rowLogSumExps,1000x100,benchmark.png)
_Table: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colLogSumExps | 5.094241| 5.127231| 5.149472| 5.145942| 5.165262| 5.290323|
|rowLogSumExps | 5.373227| 5.392285| 5.480558| 5.417395| 5.545685| 5.813430|


|expr          |      min|       lq|     mean|   median|      uq|     max|
|:-------------|--------:|--------:|--------:|--------:|-------:|-------:|
|colLogSumExps | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|rowLogSumExps | 1.054765| 1.051695| 1.064295| 1.052751| 1.07365| 1.09888|
_Figure: Benchmarking of colLogSumExps() and rowLogSumExps() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colLogSumExps_vs_rowLogSumExps,1000x100,benchmark.png)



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
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 35.95 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colLogSumExps')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:34:57 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



