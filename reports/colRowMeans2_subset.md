




[matrixStats]: Benchmark report

---------------------------------------




# colMeans2() and rowMeans2() benchmarks  on subsetted computation

This report benchmark the performance of colMeans2() and rowMeans2() on subsetted computation.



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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3165221 169.1    4823098 257.6  4823098 257.6
Vcells 6103577  46.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163588 169.0    4823098 257.6  4823098 257.6
Vcells 6098948  46.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.001271| 0.001344| 0.0028908| 0.0014210| 0.0017115| 0.106591|
|2  |colMeans2(X, rows, cols) | 0.001434| 0.001541| 0.0020479| 0.0017215| 0.0023010| 0.004777|
|3  |colMeans2(X[rows, cols]) | 0.001797| 0.002162| 0.0027618| 0.0024055| 0.0028070| 0.007761|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.128246| 1.146577| 0.7084375| 1.211471| 1.344435| 0.0448162|
|3  |colMeans2(X[rows, cols]) | 1.413847| 1.608631| 0.9553890| 1.692822| 1.640082| 0.0728110|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.001056| 0.0010900| 0.0011630| 0.0011130| 0.0011755| 0.002817|
|2  |rowMeans2(X, cols, rows) | 0.001195| 0.0012545| 0.0023034| 0.0012825| 0.0013660| 0.098378|
|3  |rowMeans2(X[cols, rows]) | 0.001565| 0.0018595| 0.0020191| 0.0019300| 0.0020630| 0.006475|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMeans2(X, cols, rows) | 1.131629| 1.150917| 1.980619| 1.152291| 1.162059| 34.922968|
|3  |rowMeans2(X[cols, rows]) | 1.482008| 1.705963| 1.736109| 1.734052| 1.754998|  2.298545|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+10x10 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,10x10,benchmark.png)
![](figures/rowMeans2_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|     max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|-------:|
|2  |rowMeans2_X_S | 1.056| 1.090| 1.16298|  1.113| 1.1755|   2.817|
|1  |colMeans2_X_S | 1.271| 1.344| 2.89077|  1.421| 1.7115| 106.591|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|1  |colMeans2_X_S | 1.203599| 1.233027| 2.485657| 1.27673| 1.455976| 37.83848|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162026 168.9    4823098 257.6  4823098 257.6
Vcells 5766417  44.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162020 168.9    4823098 257.6  4823098 257.6
Vcells 5771500  44.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.005731| 0.006219| 0.0063937| 0.0063505| 0.0064845| 0.009936|
|2  |colMeans2(X, rows, cols) | 0.006716| 0.007260| 0.0074556| 0.0073945| 0.0075525| 0.009221|
|3  |colMeans2(X[rows, cols]) | 0.013419| 0.013931| 0.0146828| 0.0140740| 0.0142035| 0.058978|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.171872| 1.167390| 1.166094| 1.164397| 1.164700| 0.9280395|
|3  |colMeans2(X[rows, cols]) | 2.341476| 2.240071| 2.296460| 2.216203| 2.190377| 5.9357890|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.005770| 0.0062020| 0.0066333| 0.0063760| 0.0066535| 0.012439|
|2  |rowMeans2(X, cols, rows) | 0.006968| 0.0073835| 0.0076811| 0.0075120| 0.0076780| 0.014387|
|3  |rowMeans2(X[cols, rows]) | 0.013527| 0.0139900| 0.0150848| 0.0141905| 0.0145025| 0.057645|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2(X, cols, rows) | 1.207626| 1.190503| 1.157951| 1.178168| 1.153979| 1.156604|
|3  |rowMeans2(X[cols, rows]) | 2.344367| 2.255724| 2.274087| 2.225612| 2.179680| 4.634215|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+100x100 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,100x100,benchmark.png)
![](figures/rowMeans2_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colMeans2_X_S | 5.731| 6.219| 6.39367| 6.3505| 6.4845|  9.936|
|2  |rowMeans2_X_S | 5.770| 6.202| 6.63332| 6.3760| 6.6535| 12.439|


|   |expr          |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.006805| 0.9972664| 1.037482| 1.004015| 1.026062| 1.251912|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162779 169.0    4823098 257.6  4823098 257.6
Vcells 5770481  44.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162773 169.0    4823098 257.6  4823098 257.6
Vcells 5775564  44.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.006804| 0.0070255| 0.0072220| 0.0071795| 0.0073115| 0.010020|
|2  |colMeans2(X, rows, cols) | 0.007686| 0.0079740| 0.0085421| 0.0080900| 0.0082850| 0.044925|
|3  |colMeans2(X[rows, cols]) | 0.014346| 0.0146565| 0.0151199| 0.0149055| 0.0150650| 0.024129|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.129630| 1.135008| 1.182798| 1.126819| 1.133146| 4.483533|
|3  |colMeans2(X[rows, cols]) | 2.108466| 2.086186| 2.093608| 2.076119| 2.060453| 2.408084|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.006879| 0.0070265| 0.0075684| 0.0071860| 0.0073695| 0.036908|
|2  |rowMeans2(X, cols, rows) | 0.008555| 0.0087920| 0.0090502| 0.0089415| 0.0090840| 0.019055|
|3  |rowMeans2(X[cols, rows]) | 0.016062| 0.0165470| 0.0170053| 0.0167120| 0.0169670| 0.025815|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.243640| 1.251263| 1.195789| 1.244295| 1.232648| 0.5162837|
|3  |rowMeans2(X[cols, rows]) | 2.334932| 2.354942| 2.246895| 2.325633| 2.302327| 0.6994419|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+1000x10 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,1000x10,benchmark.png)
![](figures/rowMeans2_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMeans2_X_S | 6.804| 7.0255| 7.22195| 7.1795| 7.3115| 10.020|
|2  |rowMeans2_X_S | 6.879| 7.0265| 7.56835| 7.1860| 7.3695| 36.908|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.011023| 1.000142| 1.047965| 1.000905| 1.007933| 3.683433|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162976 169.0    4823098 257.6  4823098 257.6
Vcells 5771320  44.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3162979 169.0    4823098 257.6  4823098 257.6
Vcells 5776418  44.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.006137| 0.0063555| 0.0068541| 0.0064640| 0.0066255| 0.033153|
|2  |colMeans2(X, rows, cols) | 0.008776| 0.0090015| 0.0092458| 0.0091045| 0.0092470| 0.020413|
|3  |colMeans2(X[rows, cols]) | 0.014628| 0.0149045| 0.0153728| 0.0151150| 0.0154030| 0.023322|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.430015| 1.416332| 1.348955| 1.408493| 1.395668| 0.6157211|
|3  |colMeans2(X[rows, cols]) | 2.383575| 2.345134| 2.242870| 2.338335| 2.324806| 0.7034657|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.007432| 0.0079745| 0.0095208| 0.0084355| 0.0090975| 0.082845|
|2  |rowMeans2(X, cols, rows) | 0.010272| 0.0108365| 0.0121621| 0.0113780| 0.0121210| 0.045375|
|3  |rowMeans2(X[cols, rows]) | 0.016470| 0.0174535| 0.0194635| 0.0185425| 0.0206420| 0.040486|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.382131| 1.358894| 1.277422| 1.348823| 1.332344| 0.5477096|
|3  |rowMeans2(X[cols, rows]) | 2.216093| 2.188664| 2.044304| 2.198151| 2.268975| 0.4886958|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+10x1000 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,10x1000,benchmark.png)
![](figures/rowMeans2_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMeans2_X_S | 6.137| 6.3555| 6.85407| 6.4640| 6.6255| 33.153|
|2  |rowMeans2_X_S | 7.432| 7.9745| 9.52084| 8.4355| 9.0975| 82.845|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.211015| 1.25474| 1.389078| 1.304997| 1.373104| 2.498869|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163184 169.0    4823098 257.6  4823098 257.6
Vcells 5793998  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163178 169.0    4823098 257.6  4823098 257.6
Vcells 5844081  44.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.049065| 0.0504345| 0.0538056| 0.0508785| 0.0520885| 0.111227|
|2  |colMeans2(X, rows, cols) | 0.059893| 0.0617675| 0.0659532| 0.0626725| 0.0654300| 0.100122|
|3  |colMeans2(X[rows, cols]) | 0.122162| 0.1251000| 0.1367008| 0.1279120| 0.1331560| 0.281338|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.220687| 1.224707| 1.225769| 1.231807| 1.256131| 0.9001591|
|3  |colMeans2(X[rows, cols]) | 2.489799| 2.480445| 2.540645| 2.514068| 2.556342| 2.5294038|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.048515| 0.0491380| 0.0511394| 0.0499970| 0.0510195| 0.101280|
|2  |rowMeans2(X, cols, rows) | 0.074261| 0.0751900| 0.0776634| 0.0759665| 0.0776945| 0.127497|
|3  |rowMeans2(X[cols, rows]) | 0.110944| 0.1130115| 0.1159431| 0.1142425| 0.1175170| 0.145390|


|   |expr                     |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2_X_S            | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2(X, cols, rows) | 1.530681| 1.53018| 1.518659| 1.519421| 1.522839| 1.258857|
|3  |rowMeans2(X[cols, rows]) | 2.286798| 2.29988| 2.267196| 2.284987| 2.303374| 1.435525|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+100x1000 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,100x1000,benchmark.png)
![](figures/rowMeans2_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowMeans2_X_S | 48.515| 49.1380| 51.13943| 49.9970| 51.0195| 101.280|
|1  |colMeans2_X_S | 49.065| 50.4345| 53.80557| 50.8785| 52.0885| 111.227|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans2_X_S | 1.011337| 1.026385| 1.052135| 1.017631| 1.020953| 1.098213|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163396 169.0    4823098 257.6  4823098 257.6
Vcells 5794782  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163390 169.0    4823098 257.6  4823098 257.6
Vcells 5844865  44.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.055346| 0.0568780| 0.0587504| 0.0572885| 0.0590480| 0.092499|
|2  |colMeans2(X, rows, cols) | 0.059414| 0.0607625| 0.0647988| 0.0619670| 0.0638585| 0.110324|
|3  |colMeans2(X[rows, cols]) | 0.121677| 0.1253740| 0.1325822| 0.1271085| 0.1346405| 0.245721|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.073501| 1.068295| 1.102951| 1.081666| 1.081468| 1.192705|
|3  |colMeans2(X[rows, cols]) | 2.198479| 2.204262| 2.256704| 2.218744| 2.280187| 2.656472|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.061274| 0.0647310| 0.0704941| 0.0679280| 0.0722315| 0.109680|
|2  |rowMeans2(X, cols, rows) | 0.086696| 0.0906865| 0.0999252| 0.0933470| 0.0983380| 0.207192|
|3  |rowMeans2(X[cols, rows]) | 0.146960| 0.1532190| 0.1653037| 0.1589145| 0.1707490| 0.243688|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2(X, cols, rows) | 1.414891| 1.400975| 1.417498| 1.374205| 1.361428| 1.889059|
|3  |rowMeans2(X[cols, rows]) | 2.398407| 2.367011| 2.344931| 2.339455| 2.363913| 2.221809|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on integer+1000x100 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,integer,1000x100,benchmark.png)
![](figures/rowMeans2_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|-------:|
|1  |colMeans2_X_S | 55.346| 56.878| 58.75039| 57.2885| 59.0480|  92.499|
|2  |rowMeans2_X_S | 61.274| 64.731| 70.49406| 67.9280| 72.2315| 109.680|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.107108| 1.138067| 1.199891| 1.185718| 1.223267| 1.185742|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,integer,1000x100,benchmark.png)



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
Ncells 3163620  169    4823098 257.6  4823098 257.6
Vcells 5885894   45   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163605  169    4823098 257.6  4823098 257.6
Vcells 5886062   45   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.001048| 0.0010845| 0.0013909| 0.0011105| 0.0011710| 0.022355|
|2  |colMeans2(X, rows, cols) | 0.001220| 0.0012790| 0.0013857| 0.0013020| 0.0014025| 0.003927|
|3  |colMeans2(X[rows, cols]) | 0.001652| 0.0018925| 0.0021503| 0.0019670| 0.0021100| 0.007795|


