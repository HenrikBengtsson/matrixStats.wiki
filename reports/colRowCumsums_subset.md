





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks on subsetted computation

This report benchmark the performance of colCumsums() and rowCumsums() on subsetted computation.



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1573974 84.1    2637877 140.9  2637877 140.9
Vcells 2816869 21.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572066 84.0    2637877 140.9  2637877 140.9
Vcells 2813005 21.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.001193| 0.0013660| 0.0015696| 0.0014480| 0.0015675| 0.009847|
|2  |colCumsums(X, rows, cols) | 0.001568| 0.0016685| 0.0017928| 0.0017670| 0.0018580| 0.002796|
|3  |colCummins(X[rows, cols]) | 0.001979| 0.0022165| 0.0023690| 0.0023195| 0.0024100| 0.005338|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X, rows, cols) | 1.314334| 1.221450| 1.142202| 1.220304| 1.185327| 0.2839443|
|3  |colCummins(X[rows, cols]) | 1.658843| 1.622621| 1.509334| 1.601865| 1.537480| 0.5420940|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.001289| 0.0014605| 0.0016748| 0.001567| 0.0016955| 0.009930|
|2  |rowCumsums(X, cols, rows) | 0.001649| 0.0017810| 0.0019038| 0.001854| 0.0019880| 0.003382|
|3  |rowCumsums(X[cols, rows]) | 0.002112| 0.0023290| 0.0025055| 0.002420| 0.0025785| 0.005536|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X, cols, rows) | 1.279286| 1.219445| 1.136725| 1.183153| 1.172516| 0.3405841|
|3  |rowCumsums(X[cols, rows]) | 1.638479| 1.594659| 1.495976| 1.544352| 1.520790| 0.5575025|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|   max|
|:--|:--------------|-----:|------:|-------:|------:|------:|-----:|
|1  |colCumsums_X_S | 1.193| 1.3660| 1.56960|  1.448| 1.5675| 9.847|
|2  |rowCumsums_X_S | 1.289| 1.4605| 1.67482|  1.567| 1.6955| 9.930|


|   |expr           |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.080469| 1.06918| 1.067036| 1.082182| 1.081659| 1.008429|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1570614 83.9    2637877 140.9  2637877 140.9
Vcells 2481786 19.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1570608 83.9    2637877 140.9  2637877 140.9
Vcells 2486869 19.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.012943| 0.013780| 0.0153270| 0.0145795| 0.0160850| 0.032896|
|2  |colCumsums(X, rows, cols) | 0.015033| 0.015801| 0.0172169| 0.0168220| 0.0185865| 0.024992|
|3  |colCummins(X[rows, cols]) | 0.027651| 0.030955| 0.0324345| 0.0321365| 0.0341190| 0.039917|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X, rows, cols) | 1.161477| 1.146662| 1.123309| 1.153812| 1.155518| 0.7597276|
|3  |colCummins(X[rows, cols]) | 2.136367| 2.246372| 2.116172| 2.204225| 2.121169| 1.2134302|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.014348| 0.0145845| 0.0150512| 0.0148485| 0.0153140| 0.018096|
|2  |rowCumsums(X, cols, rows) | 0.017661| 0.0180250| 0.0188521| 0.0182385| 0.0189980| 0.038323|
|3  |rowCumsums(X[cols, rows]) | 0.029184| 0.0298105| 0.0307318| 0.0300920| 0.0310495| 0.043808|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.230903| 1.235901| 1.252530| 1.228306| 1.240564| 2.117761|
|3  |rowCumsums(X[cols, rows]) | 2.034012| 2.043985| 2.041811| 2.026602| 2.027524| 2.420866|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colCumsums_X_S | 12.943| 13.7800| 15.32698| 14.5795| 16.085| 32.896|
|2  |rowCumsums_X_S | 14.348| 14.5845| 15.05124| 14.8485| 15.314| 18.096|


