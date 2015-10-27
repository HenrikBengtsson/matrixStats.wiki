





[matrixStats]: Benchmark report

---------------------------------------



# colRanks() and rowRanks() benchmarks

This report benchmark the performance of colRanks() and rowRanks() against alternative methods.

## Alternative methods

* apply() + rank()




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
Ncells 772435 41.3    1442291 77.1  1442291  77.1
Vcells 984208  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771265 41.2    1442291 77.1  1442291  77.1
Vcells 980877  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|    median|        uq|      max|
|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|colRanks   | 0.040880| 0.044414| 0.0509964| 0.0472525| 0.0498410| 0.423655|
|apply+rank | 0.884112| 0.911247| 0.9219400| 0.9185580| 0.9271615| 1.121095|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+rank | 21.62701| 20.51711| 18.07854| 19.43935| 18.60239| 2.646245|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|      mean|    median|        uq|      max|
|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowRanks   | 0.026441| 0.029029| 0.0343407| 0.0325775| 0.0338415| 0.294859|
|apply+rank | 0.880630| 0.909528| 0.9213730| 0.9177665| 0.9321635| 1.108279|


|expr       |      min|      lq|     mean|   median|       uq|      max|
|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|rowRanks   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+rank | 33.30547| 31.3317| 26.83032| 28.17179| 27.54498| 3.758675|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x10,benchmark.png)
![](figures/rowRanks,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|     max|
|:--|:--------|------:|------:|--------:|-------:|-------:|-------:|
|2  |rowRanks | 26.441| 29.029| 34.34074| 32.5775| 33.8415| 294.859|
|1  |colRanks | 40.880| 44.414| 50.99637| 47.2525| 49.8410| 423.655|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.546084| 1.529987| 1.485011| 1.450464| 1.472778| 1.436805|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771444 41.2    1442291 77.1  1442291  77.1
Vcells 982116  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771438 41.2    1442291 77.1  1442291  77.1
Vcells 987159  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|colRanks   |  1.082653|  1.109422|  1.138923|  1.128953|  1.175136|  1.294206|
|apply+rank | 10.895763| 10.989964| 11.538340| 11.041058| 11.118476| 20.601043|


|expr       |      min|       lq|     mean|   median|       uq|     max|
|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|colRanks   |  1.00000| 1.000000|  1.00000| 1.000000| 1.000000|  1.0000|
|apply+rank | 10.06395| 9.906022| 10.13092| 9.779905| 9.461438| 15.9179|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|       uq|       max|
|:----------|---------:|---------:|---------:|---------:|--------:|---------:|
|rowRanks   |  1.070471|  1.081948|  1.114825|  1.105921|  1.14084|  1.297275|
|apply+rank | 10.934163| 10.992109| 11.668561| 11.046880| 11.21557| 31.983185|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   |  1.00000|  1.00000|  1.00000| 1.000000| 1.000000|  1.00000|
|apply+rank | 10.21435| 10.15955| 10.46672| 9.988855| 9.830975| 24.65413|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x100,benchmark.png)
![](figures/rowRanks,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.070471| 1.081948| 1.114825| 1.105921| 1.140840| 1.297275|
|1  |colRanks | 1.082653| 1.109422| 1.138923| 1.128953| 1.175136| 1.294206|


|   |expr     |     min|       lq|     mean|   median|       uq|       max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.01138| 1.025394| 1.021615| 1.020827| 1.030062| 0.9976343|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771478 41.3    1442291 77.1  1442291  77.1
Vcells 982347  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771472 41.3    1442291 77.1  1442291  77.1
Vcells 987390  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.325299| 1.346755| 1.358095| 1.356799| 1.366785| 1.456216|
|apply+rank | 4.709533| 4.761057| 4.974017| 4.777521| 4.791081| 9.748556|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 3.553563| 3.535205| 3.662495| 3.521172| 3.505367| 6.694444|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.264679| 1.275572| 1.284695| 1.281278| 1.289852| 1.375104|
|apply+rank | 4.741377| 4.788255| 5.006194| 4.806510| 4.827337| 9.796231|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 3.749076| 3.753809| 3.896795| 3.751342| 3.742551| 7.123993|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x10,benchmark.png)
![](figures/rowRanks,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.264679| 1.275572| 1.284695| 1.281278| 1.289852| 1.375104|
|1  |colRanks | 1.325299| 1.346755| 1.358095| 1.356799| 1.366785| 1.456216|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.047933| 1.055805| 1.057134| 1.058942| 1.059644| 1.058986|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771515 41.3    1442291 77.1  1442291  77.1
Vcells 982929  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771509 41.3    1442291 77.1  1442291  77.1
Vcells 987972  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|         lq|       mean|    median|        uq|        max|
|:----------|---------:|----------:|----------:|---------:|---------:|----------:|
|colRanks   |  0.757733|  0.7856355|  0.8422842|  0.867216|  0.884371|   1.005913|
|apply+rank | 81.545744| 81.9491100| 84.7414379| 84.603290| 87.165959| 104.536666|


|expr       |     min|       lq|     mean|   median|       uq|      max|
|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   |   1.000|   1.0000|   1.0000|  1.00000|  1.00000|   1.0000|
|apply+rank | 107.618| 104.3093| 100.6091| 97.55734| 98.56266| 103.9222|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|         lq|       mean|     median|        uq|        max|
|:----------|---------:|----------:|----------:|----------:|---------:|----------:|
|rowRanks   |  0.720316|  0.7351585|  0.7993938|  0.8382655|  0.851532|   0.969972|
|apply+rank | 80.889502| 81.9951845| 86.1244293| 83.1732730| 86.944642| 246.136355|


|expr       |      min|      lq|     mean|   median|       uq|      max|
|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|rowRanks   |   1.0000|   1.000|   1.0000|  1.00000|   1.0000|   1.0000|
|apply+rank | 112.2972| 111.534| 107.7372| 99.22068| 102.1038| 253.7561|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,10x1000,benchmark.png)
![](figures/rowRanks,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowRanks | 720.316| 735.1585| 799.3938| 838.2655| 851.532|  969.972|
|1  |colRanks | 757.733| 785.6355| 842.2842| 867.2160| 884.371| 1005.913|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.051945| 1.068661| 1.053654| 1.034536| 1.038565| 1.037054|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771553 41.3    1442291 77.1  1442291  77.1
Vcells 983320  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771547 41.3    1442291 77.1  1442291  77.1
Vcells 1033363  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|colRanks   |  10.73058|  10.88241|  11.78416|  10.96037|  11.24839|  30.87204|
|apply+rank | 109.25682| 109.87883| 117.02740| 116.67893| 117.42391| 275.10758|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|
|apply+rank | 10.18181| 10.09692| 9.930904| 10.64553| 10.43917| 8.911221|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|       lq|      mean|    median|        uq|      max|
|:----------|---------:|--------:|---------:|---------:|---------:|--------:|
|rowRanks   |  10.48467|  10.7143|  12.75158|  11.04722|  11.31829| 170.8828|
|apply+rank | 109.30117| 110.7357| 117.82207| 117.31466| 118.38597| 269.3279|


|expr       |      min|       lq|     mean|   median|      uq|      max|
|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowRanks   |  1.00000|  1.00000| 1.000000|  1.00000|  1.0000| 1.000000|
|apply+rank | 10.42485| 10.33532| 9.239799| 10.61939| 10.4597| 1.576097|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,100x1000,benchmark.png)
![](figures/rowRanks,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|     mean|   median|       uq|       max|
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|colRanks | 10.73058| 10.88241| 11.78416| 10.96037| 11.24839|  30.87204|
|rowRanks | 10.48467| 10.71430| 12.75158| 11.04722| 11.31829| 170.88281|


|expr     |       min|        lq|     mean|   median|       uq|      max|
|:--------|---------:|---------:|--------:|--------:|--------:|--------:|
|colRanks | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowRanks | 0.9770831| 0.9845519| 1.082095| 1.007924| 1.006214| 5.535196|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 771586 41.3    1442291 77.1  1442291  77.1
Vcells 983775  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771580 41.3    1442291 77.1  1442291  77.1
Vcells 1033818  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|colRanks   | 13.06618| 13.20296| 15.11915| 13.28463| 13.40775| 159.08012|
|apply+rank | 46.58934| 47.14431| 49.76626| 51.27038| 51.87703|  55.48044|


|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|apply+rank | 3.565643| 3.570738| 3.291605| 3.859376| 3.869184| 0.3487578|
_Table: Benchmarking of rowRanks() and apply+rank() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|rowRanks   | 12.63058| 12.70421| 12.96489| 12.98286| 13.05792|  17.53224|
|apply+rank | 46.68142| 47.41283| 53.07630| 51.78254| 52.13322| 193.30935|


|expr       |      min|       lq|    mean|   median|       uq|      max|
|:----------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowRanks   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|apply+rank | 3.695905| 3.732057| 4.09385| 3.988532| 3.992461| 11.02593|
_Figure: Benchmarking of colRanks() and apply+rank() on integer+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,integer,1000x100,benchmark.png)
![](figures/rowRanks,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 12.63058| 12.70421| 12.96489| 12.98286| 13.05792|  17.53224|
|1  |colRanks | 13.06618| 13.20296| 15.11915| 13.28463| 13.40775| 159.08012|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.034488| 1.039259| 1.166161| 1.023244| 1.026791| 9.073576|
_Figure: Benchmarking of colRanks() and rowRanks() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,integer,1000x100,benchmark.png)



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
Ncells  771631 41.3    1442291 77.1  1442291  77.1
Vcells 1099390  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771616 41.3    1442291 77.1  1442291  77.1
Vcells 1099518  8.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|      max|
|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|colRanks   | 0.041091| 0.0449975| 0.0485672| 0.0483275| 0.0503745| 0.107779|
|apply+rank | 0.894615| 0.9163740| 0.9267478| 0.9221705| 0.9306610| 1.110527|