|   |expr                     |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.164122| 1.179345| 0.9963045| 1.172445| 1.197694| 0.1756654|
|3  |colMeans2(X[rows, cols]) | 1.576336| 1.745044| 1.5460068| 1.771274| 1.801879| 0.3486916|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.001065| 0.0011015| 0.0012103| 0.001137| 0.0012520| 0.003157|
|2  |rowMeans2(X, cols, rows) | 0.001230| 0.0012815| 0.0016495| 0.001302| 0.0013770| 0.031124|
|3  |rowMeans2(X[cols, rows]) | 0.001577| 0.0018615| 0.0020286| 0.001912| 0.0020305| 0.008445|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2(X, cols, rows) | 1.154930| 1.163414| 1.362857| 1.145119| 1.099840| 9.858727|
|3  |rowMeans2(X[cols, rows]) | 1.480751| 1.689968| 1.676066| 1.681618| 1.621805| 2.675008|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+10x10 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,10x10,benchmark.png)
![](figures/rowMeans2_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colMeans2_X_S | 1.048| 1.0845| 1.39088| 1.1105| 1.171| 22.355|
|2  |rowMeans2_X_S | 1.065| 1.1015| 1.21034| 1.1370| 1.252|  3.157|


|   |expr          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2_X_S | 1.016221| 1.015675| 0.8701973| 1.023863| 1.069172| 0.1412212|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163819  169    4823098 257.6  4823098 257.6
Vcells 5891848   45   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3163813 169.0    4823098 257.6  4823098 257.6
Vcells 5901931  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.005874| 0.0064275| 0.0066348| 0.0065585| 0.0066780| 0.013440|
|2  |colMeans2(X, rows, cols) | 0.007493| 0.0081270| 0.0085902| 0.0083135| 0.0085065| 0.022471|
|3  |colMeans2(X[rows, cols]) | 0.021733| 0.0222105| 0.0232295| 0.0224450| 0.0227155| 0.070098|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.275621| 1.264411| 1.294709| 1.267592| 1.273810| 1.671949|
|3  |colMeans2(X[rows, cols]) | 3.699864| 3.455543| 3.501135| 3.422276| 3.401542| 5.215625|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMeans2_X_S            | 0.005984| 0.0065060| 0.0068258| 0.0067090| 0.006890| 0.014842|
|2  |rowMeans2(X, cols, rows) | 0.007409| 0.0079580| 0.0081349| 0.0081095| 0.008295| 0.009890|
|3  |rowMeans2(X[cols, rows]) | 0.013531| 0.0140325| 0.0150498| 0.0143425| 0.014685| 0.062991|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.238135| 1.223179| 1.191781| 1.208749| 1.203919| 0.6663522|
|3  |rowMeans2(X[cols, rows]) | 2.261197| 2.156855| 2.204838| 2.137800| 2.131350| 4.2441046|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+100x100 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,100x100,benchmark.png)
![](figures/rowMeans2_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|    uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colMeans2_X_S | 5.874| 6.4275| 6.63484| 6.5585| 6.678| 13.440|
|2  |rowMeans2_X_S | 5.984| 6.5060| 6.82582| 6.7090| 6.890| 14.842|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.018727| 1.012213| 1.028784| 1.022947| 1.031746| 1.104316|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164029  169    4823098 257.6  4823098 257.6
Vcells 5893264   45   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164023 169.0    4823098 257.6  4823098 257.6
Vcells 5903347  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.006836| 0.0071145| 0.0073630| 0.0072180| 0.0073815| 0.011030|
|2  |colMeans2(X, rows, cols) | 0.007991| 0.0083595| 0.0087600| 0.0084805| 0.0086080| 0.035087|
|3  |colMeans2(X[rows, cols]) | 0.022691| 0.0230025| 0.0234855| 0.0231275| 0.0233585| 0.035240|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.168959| 1.174995| 1.189732| 1.174910| 1.166159| 3.181052|
|3  |colMeans2(X[rows, cols]) | 3.319339| 3.233186| 3.189650| 3.204142| 3.164465| 3.194923|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.006950| 0.0071875| 0.0077840| 0.0073325| 0.0075685| 0.042166|
|2  |rowMeans2(X, cols, rows) | 0.007960| 0.0083740| 0.0087257| 0.0085245| 0.0086845| 0.023731|
|3  |rowMeans2(X[cols, rows]) | 0.015903| 0.0165485| 0.0171852| 0.0167445| 0.0171090| 0.030991|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.145324| 1.165078| 1.120987| 1.162564| 1.147453| 0.5627994|
|3  |rowMeans2(X[cols, rows]) | 2.288201| 2.302400| 2.207772| 2.283600| 2.260554| 0.7349760|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+1000x10 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,1000x10,benchmark.png)
![](figures/rowMeans2_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMeans2_X_S | 6.836| 7.1145| 7.36303| 7.2180| 7.3815| 11.030|
|2  |rowMeans2_X_S | 6.950| 7.1875| 7.78398| 7.3325| 7.5685| 42.166|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.016676| 1.010261| 1.057171| 1.015863| 1.025334| 3.822847|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164235  169    4823098 257.6  4823098 257.6
Vcells 5893401   45   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164229 169.0    4823098 257.6  4823098 257.6
Vcells 5903484  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.007773| 0.008092| 0.0091556| 0.0082745| 0.0084960| 0.056459|
|2  |colMeans2(X, rows, cols) | 0.010212| 0.010692| 0.0113475| 0.0109100| 0.0111535| 0.033455|
|3  |colMeans2(X[rows, cols]) | 0.017057| 0.017487| 0.0184336| 0.0178435| 0.0183730| 0.038329|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMeans2(X, rows, cols) | 1.313778| 1.321305| 1.239410| 1.318509| 1.312794| 0.5925539|
|3  |colMeans2(X[rows, cols]) | 2.194391| 2.161023| 2.013377| 2.156445| 2.162547| 0.6788820|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.007783| 0.0080265| 0.0085218| 0.008131| 0.0082785| 0.041570|
|2  |rowMeans2(X, cols, rows) | 0.009825| 0.0101480| 0.0104532| 0.010371| 0.0105390| 0.014979|
|3  |rowMeans2(X[cols, rows]) | 0.015573| 0.0159485| 0.0167536| 0.016175| 0.0165080| 0.037131|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.262367| 1.264312| 1.226652| 1.275489| 1.273057| 0.3603320|
|3  |rowMeans2(X[cols, rows]) | 2.000899| 1.986981| 1.965981| 1.989300| 1.994081| 0.8932163|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+10x1000 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,10x1000,benchmark.png)
![](figures/rowMeans2_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMeans2_X_S | 7.783| 8.0265| 8.52175| 8.1310| 8.2785| 41.570|
|1  |colMeans2_X_S | 7.773| 8.0920| 9.15556| 8.2745| 8.4960| 56.459|


|   |expr          |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans2_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans2_X_S | 0.9987151| 1.008161| 1.074376| 1.017648| 1.026273| 1.358167|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164434 169.0    4823098 257.6  4823098 257.6
Vcells 5938853  45.4   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164428 169.0    4823098 257.6  4823098 257.6
Vcells 6038936  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.057218| 0.060533| 0.0698259| 0.0627505| 0.0696030| 0.135651|
|2  |colMeans2(X, rows, cols) | 0.075578| 0.084273| 0.1066328| 0.0910730| 0.1101585| 0.255060|
|3  |colMeans2(X[rows, cols]) | 0.226659| 0.247575| 0.2822214| 0.2562185| 0.2850535| 0.791945|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.320878| 1.392183| 1.527125| 1.451351| 1.582669| 1.880266|
|3  |colMeans2(X[rows, cols]) | 3.961323| 4.089918| 4.041790| 4.083131| 4.095420| 5.838107|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.052309| 0.0527875| 0.0554660| 0.053426| 0.0556805| 0.176803|
|2  |rowMeans2(X, cols, rows) | 0.091689| 0.0923145| 0.0962936| 0.093775| 0.0972650| 0.194353|
|3  |rowMeans2(X[cols, rows]) | 0.121212| 0.1299445| 0.1354244| 0.134321| 0.1374005| 0.172423|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2(X, cols, rows) | 1.752834| 1.748795| 1.736083| 1.755232| 1.746841| 1.0992630|
|3  |rowMeans2(X[cols, rows]) | 2.317230| 2.461653| 2.441577| 2.514150| 2.467659| 0.9752267|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+100x1000 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,100x1000,benchmark.png)
![](figures/rowMeans2_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|     max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|-------:|
|2  |rowMeans2_X_S | 52.309| 52.7875| 55.46598| 53.4260| 55.6805| 176.803|
|1  |colMeans2_X_S | 57.218| 60.5330| 69.82586| 62.7505| 69.6030| 135.651|


|   |expr          |      min|      lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|---------:|
|2  |rowMeans2_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMeans2_X_S | 1.093846| 1.14673| 1.258895| 1.174531| 1.250043| 0.7672438|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164646 169.1    4823098 257.6  4823098 257.6
Vcells 5938996  45.4   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2_X_S = colMeans2(X_S, na.rm = FALSE), `colMeans2(X, rows, cols)` = colMeans2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMeans2(X[rows, cols])` = colMeans2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3164640 169.1    4823098 257.6  4823098 257.6
Vcells 6039079  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2_X_S = rowMeans2(X_S, na.rm = FALSE), `rowMeans2(X, cols, rows)` = rowMeans2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMeans2(X[cols, rows])` = rowMeans2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2_X_S            | 0.052763| 0.0534085| 0.0556462| 0.0556670| 0.0573930| 0.068618|
|2  |colMeans2(X, rows, cols) | 0.060367| 0.0609525| 0.0641103| 0.0628315| 0.0651800| 0.107669|
|3  |colMeans2(X[rows, cols]) | 0.121803| 0.1249690| 0.1307644| 0.1287765| 0.1322975| 0.245231|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMeans2(X, rows, cols) | 1.144116| 1.141251| 1.152106| 1.128703| 1.135679| 1.569107|
|3  |colMeans2(X[rows, cols]) | 2.308493| 2.339871| 2.349925| 2.313336| 2.305116| 3.573858|
_Table: Benchmarking of rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2_X_S            | 0.054231| 0.0551875| 0.0571823| 0.0563545| 0.0574380| 0.091993|
|2  |rowMeans2(X, cols, rows) | 0.090219| 0.0910585| 0.0935737| 0.0925055| 0.0939105| 0.111720|
|3  |rowMeans2(X[cols, rows]) | 0.131127| 0.1356210| 0.1422741| 0.1393085| 0.1432150| 0.275943|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2(X, cols, rows) | 1.663606| 1.649984| 1.636411| 1.641493| 1.634989| 1.214440|
|3  |rowMeans2(X[cols, rows]) | 2.417934| 2.457459| 2.488078| 2.472003| 2.493384| 2.999609|
_Figure: Benchmarking of colMeans2_X_S(), colMeans2(X, rows, cols)() and colMeans2(X[rows, cols])() on double+1000x100 data  as well as rowMeans2_X_S(), rowMeans2(X, cols, rows)() and rowMeans2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2_X_S,double,1000x100,benchmark.png)
![](figures/rowMeans2_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMeans2_X_S | 52.763| 53.4085| 55.64618| 55.6670| 57.393| 68.618|
|2  |rowMeans2_X_S | 54.231| 55.1875| 57.18231| 56.3545| 57.438| 91.993|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMeans2_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMeans2_X_S | 1.027823| 1.033309| 1.027605| 1.01235| 1.000784| 1.340654|
_Figure: Benchmarking of colMeans2_X_S() and rowMeans2_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_X_S_vs_rowMeans2_X_S,double,1000x100,benchmark.png)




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
Total processing time was 25.38 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMeans2_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:06:48 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>

