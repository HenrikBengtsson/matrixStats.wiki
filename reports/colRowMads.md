





[matrixStats]: Benchmark report

---------------------------------------



# colMads() and rowMads() benchmarks

This report benchmark the performance of colMads() and rowMads() against alternative methods.

## Alternative methods

* apply() + mad()
* colMads2() and rowMads2()

where `rowMads2()` and `colMads2()` are:

```r
> rowMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- rowMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- rowMedians(x, na.rm = FALSE)
+     const * mad
+ }
> colMads2 <- function(x, const = 1.4826, na.rm = FALSE) {
+     mu <- colMedians(x, na.rm = na.rm)
+     x <- abs(x - mu)
+     mad <- colMedians(x, na.rm = FALSE)
+     const * mad
+ }
```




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
Ncells 1585516 84.7    2637877 140.9  2637877 140.9
Vcells 2994800 22.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585526 84.7    2637877 140.9  2637877 140.9
Vcells 2995335 22.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.003633| 0.0043230| 0.0072432| 0.0056895| 0.0067780| 0.137113|
|2  |colMads2  | 0.006659| 0.0077385| 0.0112384| 0.0105090| 0.0118335| 0.096194|
|3  |apply+mad | 0.524376| 0.5594070| 0.5985711| 0.5906925| 0.6162575| 0.936949|


|   |expr      |       min|         lq|      mean|     median|        uq|       max|
|:--|:---------|---------:|----------:|---------:|----------:|---------:|---------:|
|1  |colMads   |   1.00000|   1.000000|  1.000000|   1.000000|  1.000000| 1.0000000|
|2  |colMads2  |   1.83292|   1.790076|  1.551572|   1.847087|  1.745869| 0.7015673|
|3  |apply+mad | 144.33691| 129.402498| 82.638474| 103.821513| 90.920257| 6.8334075|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.003706| 0.0043430| 0.0070653| 0.0051665| 0.0067220| 0.153833|
|2  |rowMads2  | 0.006142| 0.0072605| 0.0101991| 0.0088955| 0.0111025| 0.098380|
|3  |apply+mad | 0.518770| 0.5644600| 0.5900366| 0.5920345| 0.6125880| 0.805510|