|expr       |      min|     lq|     mean|   median|       uq|      max|
|:----------|--------:|------:|--------:|--------:|--------:|--------:|
|colRanks   |  1.00000|  1.000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+rank | 21.77156| 20.365| 19.08174| 19.08169| 18.47484| 10.30374|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|      max|
|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowRanks   | 0.027180| 0.0295325| 0.0328406| 0.0324735| 0.0341555| 0.071089|
|apply+rank | 0.886286| 0.9132965| 0.9237956| 0.9215785| 0.9312285| 1.114703|


|expr       |      min|       lq|     mean|  median|       uq|      max|
|:----------|--------:|--------:|--------:|-------:|--------:|--------:|
|rowRanks   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|apply+rank | 32.60802| 30.92513| 28.12969| 28.3794| 27.26438| 15.68039|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x10,benchmark.png)
![](figures/rowRanks,double,10x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowRanks | 27.180| 29.5325| 32.84059| 32.4735| 34.1555|  71.089|
|1  |colRanks | 41.091| 44.9975| 48.56725| 48.3275| 50.3745| 107.779|


|   |expr     |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.51181| 1.52366| 1.478879| 1.488214| 1.474858| 1.516114|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771660 41.3    1442291 77.1  1442291  77.1
Vcells 1100116  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771654 41.3    1442291 77.1  1442291  77.1
Vcells 1110159  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|colRanks   |  1.217773|  1.254643|  1.359166|  1.276271|  1.306892|  8.870125|
|apply+rank | 11.065892| 11.129528| 11.722456| 11.185346| 11.279487| 25.631292|


|expr       |      min|       lq|     mean|   median|       uq|     max|
|:----------|--------:|--------:|--------:|--------:|--------:|-------:|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|apply+rank | 9.086991| 8.870677| 8.624742| 8.764088| 8.630772| 2.88962|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|      max|
|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|rowRanks   |  1.203791|  1.232485|  1.334869|  1.258495|  1.281051|  8.88139|
|apply+rank | 11.056456| 11.133577| 11.615057| 11.171158| 11.249425| 19.63635|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 9.184697| 9.033434| 8.701271| 8.876604| 8.781403| 2.210954|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x100,benchmark.png)
![](figures/rowRanks,double,100x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.203791| 1.232485| 1.334869| 1.258495| 1.281051| 8.881390|
|1  |colRanks | 1.217773| 1.254643| 1.359166| 1.276271| 1.306892| 8.870125|


|   |expr     |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colRanks | 1.011615| 1.017977| 1.018202| 1.014125| 1.020172| 0.9987316|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771694 41.3    1442291 77.1  1442291  77.1
Vcells 1100905  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771688 41.3    1442291 77.1  1442291  77.1
Vcells 1110948  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.634831| 1.655566| 1.718163| 1.666926| 1.681471| 6.528659|
|apply+rank | 4.711599| 4.777431| 5.003308| 4.804424| 4.832115| 9.809959|


|expr       |     min|       lq|     mean|   median|       uq|      max|
|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 2.88201| 2.885679| 2.912011| 2.882206| 2.873743| 1.502599|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.569655| 1.585217| 1.644790| 1.593818| 1.604982| 6.430598|
|apply+rank | 4.686783| 4.755152| 4.973553| 4.775881| 4.804735| 9.699321|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 2.985868| 2.999686| 3.023822| 2.996503| 2.993637| 1.508308|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x10 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x10,benchmark.png)
![](figures/rowRanks,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.569655| 1.585217| 1.644790| 1.593818| 1.604982| 6.430598|
|1  |colRanks | 1.634831| 1.655566| 1.718163| 1.666926| 1.681471| 6.528659|


|   |expr     |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colRanks | 1.041522| 1.044378| 1.044609| 1.04587| 1.047657| 1.015249|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771731 41.3    1442291 77.1  1442291  77.1
Vcells 1100930  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771725 41.3    1442291 77.1  1442291  77.1
Vcells 1110973  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|         lq|       mean|     median|        uq|      max|
|:----------|---------:|----------:|----------:|----------:|---------:|--------:|
|colRanks   |  0.861875|  0.8879945|  0.9440603|  0.9680105|  0.990357|   1.0706|
|apply+rank | 82.215973| 82.7750815| 85.4964156| 84.0175440| 87.722951| 103.0201|


|expr       |      min|       lq|     mean|   median|      uq|      max|
|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|colRanks   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|apply+rank | 95.39199| 93.21576| 90.56245| 86.79404| 88.5771| 96.22649|
_Table: Benchmarking of rowRanks() and apply+rank() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|         lq|       mean|    median|       uq|        max|
|:----------|--------:|----------:|----------:|---------:|--------:|----------:|
|rowRanks   |  0.81703|  0.8312225|  0.9053067|  0.891708|  0.97164|   1.066011|
|apply+rank | 82.28166| 82.8878365| 86.9686796| 84.403824| 87.69681| 243.017669|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   |   1.0000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|apply+rank | 100.7083| 99.71799| 96.06543| 94.65411| 90.25648| 227.9692|
_Figure: Benchmarking of colRanks() and apply+rank() on double+10x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,10x1000,benchmark.png)
![](figures/rowRanks,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|      uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowRanks | 817.030| 831.2225| 905.3067| 891.7080| 971.640| 1066.011|
|1  |colRanks | 861.875| 887.9945| 944.0603| 968.0105| 990.357| 1070.600|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowRanks | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colRanks | 1.054888| 1.068299| 1.042807| 1.085569| 1.019263| 1.004305|
_Figure: Benchmarking of colRanks() and rowRanks() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771769 41.3    1442291 77.1  1442291  77.1
Vcells 1101877  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771763 41.3    1442291 77.1  1442291  77.1
Vcells 1201920  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|   median|        uq|      max|
|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|colRanks   |  12.1097|  12.31137|  14.72806|  12.4446|  12.70613| 161.5029|
|apply+rank | 110.8281| 117.36732| 121.16730| 118.2618| 119.44655| 265.7743|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 9.152009| 9.533247| 8.226971| 9.503061| 9.400702| 1.645632|
_Table: Benchmarking of rowRanks() and apply+rank() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|     mean|    median|        uq|       max|
|:----------|---------:|---------:|--------:|---------:|---------:|---------:|
|rowRanks   |  11.75025|  11.91684|  12.8182|  12.77939|  12.86229|  23.80299|
|apply+rank | 111.18268| 117.85451| 127.1716| 119.72903| 122.86688| 270.62649|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+rank | 9.462154| 9.889746| 9.921174| 9.368918| 9.552492| 11.36943|
_Figure: Benchmarking of colRanks() and apply+rank() on double+100x1000 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,100x1000,benchmark.png)
![](figures/rowRanks,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|     mean|   median|       uq|       max|
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|colRanks | 12.10970| 12.31137| 14.72806| 12.44460| 12.70613| 161.50288|
|rowRanks | 11.75025| 11.91684| 12.81820| 12.77939| 12.86229|  23.80299|


|expr     |       min|        lq|      mean|   median|      uq|       max|
|:--------|---------:|---------:|---------:|--------:|-------:|---------:|
|colRanks | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|rowRanks | 0.9703175| 0.9679539| 0.8703251| 1.026902| 1.01229| 0.1473843|
_Figure: Benchmarking of colRanks() and rowRanks() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771802 41.3    1442291 77.1  1442291  77.1
Vcells 1101898  8.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanks = colRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 2, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  771796 41.3    1442291 77.1  1442291  77.1
Vcells 1201941  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanks = rowRanks(X, 
+     na.rm = FALSE), `apply+rank` = apply(X, MARGIN = 1, FUN = rank, 
+     na.last = "keep", ties.method = "max"), unit = "ms")
```

_Table: Benchmarking of colRanks() and apply+rank() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 16.02489| 16.20338| 18.15319| 16.28961| 16.35995| 162.4742|
|apply+rank | 46.73224| 50.98649| 53.66295| 51.64588| 51.85280| 197.7451|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+rank | 2.916229| 3.146658| 2.956117| 3.170479| 3.169496| 1.217086|
_Table: Benchmarking of rowRanks() and apply+rank() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanks   | 15.87173| 16.02826| 18.05625| 16.44029| 16.48338| 161.1786|
|apply+rank | 47.11061| 51.72368| 54.30091| 51.99372| 52.21439| 197.1738|


|expr       |     min|      lq|     mean|   median|     uq|      max|
|:----------|-------:|-------:|--------:|--------:|------:|--------:|
|rowRanks   | 1.00000| 1.00000| 1.000000| 1.000000| 1.0000| 1.000000|
|apply+rank | 2.96821| 3.22703| 3.007319| 3.162579| 3.1677| 1.223325|
_Figure: Benchmarking of colRanks() and apply+rank() on double+1000x100 data  as well as rowRanks() and apply+rank() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanks,double,1000x100,benchmark.png)
![](figures/rowRanks,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanks | 16.02489| 16.20338| 18.15319| 16.28961| 16.35995| 162.4742|
|rowRanks | 15.87173| 16.02826| 18.05625| 16.44029| 16.48338| 161.1786|


|expr     |       min|        lq|      mean|  median|       uq|       max|
|:--------|---------:|---------:|---------:|-------:|--------:|---------:|
|colRanks | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|rowRanks | 0.9904422| 0.9891927| 0.9946602| 1.00925| 1.007544| 0.9920256|
_Figure: Benchmarking of colRanks() and rowRanks() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanks_vs_rowRanks,double,1000x100,benchmark.png)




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
Total processing time was 2.43 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRanks')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:53:49 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



