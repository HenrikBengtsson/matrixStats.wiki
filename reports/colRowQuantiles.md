





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks

This report benchmark the performance of colQuantiles() and rowQuantiles() against alternative methods.

## Alternative methods

* apply() + quantile()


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
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783277 95.3    3205452 171.2  3205452 171.2
Vcells 3646762 27.9    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783236 95.3    3205452 171.2  3205452 171.2
Vcells 3647113 27.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles   | 0.314971| 0.3518075| 0.4096444| 0.3780950| 0.4037755| 0.889860|
|2  |apply+quantile | 0.804551| 0.9082895| 0.9822402| 0.9662445| 1.0304470| 1.394091|


|   |expr           |      min|      lq|     mean|  median|      uq|      max|
|:--|:--------------|--------:|-------:|--------:|-------:|-------:|--------:|
|1  |colQuantiles   | 1.000000| 1.00000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |apply+quantile | 2.554365| 2.58178| 2.397787| 2.55556| 2.55203| 1.566641|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowQuantiles   | 0.325368| 0.3460195| 0.3821991| 0.3657355| 0.396930| 0.895567|
|2  |apply+quantile | 0.837374| 0.8949215| 0.9523779| 0.9315040| 0.992543| 1.365364|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |apply+quantile | 2.573621| 2.586333| 2.491837| 2.546934| 2.500549| 1.52458|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x10,benchmark.png)
![](figures/rowQuantiles,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowQuantiles | 325.368| 346.0195| 382.1991| 365.7355| 396.9300| 895.567|
|1  |colQuantiles | 314.971| 351.8075| 409.6444| 378.0950| 403.7755| 889.860|


|   |expr         |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowQuantiles | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colQuantiles | 0.9680454| 1.016727| 1.071809| 1.033794| 1.017246| 0.9936275|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1782591 95.3    3205452 171.2  3205452 171.2
Vcells 3264602 25.0    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1782585 95.3    3205452 171.2  3205452 171.2
Vcells 3274645 25.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|      mean|   median|       uq|        max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|----------:|
|1  |colQuantiles   | 2.473564| 2.650787|  3.041999| 2.760810| 3.030377|   8.084812|
|2  |apply+quantile | 8.209102| 8.712217| 10.798482| 8.935002| 9.532941| 158.320570|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colQuantiles   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|2  |apply+quantile | 3.318734| 3.286653| 3.549798| 3.23637| 3.145794| 19.58247|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles   | 2.514999| 2.628861| 2.891375| 2.708095| 2.846154|  7.535185|
|2  |apply+quantile | 8.355541| 8.717304| 9.461747| 9.000633| 9.656104| 17.026558|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 3.322284| 3.316001| 3.272404| 3.323603| 3.392685| 2.259607|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x100,benchmark.png)
![](figures/rowQuantiles,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowQuantiles | 2.514999| 2.628861| 2.891375| 2.708095| 2.846154| 7.535185|
|1  |colQuantiles | 2.473564| 2.650787| 3.041999| 2.760810| 3.030377| 8.084812|


|   |expr         |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowQuantiles | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colQuantiles | 0.9835248| 1.008341| 1.052094| 1.019465| 1.064727| 1.072941|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783985 95.3    3205452 171.2  3205452 171.2
Vcells 3268494 25.0    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1783979 95.3    3205452 171.2  3205452 171.2
Vcells 3278537 25.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles   | 0.914991| 0.987555| 1.183961| 1.042604| 1.130545| 4.064222|
|2  |apply+quantile | 1.313222| 1.418918| 1.552043| 1.489500| 1.584722| 4.712317|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colQuantiles   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 1.435229| 1.436799| 1.31089| 1.428634| 1.401733| 1.159463|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles   | 0.942583| 1.004094| 1.231146| 1.077352| 1.128707| 4.277052|
|2  |apply+quantile | 1.334928| 1.438941| 1.544343| 1.514406| 1.598577| 2.502789|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |apply+quantile | 1.416244| 1.433073| 1.254394| 1.405674| 1.416291| 0.5851668|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x10 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x10,benchmark.png)
![](figures/rowQuantiles,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles | 914.991|  987.555| 1183.961| 1042.604| 1130.545| 4064.222|
|2  |rowQuantiles | 942.583| 1004.095| 1231.147| 1077.352| 1128.707| 4277.052|


|   |expr         |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colQuantiles | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowQuantiles | 1.030156| 1.016748| 1.039854| 1.033328| 0.9983738| 1.052367|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784097 95.3    3205452 171.2  3205452 171.2
Vcells 3269158 25.0    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784091 95.3    3205452 171.2  3205452 171.2
Vcells 3279201 25.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles   | 17.40626| 18.40797| 19.71016| 18.88580| 20.08138|  38.62993|
|2  |apply+quantile | 78.87455| 84.18102| 87.57525| 87.42161| 90.75170| 103.66103|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 4.531391| 4.573075| 4.443152| 4.628959| 4.519197| 2.683438|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles   | 16.79278| 18.40516| 19.73566| 19.08451| 20.71456|  25.04151|
|2  |apply+quantile | 77.00379| 82.03227| 86.63631| 85.24166| 87.48065| 242.26018|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 4.58553| 4.457026| 4.389836| 4.466538| 4.223147| 9.674343|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 10x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,10x1000,benchmark.png)
![](figures/rowQuantiles,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles | 17.40626| 18.40797| 19.71016| 18.88580| 20.08138| 38.62993|
|2  |rowQuantiles | 16.79278| 18.40516| 19.73566| 19.08451| 20.71456| 25.04151|


|   |expr         |       min|        lq|     mean|   median|       uq|       max|
|:--|:------------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles | 0.9647553| 0.9998471| 1.001294| 1.010521| 1.031531| 0.6482413|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784204 95.3    3205452 171.2  3205452 171.2
Vcells 3269592 25.0    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784198 95.3    3205452 171.2  3205452 171.2
Vcells 3369635 25.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles   | 23.96118| 26.92201| 32.49251| 29.87295| 31.84283| 179.7418|
|2  |apply+quantile | 85.73808| 89.71142| 94.89990| 93.60944| 96.00343| 256.2584|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colQuantiles   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 3.578209| 3.332271| 2.92067| 3.133586| 3.014915| 1.425703|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles   | 23.38451| 26.14711| 29.27334| 29.52437| 31.56596|  41.25573|
|2  |apply+quantile | 85.68299| 91.55859| 97.67582| 95.08627| 98.19141| 250.17758|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 3.664091| 3.501671| 3.336682| 3.220602| 3.110674| 6.064069|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 100x1000 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,100x1000,benchmark.png)
![](figures/rowQuantiles,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowQuantiles | 23.38451| 26.14711| 29.27334| 29.52437| 31.56596|  41.25573|
|1  |colQuantiles | 23.96118| 26.92201| 32.49251| 29.87295| 31.84283| 179.74176|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowQuantiles | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colQuantiles | 1.02466| 1.029636| 1.109969| 1.011806| 1.008771| 4.356771|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784310 95.3    3205452 171.2  3205452 171.2
Vcells 3270159 25.0    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles = colQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 2L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784304 95.3    3205452 171.2  3205452 171.2
Vcells 3370202 25.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles = rowQuantiles(X, probs = probs, na.rm = FALSE), `apply+quantile` = apply(X, 
+     MARGIN = 1L, FUN = quantile, probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles   |  8.033134|  9.227248| 12.07635| 11.28285| 11.92017| 148.1685|
|2  |apply+quantile | 12.660651| 13.906400| 16.43221| 14.62212| 16.06504| 155.9749|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+quantile | 1.576054| 1.507102| 1.360694| 1.295959| 1.347719| 1.052686|
_Table: Benchmarking of rowQuantiles() and apply+quantile() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |      min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles   |  8.27761|  9.393068| 12.35755| 11.59979| 12.28541| 149.1055|
|2  |apply+quantile | 13.40697| 14.466801| 17.19138| 15.29885| 17.26826| 157.1724|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowQuantiles   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |apply+quantile | 1.619667| 1.540157| 1.391163| 1.31889| 1.405591| 1.054102|
_Figure: Benchmarking of colQuantiles() and apply+quantile() on 1000x100 data  as well as rowQuantiles() and apply+quantile() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles,1000x100,benchmark.png)
![](figures/rowQuantiles,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles | 8.033134| 9.227248| 12.07635| 11.28285| 11.92017| 148.1685|
|2  |rowQuantiles | 8.277610| 9.393068| 12.35755| 11.59979| 12.28541| 149.1055|


|   |expr         |      min|       lq|     mean|  median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |colQuantiles | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.000000|
|2  |rowQuantiles | 1.030434| 1.017971| 1.023286| 1.02809| 1.03064| 1.006324|
_Figure: Benchmarking of colQuantiles() and rowQuantiles() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_vs_rowQuantiles,1000x100,benchmark.png)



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
Total processing time was 1.05 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colQuantiles')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:17:04 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