|   |expr      |        min|         lq|      mean|     median|        uq|       max|
|:--|:---------|----------:|----------:|---------:|----------:|---------:|---------:|
|1  |rowMads   |   1.000000|   1.000000|  1.000000|   1.000000|  1.000000| 1.0000000|
|2  |rowMads2  |   1.657312|   1.671771|  1.443559|   1.721765|  1.651666| 0.6395247|
|3  |apply+mad | 139.981112| 129.970067| 83.512362| 114.591019| 91.131806| 5.2362627|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x10,benchmark.png)
![](figures/rowMads,integer,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|    uq|     max|
|:--|:-------|-----:|-----:|-------:|------:|-----:|-------:|
|2  |rowMads | 3.706| 4.343| 7.06526| 5.1665| 6.722| 153.833|
|1  |colMads | 3.633| 4.323| 7.24325| 5.6895| 6.778| 137.113|


|   |expr    |       min|        lq|     mean|   median|       uq|       max|
|:--|:-------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowMads | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMads | 0.9803022| 0.9953949| 1.025192| 1.101229| 1.008331| 0.8913107|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1584360 84.7    2637877 140.9  2637877 140.9
Vcells 2612657 20.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1584348 84.7    2637877 140.9  2637877 140.9
Vcells 2617690 20.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|     mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMads   | 0.299809| 0.3124540| 0.338044| 0.3279945| 0.3475825|  0.884084|
|2  |colMads2  | 0.348958| 0.3690745| 0.391637| 0.3863405| 0.4058720|  0.544395|
|3  |apply+mad | 5.445811| 5.7583135| 6.337176| 6.0171690| 6.4262660| 11.211352|


|   |expr      |       min|        lq|      mean|    median|       uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|--------:|----------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.0000000|
|2  |colMads2  |  1.163934|  1.181212|  1.158539|  1.177887|  1.16770|  0.6157729|
|3  |apply+mad | 18.164268| 18.429316| 18.746603| 18.345335| 18.48846| 12.6813199|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMads   | 0.298846| 0.302670| 0.3257863| 0.315836| 0.340448|  0.484881|
|2  |rowMads2  | 0.346665| 0.357423| 0.3930723| 0.377933| 0.404665|  0.847170|
|3  |apply+mad | 5.427983| 5.734754| 6.3040405| 5.950594| 6.495268| 11.590186|


|   |expr      |       min|       lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.160012|  1.18090|  1.206534|  1.196611|  1.188625|  1.747171|
|3  |apply+mad | 18.163144| 18.94722| 19.350233| 18.840770| 19.078591| 23.903156|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x100,benchmark.png)
![](figures/rowMads,integer,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 298.846| 302.670| 325.7863| 315.8360| 340.4480| 484.881|
|1  |colMads | 299.809| 312.454| 338.0440| 327.9945| 347.5825| 884.084|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 1.003222| 1.032326| 1.037625| 1.038496| 1.020956| 1.823301|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585747 84.7    2637877 140.9  2637877 140.9
Vcells 2616802 20.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585741 84.7    2637877 140.9  2637877 140.9
Vcells 2621845 20.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads   | 0.217980| 0.2215415| 0.2394898| 0.2244130| 0.257983| 0.330307|
|2  |colMads2  | 0.314082| 0.3241465| 0.3507988| 0.3328505| 0.373931| 0.462740|
|3  |apply+mad | 0.978945| 1.0147400| 1.1297897| 1.0487160| 1.131820| 3.443020|


|   |expr      |      min|       lq|     mean|   median|      uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.000000|
|2  |colMads2  | 1.440875| 1.463141| 1.464776| 1.483205| 1.44944|  1.400939|
|3  |apply+mad | 4.490985| 4.580361| 4.717486| 4.673152| 4.38719| 10.423697|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowMads   | 0.220440| 0.2235680| 0.2673498| 0.238440| 0.262938| 2.549313|
|2  |rowMads2  | 0.328633| 0.3359165| 0.3638216| 0.353228| 0.383611| 0.458211|
|3  |apply+mad | 0.978060| 1.0269795| 1.1449795| 1.092258| 1.195045| 4.167565|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.490805| 1.502525| 1.360845| 1.481413| 1.458941| 0.179739|
|3  |apply+mad | 4.436854| 4.593589| 4.282701| 4.580848| 4.544971| 1.634780|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x10,benchmark.png)
![](figures/rowMads,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|       lq|     mean|  median|      uq|      max|
|:--|:-------|------:|--------:|--------:|-------:|-------:|--------:|
|1  |colMads | 217.98| 221.5415| 239.4898| 224.413| 257.983|  330.307|
|2  |rowMads | 220.44| 223.5680| 267.3498| 238.440| 262.938| 2549.313|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.011285| 1.009147| 1.116331| 1.062505| 1.019207| 7.718011|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585848 84.7    2637877 140.9  2637877 140.9
Vcells 2617166 20.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585842 84.7    2637877 140.9  2637877 140.9
Vcells 2622209 20.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|         uq|        max|
|:--|:---------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |colMads   |  0.295656|  0.316533|  0.3343443|  0.3296670|  0.3434100|   0.452503|
|2  |colMads2  |  0.379846|  0.404197|  0.4253660|  0.4191225|  0.4367285|   0.572079|
|3  |apply+mad | 50.245210| 53.371718| 57.1159996| 55.6064355| 58.0812035| 184.093628|


|   |expr      |        min|         lq|       mean|     median|         uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colMads2  |   1.284757|   1.276951|   1.272239|   1.271351|   1.271741|   1.264255|
|3  |apply+mad | 169.944835| 168.613438| 170.829868| 168.674558| 169.130787| 406.834050|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|    median|         uq|       max|
|:--|:---------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |rowMads   |  0.295050|  0.3143395|  0.3340036|  0.332498|  0.3504395|  0.402803|
|2  |rowMads2  |  0.379728|  0.4083505|  0.4298702|  0.427596|  0.4442135|  0.505900|
|3  |apply+mad | 51.619140| 53.7842460| 56.4398766| 56.417510| 58.4991300| 63.527704|


|   |expr      |        min|         lq|       mean|     median|        uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|   1.000000|
|2  |rowMads2  |   1.286995|   1.299075|   1.287023|   1.286011|   1.26759|   1.255949|
|3  |apply+mad | 174.950483| 171.102410| 168.979860| 169.677742| 166.93075| 157.714079|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,10x1000,benchmark.png)
![](figures/rowMads,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMads | 295.656| 316.5330| 334.3443| 329.667| 343.4100| 452.503|
|2  |rowMads | 295.050| 314.3395| 334.0036| 332.498| 350.4395| 402.803|


|   |expr    |       min|        lq|      mean|   median|      uq|       max|
|:--|:-------|---------:|---------:|---------:|--------:|-------:|---------:|
|1  |colMads | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowMads | 0.9979503| 0.9930702| 0.9989808| 1.008587| 1.02047| 0.8901665|
_Figure: Benchmarking of colMads() and rowMads() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585965 84.7    2637877 140.9  2637877 140.9
Vcells 2618157 20.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1585959 84.7    2637877 140.9  2637877 140.9
Vcells 2668200 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMads   |  2.942272|  3.020077|  3.181298|  3.129628|  3.313505|   3.779978|
|2  |colMads2  |  3.407839|  3.554172|  3.731820|  3.689872|  3.883986|   4.298708|
|3  |apply+mad | 55.868109| 60.607428| 65.785950| 64.635800| 67.161748| 191.087171|


|   |expr      |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.158234|  1.176848|  1.17305|  1.179013|  1.172169|  1.137231|
|3  |apply+mad | 18.988084| 20.068177| 20.67897| 20.652870| 20.269095| 50.552456|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  2.947811|  3.018476|  3.183026|  3.137061|  3.312021|  3.723253|
|2  |rowMads2  |  3.417335|  3.512784|  3.715402|  3.646804|  3.770717|  4.665031|
|3  |apply+mad | 56.993339| 60.704472| 64.593144| 64.649313| 67.345693| 79.285046|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.159279|  1.163761|  1.167255|  1.162491|  1.138494|  1.252945|
|3  |apply+mad | 19.334122| 20.110964| 20.293001| 20.608245| 20.333716| 21.294563|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,100x1000,benchmark.png)
![](figures/rowMads,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 2.942272| 3.020077| 3.181298| 3.129628| 3.313505| 3.779978|
|2  |rowMads | 2.947811| 3.018476| 3.183026| 3.137061| 3.312021| 3.723253|


|   |expr    |      min|        lq|     mean|   median|        uq|       max|
|:--|:-------|--------:|---------:|--------:|--------:|---------:|---------:|
|1  |colMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMads | 1.001883| 0.9994702| 1.000543| 1.002375| 0.9995521| 0.9849933|
_Figure: Benchmarking of colMads() and rowMads() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586059 84.8    2637877 140.9  2637877 140.9
Vcells 2618751 20.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586062 84.8    2637877 140.9  2637877 140.9
Vcells 2668809 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |colMads   | 2.336892| 2.358777|  2.442022|  2.406602|  2.484985|  3.046779|
|2  |colMads2  | 3.093610| 3.153191|  3.393947|  3.215295|  3.332562|  6.045791|
|3  |apply+mad | 9.716544| 9.897560| 10.735251| 10.162315| 11.158650| 14.205636|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.323814| 1.336790| 1.389810| 1.336031| 1.341079| 1.984322|
|3  |apply+mad | 4.157892| 4.196055| 4.396049| 4.222681| 4.490430| 4.662509|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|       lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMads   | 2.343491| 2.396033|  2.471285|  2.444026|  2.510822|  3.083779|
|2  |rowMads2  | 3.137392| 3.190331|  3.541171|  3.279265|  3.490235|  6.486780|
|3  |apply+mad | 9.760108| 9.904651| 10.700634| 10.124926| 11.243899| 14.246580|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.338769| 1.331506| 1.432927| 1.341747| 1.390077| 2.103517|
|3  |apply+mad | 4.164773| 4.133771| 4.329988| 4.142724| 4.478174| 4.619845|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on integer+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,integer,1000x100,benchmark.png)
![](figures/rowMads,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 2.336892| 2.358777| 2.442022| 2.406602| 2.484985| 3.046779|
|2  |rowMads | 2.343491| 2.396033| 2.471285| 2.444026| 2.510822| 3.083779|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMads | 1.002824| 1.015794| 1.011983| 1.01555| 1.010397| 1.012144|
_Figure: Benchmarking of colMads() and rowMads() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,integer,1000x100,benchmark.png)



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
Ncells 1586185 84.8    2637877 140.9  2637877 140.9
Vcells 2734557 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586170 84.8    2637877 140.9  2637877 140.9
Vcells 2734685 20.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMads   | 0.005023| 0.0058895| 0.0073703| 0.0072025| 0.0082830| 0.020825|
|2  |colMads2  | 0.007547| 0.0088540| 0.0111740| 0.0106985| 0.0125890| 0.027368|
|3  |apply+mad | 0.525501| 0.5562385| 0.6037314| 0.5950895| 0.6171565| 1.159291|


