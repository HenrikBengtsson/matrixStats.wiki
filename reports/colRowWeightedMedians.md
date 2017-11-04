





[matrixStats]: Benchmark report

---------------------------------------



# colWeightedMedians() and rowWeightedMedians() benchmarks

This report benchmark the performance of colWeightedMedians() and rowWeightedMedians() against alternative methods.

## Alternative methods

* apply() + weightedMedian()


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
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744031 146.6    4703850 251.3  4703850 251.3
Vcells 3707465  28.3    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2743751 146.6    4703850 251.3  4703850 251.3
Vcells 3706930  28.3    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.042245| 0.044124| 0.0491546| 0.0460075| 0.0482210| 0.277980|
|1  |colWeightedMedians   | 0.051866| 0.053609| 0.0583696| 0.0551435| 0.0574955| 0.280555|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians   | 1.227743| 1.214962| 1.187471| 1.198576| 1.192333| 1.009263|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.042160| 0.0448860| 0.0487734| 0.0468125| 0.0498590| 0.144765|
|1  |rowWeightedMedians   | 0.051262| 0.0533025| 0.0607464| 0.0571635| 0.0600525| 0.366623|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.215892| 1.187508| 1.245483| 1.221116| 1.204446| 2.532539|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x10,benchmark.png)
![](figures/rowWeightedMedians,10x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colWeightedMedians | 51.866| 53.6090| 58.36965| 55.1435| 57.4955| 280.555|
|2  |rowWeightedMedians | 51.262| 53.3025| 60.74642| 57.1635| 60.0525| 366.623|


|   |expr               |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians | 0.9883546| 0.9942827| 1.040719| 1.036632| 1.044473| 1.306778|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2742672 146.5    4703850 251.3  4703850 251.3
Vcells 3322676  25.4    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2742660 146.5    4703850 251.3  4703850 251.3
Vcells 3332709  25.5    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |apply+weigthedMedian | 0.676059| 0.7449915| 0.8012962| 0.8119245| 0.851497| 1.168495|
|1  |colWeightedMedians   | 0.726289| 0.7912560| 0.8976910| 0.8303080| 0.902570| 5.510514|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colWeightedMedians   | 1.074298| 1.062101| 1.120299| 1.022642| 1.05998| 4.715907|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.672376| 0.6900625| 0.7672019| 0.7412795| 0.8232800| 1.455833|
|1  |rowWeightedMedians   | 0.724040| 0.7494315| 0.8758155| 0.8184030| 0.8949485| 5.260562|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.076838| 1.086034| 1.141571| 1.104041| 1.087052| 3.613438|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x100,benchmark.png)
![](figures/rowWeightedMedians,100x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowWeightedMedians | 724.040| 749.4315| 875.8155| 818.403| 894.9485| 5260.562|
|1  |colWeightedMedians | 726.289| 791.2560| 897.6910| 830.308| 902.5700| 5510.514|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colWeightedMedians | 1.003106| 1.055808| 1.024977| 1.014547| 1.008516| 1.047514|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744060 146.6    4703850 251.3  4703850 251.3
Vcells 3327467  25.4    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744054 146.6    4703850 251.3  4703850 251.3
Vcells 3337510  25.5    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|        uq|      max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.606561| 0.621669| 0.6986408| 0.634772| 0.7042725| 3.230626|
|1  |colWeightedMedians   | 0.624654| 0.636499| 0.6934730| 0.657052| 0.7620110| 0.969129|


|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colWeightedMedians   | 1.029829| 1.023855| 0.9926031| 1.035099| 1.081983| 0.2999818|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |apply+weigthedMedian | 0.607979| 0.6226600| 0.6783754| 0.6599450| 0.7222890| 0.848115|
|1  |rowWeightedMedians   | 0.629870| 0.6500845| 0.7429527| 0.6901555| 0.7793625| 3.261065|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.036006| 1.044044| 1.095194| 1.045777| 1.079017| 3.845074|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x10 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x10,benchmark.png)
![](figures/rowWeightedMedians,1000x10,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 624.654| 636.4990| 693.4730| 657.0520| 762.0110|  969.129|
|2  |rowWeightedMedians | 629.870| 650.0845| 742.9527| 690.1555| 779.3625| 3261.065|


|   |expr               |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowWeightedMedians | 1.00835| 1.021344| 1.071351| 1.050382| 1.022771| 3.364944|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744167 146.6    4703850 251.3  4703850 251.3
Vcells 3327221  25.4    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744161 146.6    4703850 251.3  4703850 251.3
Vcells 3337264  25.5    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 2.419653| 2.590805| 2.803733| 2.737059| 2.878315| 5.009734|
|1  |colWeightedMedians   | 2.778685| 3.050857| 3.234122| 3.192602| 3.348486| 5.788710|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colWeightedMedians   | 1.148382| 1.177571| 1.153506| 1.166435| 1.16335| 1.155493|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 2.418433| 2.638389| 2.857776| 2.762694| 2.895669| 5.415002|
|1  |rowWeightedMedians   | 2.868522| 3.095037| 3.369868| 3.250428| 3.386200| 5.656529|


|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowWeightedMedians   | 1.186108| 1.173078| 1.179193| 1.176543| 1.169402| 1.044603|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 10x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,10x1000,benchmark.png)
![](figures/rowWeightedMedians,10x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 2.778685| 3.050857| 3.234122| 3.192602| 3.348486| 5.788710|
|2  |rowWeightedMedians | 2.868522| 3.095037| 3.369868| 3.250428| 3.386200| 5.656529|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians | 1.032331| 1.014481| 1.041973| 1.018112| 1.011263| 0.9771657|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744281 146.6    4703850 251.3  4703850 251.3
Vcells 3327771  25.4    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744269 146.6    4703850 251.3  4703850 251.3
Vcells 3427804  26.2    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 6.611544| 6.757348| 7.586665| 6.921542| 7.552532| 13.20526|
|1  |colWeightedMedians   | 7.080323| 7.248291| 8.139158| 7.487266| 7.966787| 13.66102|


|   |expr                 |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colWeightedMedians   | 1.070903| 1.072653| 1.072824| 1.081734| 1.05485| 1.034514|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 6.749100| 6.962986|  7.952623| 7.377853| 7.892010|  14.06639|
|1  |rowWeightedMedians   | 7.131434| 7.358361| 10.339574| 7.627677| 8.351975| 210.74692|


|   |expr                 |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowWeightedMedians   | 1.05665| 1.056782| 1.300146| 1.033861| 1.058282| 14.98231|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 100x1000 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,100x1000,benchmark.png)
![](figures/rowWeightedMedians,100x1000,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 7.080323| 7.248291|  8.139158| 7.487266| 7.966787|  13.66102|
|2  |rowWeightedMedians | 7.131434| 7.358361| 10.339574| 7.627677| 8.351975| 210.74692|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowWeightedMedians | 1.007219| 1.015186| 1.270349| 1.018753| 1.048349| 15.42688|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> w <- runif(nrow(X))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744391 146.6    4703850 251.3  4703850 251.3
Vcells 3329282  25.5    6324435  48.3  6324435  48.3
> colStats <- microbenchmark(colWeightedMedians = colWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 2L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2744379 146.6    4703850 251.3  4703850 251.3
Vcells 3429315  26.2    6324435  48.3  6324435  48.3
> rowStats <- microbenchmark(rowWeightedMedians = rowWeightedMedians(X, w = w, na.rm = FALSE), `apply+weigthedMedian` = apply(X, 
+     MARGIN = 1L, FUN = weightedMedian, w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 5.911817| 6.054392| 6.546026| 6.138960| 6.523989|  9.422332|
|1  |colWeightedMedians   | 6.009666| 6.125189| 6.508474| 6.188337| 6.446720| 10.195345|


|   |expr                 |      min|       lq|      mean|   median|        uq|     max|
|:--|:--------------------|--------:|--------:|---------:|--------:|---------:|-------:|
|2  |apply+weigthedMedian | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.00000|
|1  |colWeightedMedians   | 1.016551| 1.011693| 0.9942634| 1.008043| 0.9881562| 1.08204|
_Table: Benchmarking of rowWeightedMedians() and apply+weigthedMedian() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                 |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |apply+weigthedMedian | 5.948358| 6.119921| 6.696161| 6.235786| 6.724629| 10.35397|
|1  |rowWeightedMedians   | 6.042995| 6.181548| 6.591437| 6.280135| 6.465522| 10.02613|


|   |expr                 |     min|      lq|      mean|   median|       uq|       max|
|:--|:--------------------|-------:|-------:|---------:|--------:|--------:|---------:|
|2  |apply+weigthedMedian | 1.00000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |rowWeightedMedians   | 1.01591| 1.01007| 0.9843607| 1.007112| 0.961469| 0.9683374|
_Figure: Benchmarking of colWeightedMedians() and apply+weigthedMedian() on 1000x100 data  as well as rowWeightedMedians() and apply+weigthedMedian() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colWeightedMedians,1000x100,benchmark.png)
![](figures/rowWeightedMedians,1000x100,benchmark.png)
_Table: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colWeightedMedians | 6.009666| 6.125189| 6.508474| 6.188337| 6.446720| 10.19534|
|2  |rowWeightedMedians | 6.042995| 6.181548| 6.591437| 6.280135| 6.465522| 10.02613|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colWeightedMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowWeightedMedians | 1.005546| 1.009201| 1.012747| 1.014834| 1.002916| 0.9834031|
_Figure: Benchmarking of colWeightedMedians() and rowWeightedMedians() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colWeightedMedians_vs_rowWeightedMedians,1000x100,benchmark.png)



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
 [1] genefilter_1.58.1    zoo_1.8-0            clisymbols_1.2.0     memuse_3.0-1         splines_3.4.2       
 [6] lattice_0.20-35      colorspace_1.3-2     stats4_3.4.2         base64enc_0.1-4      blob_1.1.0          
[11] XML_3.98-1.9         survival_2.41-3      rlang_0.1.2          DBI_0.7              BiocGenerics_0.22.1 
[16] bit64_0.9-7          multcomp_1.4-7       prompt_1.0.0         R.cache_0.12.0       plyr_1.8.4          
[21] munsell_0.4.3        gtable_0.2.0         mvtnorm_1.0-6        codetools_0.2-15     memoise_1.1.0       
[26] labeling_0.3         Biobase_2.36.2       IRanges_2.10.5       Cairo_1.5-9          parallel_3.4.2      
[31] markdown_0.8.1       AnnotationDbi_1.38.2 highr_0.6.1          TH.data_1.0-8        Rcpp_0.12.13        
[36] xtable_1.8-2         scales_0.5.0         S4Vectors_0.14.7     annotate_1.54.0      mime_0.5.1          
[41] R.rsp_0.41.0-9000    bit_1.1-12           digest_0.6.12        grid_3.4.2           tools_3.4.2         
[46] bitops_1.0-6         sandwich_2.4-0       lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4        
[51] RSQLite_2.0          crayon_1.3.4         MASS_7.3-47          Matrix_1.2-11        compiler_3.4.2      
```
Total processing time was 16.13 secs.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:29:28 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