|   |expr           |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCumsums_X_S | 1.108553| 1.058382| 0.9820095| 1.018451| 0.9520671| 0.5500973|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572009   84    2637877 140.9  2637877 140.9
Vcells 2486213   19    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572003 84.0    2637877 140.9  2637877 140.9
Vcells 2491296 19.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.012879| 0.0130965| 0.0135733| 0.0133620| 0.0138015| 0.018388|
|2  |colCumsums(X, rows, cols) | 0.015427| 0.0157415| 0.0165223| 0.0160255| 0.0167625| 0.032382|
|3  |colCummins(X[rows, cols]) | 0.028632| 0.0289035| 0.0302373| 0.0292275| 0.0305315| 0.051697|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X, rows, cols) | 1.197841| 1.201962| 1.217265| 1.199334| 1.214542| 1.761040|
|3  |colCummins(X[rows, cols]) | 2.223154| 2.206964| 2.227706| 2.187360| 2.212187| 2.811453|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.015734| 0.015969| 0.0166734| 0.0163270| 0.0171620| 0.021997|
|2  |rowCumsums(X, cols, rows) | 0.020688| 0.021061| 0.0222838| 0.0213025| 0.0224925| 0.049775|
|3  |rowCumsums(X[cols, rows]) | 0.030773| 0.031344| 0.0327638| 0.0322890| 0.0334175| 0.046932|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.314860| 1.318868| 1.336489| 1.304741| 1.310599| 2.262809|
|3  |rowCumsums(X[cols, rows]) | 1.955828| 1.962803| 1.965032| 1.977644| 1.947180| 2.133564|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCumsums_X_S | 12.879| 13.0965| 13.57331| 13.362| 13.8015| 18.388|
|2  |rowCumsums_X_S | 15.734| 15.9690| 16.67343| 16.327| 17.1620| 21.997|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.221679| 1.219333| 1.228398| 1.221898| 1.243488| 1.196269|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572120   84    2637877 140.9  2637877 140.9
Vcells 2486982   19    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572114 84.0    2637877 140.9  2637877 140.9
Vcells 2492065 19.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.014003| 0.0142155| 0.0146442| 0.014433| 0.0149935| 0.016783|
|2  |colCumsums(X, rows, cols) | 0.019215| 0.0195620| 0.0204484| 0.019748| 0.0205195| 0.044775|
|3  |colCummins(X[rows, cols]) | 0.029946| 0.0304685| 0.0315189| 0.030860| 0.0320380| 0.045596|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X, rows, cols) | 1.372206| 1.376103| 1.396348| 1.368253| 1.368560| 2.667878|
|3  |colCummins(X[rows, cols]) | 2.138542| 2.143330| 2.152312| 2.138156| 2.136793| 2.716797|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums_X_S            | 0.013592| 0.0139810| 0.0143715| 0.0141330| 0.014560| 0.018416|
|2  |rowCumsums(X, cols, rows) | 0.017100| 0.0175870| 0.0183417| 0.0178365| 0.018425| 0.036156|
|3  |rowCumsums(X[cols, rows]) | 0.029415| 0.0298425| 0.0306042| 0.0301525| 0.031166| 0.034561|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.258093| 1.257921| 1.276258| 1.262046| 1.265453| 1.963293|
|3  |rowCumsums(X[cols, rows]) | 2.164141| 2.134504| 2.129511| 2.133482| 2.140522| 1.876683|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCumsums_X_S | 13.592| 13.9810| 14.37149| 14.133| 14.5600| 18.416|
|1  |colCumsums_X_S | 14.003| 14.2155| 14.64419| 14.433| 14.9935| 16.783|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums_X_S | 1.030238| 1.016773| 1.018975| 1.021227| 1.029773| 0.9113271|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572229 84.0    2637877 140.9  2637877 140.9
Vcells 2509583 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572223 84.0    2637877 140.9  2637877 140.9
Vcells 2559666 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.103362| 0.114547| 0.1357922| 0.1149240| 0.1188475| 1.952711|
|2  |colCumsums(X, rows, cols) | 0.126834| 0.140112| 0.1635451| 0.1406095| 0.1458230| 2.048390|
|3  |colCummins(X[rows, cols]) | 0.254051| 0.284163| 0.2950545| 0.2916230| 0.3012650| 0.377714|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X, rows, cols) | 1.227085| 1.223183| 1.204378| 1.223500| 1.226976| 1.0489980|
|3  |colCummins(X[rows, cols]) | 2.457876| 2.480755| 2.172838| 2.537529| 2.534887| 0.1934306|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.113371| 0.1254850| 0.1281567| 0.1258785| 0.1303460| 0.167923|
|2  |rowCumsums(X, cols, rows) | 0.147559| 0.1575975| 0.2003711| 0.1587745| 0.1638735| 2.169137|
|3  |rowCumsums(X[cols, rows]) | 0.261419| 0.2806975| 0.2889134| 0.2851830| 0.2944920| 0.393468|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumsums(X, cols, rows) | 1.301559| 1.255907| 1.563484| 1.261331| 1.257219| 12.917450|
|3  |rowCumsums(X[cols, rows]) | 2.305872| 2.236901| 2.254375| 2.265542| 2.259310|  2.343145|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 103.362| 114.547| 135.7922| 114.9240| 118.8475| 1952.711|
|2  |rowCumsums_X_S | 113.371| 125.485| 128.1567| 125.8785| 130.3460|  167.923|