|   |expr      |        min|        lq|      mean|    median|       uq|      max|
|:--|:---------|----------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads   |   1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|2  |colMads2  |   1.502489|  1.503353|  1.516079|  1.485387|  1.51986|  1.31419|
|3  |apply+mad | 104.618953| 94.445793| 81.913643| 82.622631| 74.50881| 55.66824|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   | 0.005276| 0.0059305| 0.0072050| 0.0069085| 0.0081765| 0.015167|
|2  |rowMads2  | 0.007121| 0.0081695| 0.0104274| 0.0101625| 0.0117435| 0.026093|
|3  |apply+mad | 0.503124| 0.5490260| 0.5823565| 0.5900320| 0.6035365| 0.787818|


|   |expr      |       min|       lq|      mean|    median|       uq|      max|
|:--|:---------|---------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowMads   |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|  1.00000|
|2  |rowMads2  |  1.349697|  1.37754|  1.447239|  1.471014|  1.43625|  1.72038|
|3  |apply+mad | 95.360879| 92.57668| 80.826718| 85.406673| 73.81355| 51.94290|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x10,benchmark.png)
![](figures/rowMads,double,10x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMads | 5.276| 5.9305| 7.20500| 6.9085| 8.1765| 15.167|
|1  |colMads | 5.023| 5.8895| 7.37034| 7.2025| 8.2830| 20.825|


|   |expr    |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowMads | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMads | 0.952047| 0.9930866| 1.022948| 1.042556| 1.013025| 1.373047|
_Figure: Benchmarking of colMads() and rowMads() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586290 84.8    2637877 140.9  2637877 140.9
Vcells 2735412 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586278 84.8    2637877 140.9  2637877 140.9
Vcells 2745445 21.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   | 0.387609| 0.4016860| 0.4249306| 0.4154095| 0.4413635|  0.573050|
|2  |colMads2  | 0.407617| 0.4250465| 0.4473068| 0.4386655| 0.4630165|  0.532458|
|3  |apply+mad | 5.513498| 5.7612595| 6.2646385| 5.9813035| 6.3253050| 10.300407|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.051619|  1.058156|  1.052659|  1.055983|  1.049059|  0.929165|
|3  |apply+mad | 14.224381| 14.342694| 14.742735| 14.398572| 14.331283| 17.974709|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   | 0.387394| 0.3904520| 0.4184634| 0.4056415| 0.4343435|  0.595007|
|2  |rowMads2  | 0.403193| 0.4149035| 0.4501886| 0.4336495| 0.4607375|  0.983075|
|3  |apply+mad | 5.473705| 5.6715600| 6.2421362| 5.9617685| 6.2256380| 10.581310|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowMads2  |  1.040783|  1.062624|  1.075813|  1.069046|  1.060768|  1.652208|
|3  |apply+mad | 14.129555| 14.525627| 14.916802| 14.697136| 14.333443| 17.783505|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x100,benchmark.png)
![](figures/rowMads,double,100x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMads | 387.394| 390.452| 418.4634| 405.6415| 434.3435| 595.007|
|1  |colMads | 387.609| 401.686| 424.9306| 415.4095| 441.3635| 573.050|


|   |expr    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowMads | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colMads | 1.000555| 1.028772| 1.015454| 1.02408| 1.016162| 0.9630979|
_Figure: Benchmarking of colMads() and rowMads() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586395 84.8    2637877 140.9  2637877 140.9
Vcells 2735477 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586389 84.8    2637877 140.9  2637877 140.9
Vcells 2745520 21.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMads   | 0.353118| 0.3642130| 0.3916126| 0.3769490| 0.411974| 0.512606|
|2  |colMads2  | 0.378680| 0.3867205| 0.4188162| 0.3978865| 0.442711| 0.550099|
|3  |apply+mad | 1.029027| 1.0555885| 1.1762754| 1.0890455| 1.164870| 3.510240|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.072389| 1.061798| 1.069466| 1.055545| 1.074609| 1.073142|
|3  |apply+mad | 2.914116| 2.898272| 3.003671| 2.889106| 2.827534| 6.847832|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|     mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowMads   | 0.355414| 0.3668490| 0.404559| 0.3808980| 0.4440810| 0.629050|
|2  |rowMads2  | 0.388165| 0.3957605| 0.461923| 0.4206855| 0.4815295| 2.931938|
|3  |apply+mad | 1.033732| 1.0703780| 1.204976| 1.1330220| 1.2743945| 3.445221|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads2  | 1.092149| 1.078810| 1.141794| 1.104457| 1.084328| 4.660898|
|3  |apply+mad | 2.908529| 2.917762| 2.978493| 2.974607| 2.869734| 5.476864|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x10 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x10,benchmark.png)
![](figures/rowMads,double,1000x10,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|  median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|-------:|-------:|-------:|
|1  |colMads | 353.118| 364.213| 391.6126| 376.949| 411.974| 512.606|
|2  |rowMads | 355.414| 366.849| 404.5590| 380.898| 444.081| 629.050|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.006502| 1.007238| 1.033059| 1.010476| 1.077935| 1.227161|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586502 84.8    2637877 140.9  2637877 140.9
Vcells 2736491 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586490 84.8    2637877 140.9  2637877 140.9
Vcells 2746524 21.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|       mean|     median|         uq|        max|
|:--|:---------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |colMads   |  0.382807|  0.403691|  0.4295108|  0.4171655|  0.4503000|   0.593836|
|2  |colMads2  |  0.434122|  0.464726|  0.4910723|  0.4837630|  0.5125815|   0.690718|
|3  |apply+mad | 50.817107| 54.438832| 57.6633702| 55.7730565| 58.7889060| 184.215137|


|   |expr      |        min|         lq|       mean|     median|         uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colMads2  |   1.134049|   1.151192|   1.143329|   1.159643|   1.138311|   1.163146|
|3  |apply+mad | 132.748636| 134.852726| 134.253589| 133.695276| 130.554977| 310.212141|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|         lq|       mean|     median|        uq|       max|
|:--|:---------|---------:|----------:|----------:|----------:|---------:|---------:|
|1  |rowMads   |  0.382407|  0.4067970|  0.4296683|  0.4258650|  0.450953|  0.496252|
|2  |rowMads2  |  0.432591|  0.4655555|  0.4893038|  0.4851365|  0.512618|  0.621698|
|3  |apply+mad | 51.268047| 53.6658705| 56.7073145| 56.2841055| 59.221201| 68.471413|


|   |expr      |        min|         lq|       mean|     median|         uq|        max|
|:--|:---------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowMads   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowMads2  |   1.131232|   1.144442|   1.138794|   1.139179|   1.136744|   1.252787|
|3  |apply+mad | 134.066706| 131.922975| 131.979272| 132.164196| 131.324554| 137.977102|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+10x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,10x1000,benchmark.png)
![](figures/rowMads,double,10x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMads | 382.807| 403.691| 429.5108| 417.1655| 450.300| 593.836|
|2  |rowMads | 382.407| 406.797| 429.6683| 425.8650| 450.953| 496.252|


|   |expr    |       min|       lq|     mean|   median|      uq|       max|
|:--|:-------|---------:|--------:|--------:|--------:|-------:|---------:|
|1  |colMads | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowMads | 0.9989551| 1.007694| 1.000367| 1.020854| 1.00145| 0.8356718|
_Figure: Benchmarking of colMads() and rowMads() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586613 84.8    2637877 140.9  2637877 140.9
Vcells 2736562 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586607 84.8    2637877 140.9  2637877 140.9
Vcells 2836605 21.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMads   |  3.933094|  4.062366|  4.285852|  4.226807|  4.330383|   5.771460|
|2  |colMads2  |  4.023977|  4.144253|  4.439453|  4.307465|  4.455806|   8.277696|
|3  |apply+mad | 56.605128| 61.363200| 65.351352| 64.591562| 66.818513| 193.474285|


|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colMads2  |  1.023107|  1.020158|  1.035839|  1.019082|  1.028964|  1.434246|
|3  |apply+mad | 14.392010| 15.105288| 15.248158| 15.281408| 15.430162| 33.522590|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  3.944200|  4.172375|  4.368599|  4.256805|  4.466900|   5.823995|
|2  |rowMads2  |  4.033679|  4.239525|  4.515799|  4.368276|  4.600107|   8.530871|
|3  |apply+mad | 55.814794| 60.679370| 65.510716| 64.508677| 66.988560| 198.322614|


|   |expr      |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMads   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowMads2  |  1.022686|  1.016094|  1.033695|  1.026186|  1.029821|  1.46478|
|3  |apply+mad | 14.151106| 14.543127| 14.995819| 15.154248| 14.996655| 34.05268|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+100x1000 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,100x1000,benchmark.png)
![](figures/rowMads,double,100x1000,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.933094| 4.062366| 4.285852| 4.226807| 4.330383| 5.771460|
|2  |rowMads | 3.944200| 4.172375| 4.368599| 4.256805| 4.466900| 5.823995|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMads | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMads | 1.002824| 1.02708| 1.019307| 1.007097| 1.031525| 1.009103|
_Figure: Benchmarking of colMads() and rowMads() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586716 84.8    2637877 140.9  2637877 140.9
Vcells 2737784 20.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMads = colMads(X, na.rm = FALSE), colMads2 = colMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 2L, FUN = mad, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1586710 84.8    2637877 140.9  2637877 140.9
Vcells 2837827 21.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMads = rowMads(X, na.rm = FALSE), rowMads2 = rowMads2(X, na.rm = FALSE), 
+     `apply+mad` = apply(X, MARGIN = 1L, FUN = mad, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMads   |  3.665775|  3.812077|  3.936279|  3.899311|  3.986988|  4.985389|
|2  |colMads2  |  3.787391|  3.917586|  4.126436|  3.995660|  4.150835|  6.987175|
|3  |apply+mad | 10.264761| 10.543083| 11.641969| 11.136250| 13.017656| 14.060828|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMads2  | 1.033176| 1.027678| 1.048309| 1.024709| 1.041095| 1.401531|
|3  |apply+mad | 2.800161| 2.765706| 2.957608| 2.855953| 3.265035| 2.820407|
_Table: Benchmarking of rowMads(), rowMads2() and apply+mad() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMads   |  3.686515|  3.818141|  3.993140|  3.903688|  4.028683|   6.294051|
|2  |rowMads2  |  3.795821|  3.959496|  4.219498|  4.053773|  4.218845|   6.475367|
|3  |apply+mad | 10.407275| 10.720933| 12.964329| 11.150048| 13.008361| 128.234902|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMads   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMads2  | 1.029650| 1.037022| 1.056687| 1.038447| 1.047202|  1.028808|
|3  |apply+mad | 2.823066| 2.807893| 3.246650| 2.856286| 3.228937| 20.373985|
_Figure: Benchmarking of colMads(), colMads2() and apply+mad() on double+1000x100 data  as well as rowMads(), rowMads2() and apply+mad() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMads,double,1000x100,benchmark.png)
![](figures/rowMads,double,1000x100,benchmark.png)
_Table: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMads | 3.665775| 3.812077| 3.936279| 3.899311| 3.986988| 4.985389|
|2  |rowMads | 3.686515| 3.818141| 3.993140| 3.903688| 4.028683| 6.294051|


|   |expr    |      min|       lq|     mean|   median|       uq|    max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|------:|
|1  |colMads | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000|
|2  |rowMads | 1.005658| 1.001591| 1.014445| 1.001122| 1.010458| 1.2625|
_Figure: Benchmarking of colMads() and rowMads() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMads_vs_rowMads,double,1000x100,benchmark.png)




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
Total processing time was 1.27 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMads')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:10:33 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