|   |expr           |      min|       lq|     mean|  median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|-------:|-------:|---------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.0000000|
|2  |rowCumsums_X_S | 1.096834| 1.095489| 0.943771| 1.09532| 1.09675| 0.0859948|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572336 84.0    2637877 140.9  2637877 140.9
Vcells 2510287 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572330 84.0    2637877 140.9  2637877 140.9
Vcells 2560370 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.102941| 0.1138640| 0.1144830| 0.1142045| 0.1181365| 0.129861|
|2  |colCumsums(X, rows, cols) | 0.121274| 0.1343095| 0.1359667| 0.1346225| 0.1354275| 0.207227|
|3  |colCummins(X[rows, cols]) | 0.241559| 0.2679380| 0.3097023| 0.2733895| 0.2784625| 2.119212|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCumsums(X, rows, cols) | 1.178092| 1.179561| 1.187658| 1.178784| 1.146365|  1.59576|
|3  |colCummins(X[rows, cols]) | 2.346577| 2.353141| 2.705225| 2.393859| 2.357125| 16.31908|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.111035| 0.1268270| 0.1279907| 0.1271765| 0.1318290| 0.165450|
|2  |rowCumsums(X, cols, rows) | 0.143063| 0.1631355| 0.1833697| 0.1634825| 0.1690375| 2.100567|
|3  |rowCumsums(X[cols, rows]) | 0.262840| 0.3007200| 0.3257629| 0.3056430| 0.3159465| 2.181184|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCumsums(X, cols, rows) | 1.288450| 1.286284| 1.432680| 1.285477| 1.282248| 12.69608|
|3  |rowCumsums(X[cols, rows]) | 2.367182| 2.371104| 2.545208| 2.403298| 2.396639| 13.18334|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colCumsums_X_S | 102.941| 113.864| 114.4830| 114.2045| 118.1365| 129.861|
|2  |rowCumsums_X_S | 111.035| 126.827| 127.9907| 127.1765| 131.8290| 165.450|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums_X_S | 1.078628| 1.113846| 1.117988| 1.113586| 1.115904| 1.274055|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,integer,1000x100,benchmark.png)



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
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572453 84.0    2637877 140.9  2637877 140.9
Vcells 2601325 19.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572438 84.0    2637877 140.9  2637877 140.9
Vcells 2601493 19.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums_X_S            | 0.001106| 0.0013295| 0.0016912| 0.0013935| 0.001517| 0.014514|
|2  |colCumsums(X, rows, cols) | 0.001449| 0.0016365| 0.0017649| 0.0017245| 0.001818| 0.003128|
|3  |colCummins(X[rows, cols]) | 0.002058| 0.0022560| 0.0024441| 0.0023640| 0.002445| 0.006599|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X, rows, cols) | 1.310127| 1.230914| 1.043603| 1.237531| 1.198418| 0.2155161|
|3  |colCummins(X[rows, cols]) | 1.860759| 1.696878| 1.445224| 1.696448| 1.611734| 0.4546645|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.001197| 0.0014160| 0.0016448| 0.0015350| 0.0016440| 0.011022|
|2  |rowCumsums(X, cols, rows) | 0.001469| 0.0016505| 0.0018356| 0.0017455| 0.0019095| 0.005055|
|3  |rowCumsums(X[cols, rows]) | 0.002013| 0.0023235| 0.0026534| 0.0024745| 0.0026045| 0.016001|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums(X, cols, rows) | 1.227235| 1.165607| 1.115977| 1.137134| 1.161496| 0.4586282|
|3  |rowCumsums(X[cols, rows]) | 1.681704| 1.640890| 1.613220| 1.612052| 1.584246| 1.4517329|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x10 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x10,benchmark.png)
![](figures/rowCumsums_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCumsums_X_S | 1.106| 1.3295| 1.69117| 1.3935| 1.517| 14.514|
|2  |rowCumsums_X_S | 1.197| 1.4160| 1.64481| 1.5350| 1.644| 11.022|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums_X_S | 1.082278| 1.065062| 0.972587| 1.101543| 1.083718| 0.7594047|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572552 84.0    2637877 140.9  2637877 140.9
Vcells 2607207 19.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572546   84    2637877 140.9  2637877 140.9
Vcells 2617290   20    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.006753| 0.0070845| 0.0082898| 0.0073155| 0.0082615| 0.022319|
|2  |colCumsums(X, rows, cols) | 0.009254| 0.0098745| 0.0115439| 0.0102250| 0.0114620| 0.021412|
|3  |colCummins(X[rows, cols]) | 0.022217| 0.0227730| 0.0263545| 0.0238985| 0.0273635| 0.043978|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X, rows, cols) | 1.370354| 1.393817| 1.392543| 1.397717| 1.387399| 0.959362|
|3  |colCummins(X[rows, cols]) | 3.289945| 3.214482| 3.179147| 3.266831| 3.312171| 1.970429|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.005936| 0.0062740| 0.0066439| 0.006546| 0.0068455| 0.009148|
|2  |rowCumsums(X, cols, rows) | 0.008009| 0.0087850| 0.0094666| 0.009129| 0.0094810| 0.026667|
|3  |rowCumsums(X[cols, rows]) | 0.021052| 0.0218215| 0.0230297| 0.022446| 0.0232755| 0.035489|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.349225| 1.400223| 1.424850| 1.394592| 1.384997| 2.915063|
|3  |rowCumsums(X[cols, rows]) | 3.546496| 3.478084| 3.466298| 3.428964| 3.400117| 3.879427|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x100 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x100,benchmark.png)
![](figures/rowCumsums_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|   mean| median|     uq|    max|
|:--|:--------------|-----:|------:|------:|------:|------:|------:|
|2  |rowCumsums_X_S | 5.936| 6.2740| 6.6439| 6.5460| 6.8455|  9.148|
|1  |colCumsums_X_S | 6.753| 7.0845| 8.2898| 7.3155| 8.2615| 22.319|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.137635| 1.129184| 1.247731| 1.117553| 1.206851| 2.439768|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572657   84    2637877 140.9  2637877 140.9
Vcells 2608547   20    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572651   84    2637877 140.9  2637877 140.9
Vcells 2618630   20    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.008424| 0.0086365| 0.0092412| 0.008853| 0.0091730| 0.017361|
|2  |colCumsums(X, rows, cols) | 0.009883| 0.0101785| 0.0105951| 0.010410| 0.0107275| 0.017028|
|3  |colCummins(X[rows, cols]) | 0.024947| 0.0252030| 0.0264934| 0.025674| 0.0266870| 0.047108|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumsums(X, rows, cols) | 1.173196| 1.178545| 1.146500| 1.175873| 1.169465| 0.9808191|
|3  |colCummins(X[rows, cols]) | 2.961420| 2.918196| 2.866863| 2.900034| 2.909299| 2.7134382|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.007842| 0.0083635| 0.0091913| 0.0085930| 0.0093335| 0.021918|
|2  |rowCumsums(X, cols, rows) | 0.012230| 0.0131490| 0.0150722| 0.0135190| 0.0142310| 0.052951|
|3  |rowCumsums(X[cols, rows]) | 0.024407| 0.0257800| 0.0281524| 0.0262245| 0.0284925| 0.052910|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.559551| 1.572189| 1.639832| 1.573257| 1.524723| 2.415868|
|3  |rowCumsums(X[cols, rows]) | 3.112344| 3.082442| 3.062934| 3.051845| 3.052713| 2.413998|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x10 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x10,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCumsums_X_S | 7.842| 8.3635| 9.19133|  8.593| 9.3335| 21.918|
|1  |colCumsums_X_S | 8.424| 8.6365| 9.24124|  8.853| 9.1730| 17.361|


|   |expr           |      min|       lq|    mean|   median|        uq|       max|
|:--|:--------------|--------:|--------:|-------:|--------:|---------:|---------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumsums_X_S | 1.074216| 1.032642| 1.00543| 1.030257| 0.9828039| 0.7920887|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572768   84    2637877 140.9  2637877 140.9
Vcells 2608622   20    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572762   84    2637877 140.9  2637877 140.9
Vcells 2618705   20    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.007242| 0.0077065| 0.0084353| 0.0079410| 0.0082355| 0.023565|
|2  |colCumsums(X, rows, cols) | 0.010774| 0.0114040| 0.0123532| 0.0118175| 0.0122170| 0.032869|
|3  |colCummins(X[rows, cols]) | 0.023821| 0.0241840| 0.0259326| 0.0246885| 0.0256280| 0.046427|


|   |expr                      |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X, rows, cols) | 1.487711| 1.47979| 1.464459| 1.488163| 1.483456| 1.394823|
|3  |colCummins(X[rows, cols]) | 3.289285| 3.13813| 3.074290| 3.108991| 3.111894| 1.970168|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.005168| 0.0056380| 0.0062073| 0.0058845| 0.0062250| 0.014754|
|2  |rowCumsums(X, cols, rows) | 0.008260| 0.0088780| 0.0096647| 0.0091290| 0.0096400| 0.026948|
|3  |rowCumsums(X[cols, rows]) | 0.021502| 0.0225425| 0.0239471| 0.0229360| 0.0239625| 0.043572|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.598297| 1.574672| 1.556982| 1.551364| 1.548594| 1.826488|
|3  |rowCumsums(X[cols, rows]) | 4.160604| 3.998315| 3.857871| 3.897697| 3.849398| 2.953233|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x1000 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,10x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCumsums_X_S | 5.168| 5.6380| 6.20733| 5.8845| 6.2250| 14.754|
|1  |colCumsums_X_S | 7.242| 7.7065| 8.43532| 7.9410| 8.2355| 23.565|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.401316| 1.366885| 1.358929| 1.349477| 1.322972| 1.597194|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572877 84.1    2637877 140.9  2637877 140.9
Vcells 2654003 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572871 84.1    2637877 140.9  2637877 140.9
Vcells 2754086 21.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|       uq|        max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|--------:|----------:|
|1  |colCumsums_X_S            | 0.056477| 0.0594345| 0.0684804| 0.063910| 0.070430|   0.120844|
|2  |colCumsums(X, rows, cols) | 0.087165| 0.0882785| 0.1836127| 0.095560| 0.108367|   2.260377|
|3  |colCummins(X[rows, cols]) | 0.245194| 0.2530495| 1.4875730| 0.266361| 0.299584| 118.662028|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|   1.00000|
|2  |colCumsums(X, rows, cols) | 1.543372| 1.485307|  2.681243| 1.495228| 1.538648|  18.70492|
|3  |colCummins(X[rows, cols]) | 4.341484| 4.257620| 21.722597| 4.167751| 4.253642| 981.94389|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.040257| 0.0437805| 0.0690813| 0.0456330| 0.0558115| 1.929421|
|2  |rowCumsums(X, cols, rows) | 0.069493| 0.0714805| 0.1123016| 0.0721025| 0.0731875| 2.001224|
|3  |rowCumsums(X[cols, rows]) | 0.228617| 0.2372415| 0.3031692| 0.2420410| 0.2470360| 2.214350|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.726234| 1.632702| 1.625646| 1.580052| 1.311334| 1.037215|
|3  |rowCumsums(X[cols, rows]) | 5.678938| 5.418885| 4.388588| 5.304078| 4.426256| 1.147676|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x1000 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,100x1000,benchmark.png)
![](figures/rowCumsums_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|      max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|--------:|
|2  |rowCumsums_X_S | 40.257| 43.7805| 69.08126| 45.633| 55.8115| 1929.421|
|1  |colCumsums_X_S | 56.477| 59.4345| 68.48044| 63.910| 70.4300|  120.844|


|   |expr           |      min|       lq|      mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums_X_S | 1.402911| 1.357556| 0.9913027| 1.400522| 1.261926| 0.0626323|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572984 84.1    2637877 140.9  2637877 140.9
Vcells 2654074 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums_X_S = colCumsums(X_S), `colCumsums(X, rows, cols)` = colCumsums(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCumsums(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1572978 84.1    2637877 140.9  2637877 140.9
Vcells 2754157 21.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums_X_S = rowCumsums(X_S), `rowCumsums(X, cols, rows)` = rowCumsums(X, 
+     rows = cols, cols = rows), `rowCumsums(X[cols, rows])` = rowCumsums(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums_X_S            | 0.070593| 0.0730070| 0.1133162| 0.0741605| 0.0765210| 1.965169|
|2  |colCumsums(X, rows, cols) | 0.080016| 0.0808705| 0.1103410| 0.0835185| 0.0882075| 2.042888|
|3  |colCummins(X[rows, cols]) | 0.253682| 0.2588625| 0.3247440| 0.2647030| 0.2694065| 2.245750|


|   |expr                      |      min|       lq|      mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |colCumsums(X, rows, cols) | 1.133484| 1.107709| 0.9737438| 1.126186| 1.152723| 1.039548|
|3  |colCummins(X[rows, cols]) | 3.593586| 3.545722| 2.8658208| 3.569326| 3.520687| 1.142777|
_Table: Benchmarking of rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums_X_S            | 0.049437| 0.0532635| 0.0779267| 0.0565175| 0.0643080| 1.929376|
|2  |rowCumsums(X, cols, rows) | 0.077788| 0.0813350| 0.1485161| 0.0826660| 0.0859955| 2.407385|
|3  |rowCumsums(X[cols, rows]) | 0.233806| 0.2451450| 0.2930502| 0.2487510| 0.2581780| 2.141478|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums(X, cols, rows) | 1.573477| 1.527031| 1.905844| 1.462662| 1.337244| 1.247753|
|3  |rowCumsums(X[cols, rows]) | 4.729373| 4.602495| 3.760588| 4.401309| 4.014710| 1.109933|
_Figure: Benchmarking of colCumsums_X_S(), colCumsums(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x100 data  as well as rowCumsums_X_S(), rowCumsums(X, cols, rows)() and rowCumsums(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums_X_S,double,1000x100,benchmark.png)
![](figures/rowCumsums_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|      max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|--------:|
|2  |rowCumsums_X_S | 49.437| 53.2635|  77.9267| 56.5175| 64.308| 1929.376|
|1  |colCumsums_X_S | 70.593| 73.0070| 113.3162| 74.1605| 76.521| 1965.169|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums_X_S | 1.427939| 1.370676| 1.454139| 1.312169| 1.189914| 1.018552|
_Figure: Benchmarking of colCumsums_X_S() and rowCumsums_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_X_S_vs_rowCumsums_X_S,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.13      compiler_3.4.2    plyr_1.8.4        highr_0.6.1       base64enc_0.1-4   tools_3.4.2      
 [7] digest_0.6.12     tibble_1.3.4      gtable_0.2.0      R.cache_0.12.0    lattice_0.20-35   rlang_0.1.2      
[13] Matrix_1.2-11     mvtnorm_1.0-6     R.rsp_0.41.0-9000 grid_3.4.2        prompt_1.0.0      survival_2.41-3  
[19] multcomp_1.4-7    TH.data_1.0-8     scales_0.5.0      clisymbols_1.2.0  codetools_0.2-15  splines_3.4.2    
[25] MASS_7.3-47       mime_0.5.1        memuse_3.0-1      colorspace_1.3-2  labeling_0.3      sandwich_2.4-0   
[31] lazyeval_0.2.1    munsell_0.4.3     markdown_0.8.1    crayon_1.3.4      Cairo_1.5-9       zoo_1.8-0        
```
Total processing time was 13.37 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumsums_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:08:06 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



