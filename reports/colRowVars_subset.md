





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks  on subsetted computation

This report benchmark the performance of colVars() and rowVars() on subsetted computation.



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
Ncells 2735292 146.1    4703850 251.3  4703850 251.3
Vcells 3459786  26.4    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2732772 146.0    4703850 251.3  4703850 251.3
Vcells 3453569  26.4    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S            | 0.001714| 0.001872| 0.0021675| 0.001966| 0.0021615| 0.013154|
|2  |colVars(X, rows, cols) | 0.002030| 0.002172| 0.0023537| 0.002253| 0.0024100| 0.005099|
|3  |colVars(X[rows, cols]) | 0.002649| 0.002802| 0.0030080| 0.002909| 0.0030705| 0.006175|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X, rows, cols) | 1.184364| 1.160256| 1.085900| 1.145982| 1.114966| 0.3876387|
|3  |colVars(X[rows, cols]) | 1.545508| 1.496795| 1.387749| 1.479654| 1.420541| 0.4694390|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.001660| 0.0018380| 0.0020780| 0.0019550| 0.0020810| 0.012802|
|2  |rowVars(X, cols, rows) | 0.001973| 0.0021315| 0.0022842| 0.0022230| 0.0023640| 0.003810|
|3  |rowVars(X[cols, rows]) | 0.002554| 0.0027480| 0.0030068| 0.0028795| 0.0031125| 0.006802|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X, cols, rows) | 1.188554| 1.159684| 1.099210| 1.137084| 1.135992| 0.2976097|
|3  |rowVars(X[cols, rows]) | 1.538554| 1.495103| 1.446961| 1.472890| 1.495675| 0.5313232|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+10x10 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x10,benchmark.png)
![](figures/rowVars_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowVars_X_S | 1.660| 1.838| 2.07801|  1.955| 2.0810| 12.802|
|1  |colVars_X_S | 1.714| 1.872| 2.16751|  1.966| 2.1615| 13.154|


|   |expr        |     min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.03253| 1.018498| 1.04307| 1.005627| 1.038683| 1.027496|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2731545 145.9    4703850 251.3  4703850 251.3
Vcells 3120270  23.9    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2731533 145.9    4703850 251.3  4703850 251.3
Vcells 3125343  23.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.021175| 0.0222555| 0.0238634| 0.0230565| 0.0242385| 0.049149|
|2  |colVars(X, rows, cols) | 0.023305| 0.0247470| 0.0259376| 0.0256315| 0.0267090| 0.038900|
|3  |colVars(X[rows, cols]) | 0.036749| 0.0383050| 0.0404319| 0.0400500| 0.0418435| 0.056877|


|   |expr                   |     min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X, rows, cols) | 1.10059| 1.111950| 1.086922| 1.111682| 1.101925| 0.7914708|
|3  |colVars(X[rows, cols]) | 1.73549| 1.721148| 1.694306| 1.737037| 1.726324| 1.1572362|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.020857| 0.0220695| 0.0230747| 0.0229630| 0.0239380| 0.037330|
|2  |rowVars(X, cols, rows) | 0.023213| 0.0243185| 0.0257242| 0.0253325| 0.0265790| 0.043413|
|3  |rowVars(X[cols, rows]) | 0.036620| 0.0373360| 0.0398792| 0.0396970| 0.0413725| 0.056314|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.112960| 1.101905| 1.114820| 1.103188| 1.110327| 1.162952|
|3  |rowVars(X[cols, rows]) | 1.755766| 1.691747| 1.728263| 1.728738| 1.728319| 1.508545|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+100x100 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x100,benchmark.png)
![](figures/rowVars_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 20.857| 22.0695| 23.07474| 22.9630| 23.9380| 37.330|
|1  |colVars_X_S | 21.175| 22.2555| 23.86338| 23.0565| 24.2385| 49.149|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.015247| 1.008428| 1.034178| 1.004072| 1.012553| 1.316609|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2732935 146.0    4703850 251.3  4703850 251.3
Vcells 3124692  23.9    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2732929 146.0    4703850 251.3  4703850 251.3
Vcells 3129775  23.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.021112| 0.0218510| 0.0234397| 0.0232065| 0.0240440| 0.037965|
|2  |colVars(X, rows, cols) | 0.023992| 0.0244615| 0.0264851| 0.0261145| 0.0278495| 0.038708|
|3  |colVars(X[rows, cols]) | 0.037710| 0.0385780| 0.0412512| 0.0408645| 0.0426680| 0.068725|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X, rows, cols) | 1.136415| 1.119468| 1.129925| 1.125310| 1.158272| 1.019571|
|3  |colVars(X[rows, cols]) | 1.786188| 1.765503| 1.759884| 1.760908| 1.774580| 1.810220|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.021278| 0.0221010| 0.0233333| 0.0229020| 0.0243065| 0.038006|
|2  |rowVars(X, cols, rows) | 0.024992| 0.0260265| 0.0278741| 0.0272600| 0.0287620| 0.051248|
|3  |rowVars(X[cols, rows]) | 0.037373| 0.0390885| 0.0416511| 0.0408665| 0.0435710| 0.055766|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.174546| 1.177616| 1.194606| 1.190289| 1.183305| 1.348419|
|3  |rowVars(X[cols, rows]) | 1.756415| 1.768630| 1.785049| 1.784407| 1.792566| 1.467295|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+1000x10 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x10,benchmark.png)
![](figures/rowVars_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 21.278| 22.101| 23.33332| 22.9020| 24.3065| 38.006|
|1  |colVars_X_S | 21.112| 21.851| 23.43971| 23.2065| 24.0440| 37.965|


|   |expr        |       min|        lq|    mean|   median|        uq|       max|
|:--|:-----------|---------:|---------:|-------:|--------:|---------:|---------:|
|2  |rowVars_X_S | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars_X_S | 0.9921985| 0.9886883| 1.00456| 1.013296| 0.9892004| 0.9989212|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733052 146.0    4703850 251.3  4703850 251.3
Vcells 3125445  23.9    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733040 146.0    4703850 251.3  4703850 251.3
Vcells 3130518  23.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.018661| 0.0202005| 0.0221576| 0.0210120| 0.0217280| 0.044715|
|2  |colVars(X, rows, cols) | 0.021977| 0.0236245| 0.0249889| 0.0245570| 0.0252415| 0.048891|
|3  |colVars(X[rows, cols]) | 0.034656| 0.0371535| 0.0409262| 0.0387555| 0.0404455| 0.071301|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X, rows, cols) | 1.177697| 1.169501| 1.127777| 1.168713| 1.161704| 1.093392|
|3  |colVars(X[rows, cols]) | 1.857135| 1.839237| 1.847048| 1.844446| 1.861446| 1.594566|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.018442| 0.019427| 0.0205022| 0.0201105| 0.0211325| 0.034924|
|2  |rowVars(X, cols, rows) | 0.021627| 0.022464| 0.0240737| 0.0234470| 0.0245940| 0.041500|
|3  |rowVars(X[cols, rows]) | 0.035231| 0.036584| 0.0384045| 0.0379615| 0.0396515| 0.051607|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.172704| 1.156329| 1.174201| 1.165908| 1.163800| 1.188295|
|3  |rowVars(X[cols, rows]) | 1.910368| 1.883152| 1.873190| 1.887646| 1.876328| 1.477694|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+10x1000 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,10x1000,benchmark.png)
![](figures/rowVars_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 18.442| 19.4270| 20.50217| 20.1105| 21.1325| 34.924|
|1  |colVars_X_S | 18.661| 20.2005| 22.15763| 21.0120| 21.7280| 44.715|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.011875| 1.039816| 1.080746| 1.044827| 1.028179| 1.280352|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733160 146.0    4703850 251.3  4703850 251.3
Vcells 3148042  24.1    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733148 146.0    4703850 251.3  4703850 251.3
Vcells 3198115  24.4    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.152458| 0.171232| 0.2021681| 0.1852235| 0.1914330| 2.199247|
|2  |colVars(X, rows, cols) | 0.173449| 0.188894| 0.2037324| 0.2045665| 0.2126340| 0.320754|
|3  |colVars(X[rows, cols]) | 0.311005| 0.344284| 0.3739598| 0.3710690| 0.3960095| 0.561092|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X, rows, cols) | 1.137684| 1.103147| 1.007738| 1.104431| 1.110749| 0.1458472|
|3  |colVars(X[rows, cols]) | 2.039939| 2.010629| 1.849747| 2.003358| 2.068659| 0.2551291|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.152340| 0.1683235| 0.1821127| 0.1845885| 0.1910755| 0.259439|
|2  |rowVars(X, cols, rows) | 0.185610| 0.2064545| 0.2191413| 0.2209430| 0.2292565| 0.276132|
|3  |rowVars(X[cols, rows]) | 0.284683| 0.3116280| 0.3616205| 0.3447515| 0.3566990| 2.606528|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVars(X, cols, rows) | 1.218393| 1.226534| 1.203328| 1.196949| 1.199822|  1.064343|
|3  |rowVars(X[cols, rows]) | 1.868734| 1.851364| 1.985697| 1.867676| 1.866796| 10.046786|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+100x1000 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,100x1000,benchmark.png)
![](figures/rowVars_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 152.340| 168.3235| 182.1127| 184.5885| 191.0755|  259.439|
|1  |colVars_X_S | 152.458| 171.2320| 202.1681| 185.2235| 191.4330| 2199.247|


|   |expr        |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.000775| 1.017279| 1.110127| 1.00344| 1.001871| 8.476933|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733268 146.0    4703850 251.3  4703850 251.3
Vcells 3148740  24.1    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733256 146.0    4703850 251.3  4703850 251.3
Vcells 3198813  24.5    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.166693| 0.1832665| 0.1878139| 0.1854785| 0.1905450| 0.218417|
|2  |colVars(X, rows, cols) | 0.181971| 0.2012325| 0.2075189| 0.2020175| 0.2092675| 0.315311|
|3  |colVars(X[rows, cols]) | 0.310763| 0.3427325| 0.3718922| 0.3448485| 0.3557890| 2.550179|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVars(X, rows, cols) | 1.091654| 1.098032| 1.104917| 1.089169| 1.098258|  1.443619|
|3  |colVars(X[rows, cols]) | 1.864283| 1.870132| 1.980110| 1.859237| 1.867218| 11.675735|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowVars_X_S            | 0.171199| 0.1888855| 0.2000443| 0.196292| 0.2035615| 0.277325|
|2  |rowVars(X, cols, rows) | 0.199547| 0.2206760| 0.2338370| 0.228203| 0.2381010| 0.316810|
|3  |rowVars(X[cols, rows]) | 0.326574| 0.3585890| 0.4119862| 0.374362| 0.3900300| 2.523808|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.165585| 1.168306| 1.168926| 1.162569| 1.169676| 1.142378|
|3  |rowVars(X[cols, rows]) | 1.907570| 1.898446| 2.059475| 1.907169| 1.916030| 9.100543|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on integer+1000x100 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,integer,1000x100,benchmark.png)
![](figures/rowVars_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 166.693| 183.2665| 187.8139| 185.4785| 190.5450| 218.417|
|2  |rowVars_X_S | 171.199| 188.8855| 200.0443| 196.2920| 203.5615| 277.325|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.027032| 1.03066| 1.065119| 1.058301| 1.068312| 1.269704|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,integer,1000x100,benchmark.png)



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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733384 146.0    4703850 251.3  4703850 251.3
Vcells 3239767  24.8    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733363 146.0    4703850 251.3  4703850 251.3
Vcells 3239925  24.8    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars_X_S            | 0.001756| 0.0019390| 0.0023360| 0.002026| 0.0022170| 0.024266|
|2  |colVars(X, rows, cols) | 0.002080| 0.0022615| 0.0023675| 0.002315| 0.0024575| 0.004002|
|3  |colVars(X[rows, cols]) | 0.002701| 0.0029780| 0.0033213| 0.003083| 0.0032425| 0.016031|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X, rows, cols) | 1.184510| 1.166323| 1.013489| 1.142646| 1.108480| 0.1649221|
|3  |colVars(X[rows, cols]) | 1.538155| 1.535843| 1.421814| 1.521718| 1.462562| 0.6606363|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.001730| 0.001884| 0.0022403| 0.0019830| 0.0021275| 0.016497|
|2  |rowVars(X, cols, rows) | 0.002052| 0.002218| 0.0023985| 0.0023045| 0.0023970| 0.004456|
|3  |rowVars(X[cols, rows]) | 0.002641| 0.002906| 0.0033405| 0.0030130| 0.0031550| 0.016606|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X, cols, rows) | 1.186127| 1.177282| 1.070588| 1.162128| 1.126675| 0.2701097|
|3  |rowVars(X[cols, rows]) | 1.526590| 1.542463| 1.491088| 1.519415| 1.482961| 1.0066073|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+10x10 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x10,benchmark.png)
![](figures/rowVars_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|    lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowVars_X_S | 1.730| 1.884| 2.24033|  1.983| 2.1275| 16.497|
|1  |colVars_X_S | 1.756| 1.939| 2.33596|  2.026| 2.2170| 24.266|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 1.015029| 1.029193| 1.042686| 1.021684| 1.042068| 1.470934|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733483 146.0    4703850 251.3  4703850 251.3
Vcells 3245639  24.8    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733471 146.0    4703850 251.3  4703850 251.3
Vcells 3255712  24.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.020945| 0.0221715| 0.0234973| 0.0231170| 0.0241455| 0.037913|
|2  |colVars(X, rows, cols) | 0.023233| 0.0245900| 0.0258174| 0.0255895| 0.0266455| 0.037729|
|3  |colVars(X[rows, cols]) | 0.036378| 0.0383100| 0.0407131| 0.0398540| 0.0421050| 0.056490|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colVars(X, rows, cols) | 1.109239| 1.109082| 1.098739| 1.106956| 1.103539| 0.9951468|
|3  |colVars(X[rows, cols]) | 1.736835| 1.727894| 1.732669| 1.724013| 1.743803| 1.4899902|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.020949| 0.0213385| 0.0225122| 0.0223055| 0.0231760| 0.035775|
|2  |rowVars(X, cols, rows) | 0.023530| 0.0239990| 0.0251888| 0.0248140| 0.0260595| 0.044232|
|3  |rowVars(X[cols, rows]) | 0.036351| 0.0369955| 0.0390763| 0.0386835| 0.0401695| 0.054498|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.123204| 1.124681| 1.118896| 1.112461| 1.124418| 1.236394|
|3  |rowVars(X[cols, rows]) | 1.735214| 1.733744| 1.735788| 1.734258| 1.733237| 1.523354|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+100x100 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x100,benchmark.png)
![](figures/rowVars_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 20.949| 21.3385| 22.51216| 22.3055| 23.1760| 35.775|
|1  |colVars_X_S | 20.945| 22.1715| 23.49731| 23.1170| 24.1455| 37.913|


|   |expr        |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9998091| 1.039037| 1.043761| 1.036381| 1.041832| 1.059762|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733589 146.0    4703850 251.3  4703850 251.3
Vcells 3246974  24.8    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733577 146.0    4703850 251.3  4703850 251.3
Vcells 3257047  24.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colVars_X_S            | 0.021426| 0.022374| 0.0233651| 0.0232905| 0.024194| 0.037889|
|2  |colVars(X, rows, cols) | 0.024402| 0.025092| 0.0268967| 0.0265840| 0.027926| 0.038005|
|3  |colVars(X[rows, cols]) | 0.038319| 0.039753| 0.0423657| 0.0414480| 0.043683| 0.081916|


|   |expr                   |      min|      lq|     mean|  median|       uq|      max|
|:--|:----------------------|--------:|-------:|--------:|-------:|--------:|--------:|
|1  |colVars_X_S            | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colVars(X, rows, cols) | 1.138897| 1.12148| 1.151149| 1.14141| 1.154253| 1.003062|
|3  |colVars(X[rows, cols]) | 1.788435| 1.77675| 1.813205| 1.77961| 1.805530| 2.161999|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.022050| 0.0227945| 0.0236513| 0.0231840| 0.0240495| 0.036524|
|2  |rowVars(X, cols, rows) | 0.025634| 0.0262200| 0.0276246| 0.0269100| 0.0277715| 0.052762|
|3  |rowVars(X[cols, rows]) | 0.039125| 0.0405135| 0.0423417| 0.0415175| 0.0428485| 0.057614|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.162540| 1.150278| 1.167999| 1.160714| 1.154764| 1.444584|
|3  |rowVars(X[cols, rows]) | 1.774376| 1.777337| 1.790251| 1.790782| 1.781680| 1.577428|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+1000x10 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x10,benchmark.png)
![](figures/rowVars_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowVars_X_S | 22.050| 22.7945| 23.65126| 23.1840| 24.0495| 36.524|
|1  |colVars_X_S | 21.426| 22.3740| 23.36507| 23.2905| 24.1940| 37.889|


|   |expr        |       min|        lq|      mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|---------:|--------:|--------:|--------:|
|2  |rowVars_X_S | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|1  |colVars_X_S | 0.9717007| 0.9815526| 0.9878996| 1.004594| 1.006008| 1.037373|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733700 146.0    4703850 251.3  4703850 251.3
Vcells 3247049  24.8    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733688 146.0    4703850 251.3  4703850 251.3
Vcells 3257122  24.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.016939| 0.0172585| 0.0179957| 0.0175425| 0.0180955| 0.025286|
|2  |colVars(X, rows, cols) | 0.020592| 0.0210715| 0.0228674| 0.0214070| 0.0222920| 0.086981|
|3  |colVars(X[rows, cols]) | 0.033595| 0.0345335| 0.0365124| 0.0352275| 0.0366140| 0.073031|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVars(X, rows, cols) | 1.215656| 1.220935| 1.270716| 1.220294| 1.231909| 3.439888|
|3  |colVars(X[rows, cols]) | 1.983293| 2.000956| 2.028958| 2.008123| 2.023376| 2.888199|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowVars_X_S            | 0.016886| 0.0173965| 0.0183828| 0.0180205| 0.018693| 0.031918|
|2  |rowVars(X, cols, rows) | 0.020193| 0.0207225| 0.0221512| 0.0219075| 0.022296| 0.045608|
|3  |rowVars(X[cols, rows]) | 0.033474| 0.0351195| 0.0362341| 0.0362305| 0.037057| 0.043635|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.195843| 1.191188| 1.204996| 1.215699| 1.192746| 1.428912|
|3  |rowVars(X[cols, rows]) | 1.982352| 2.018768| 1.971092| 2.010516| 1.982400| 1.367097|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+10x1000 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,10x1000,benchmark.png)
![](figures/rowVars_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colVars_X_S | 16.939| 17.2585| 17.99566| 17.5425| 18.0955| 25.286|
|2  |rowVars_X_S | 16.886| 17.3965| 18.38276| 18.0205| 18.6930| 31.918|


|   |expr        |       min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 0.9968711| 1.007996| 1.021511| 1.027248| 1.033019| 1.262279|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733808 146.1    4703850 251.3  4703850 251.3
Vcells 3292419  25.2    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733796 146.1    4703850 251.3  4703850 251.3
Vcells 3392492  25.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.161755| 0.1774605| 0.1831197| 0.1840810| 0.1870550| 0.228725|
|2  |colVars(X, rows, cols) | 0.179165| 0.1918060| 0.2039092| 0.2050860| 0.2123515| 0.322147|
|3  |colVars(X[rows, cols]) | 0.321590| 0.3461890| 0.4158359| 0.3656425| 0.3821215| 2.594796|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVars(X, rows, cols) | 1.107632| 1.080838| 1.113530| 1.114107| 1.135236|  1.408447|
|3  |colVars(X[rows, cols]) | 1.988130| 1.950795| 2.270842| 1.986313| 2.042830| 11.344610|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowVars_X_S            | 0.162140| 0.181269| 0.1916255| 0.1860920| 0.192700| 0.279327|
|2  |rowVars(X, cols, rows) | 0.203679| 0.232033| 0.2353908| 0.2327835| 0.241097| 0.328377|
|3  |rowVars(X[cols, rows]) | 0.336462| 0.376180| 0.4432853| 0.3937045| 0.409139| 2.591660|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars(X, cols, rows) | 1.256192| 1.280048| 1.228390| 1.250906| 1.251152| 1.175601|
|3  |rowVars(X[cols, rows]) | 2.075133| 2.075258| 2.313289| 2.115644| 2.123191| 9.278230|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+100x1000 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,100x1000,benchmark.png)
![](figures/rowVars_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|  median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colVars_X_S | 161.755| 177.4605| 183.1197| 184.081| 187.055| 228.725|
|2  |rowVars_X_S | 162.140| 181.2690| 191.6255| 186.092| 192.700| 279.327|


|   |expr        |     min|       lq|    mean|   median|       uq|      max|
|:--|:-----------|-------:|--------:|-------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.00238| 1.021461| 1.04645| 1.010925| 1.030178| 1.221235|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733916 146.1    4703850 251.3  4703850 251.3
Vcells 3292491  25.2    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars_X_S = colVars(X_S, na.rm = FALSE), `colVars(X, rows, cols)` = colVars(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colVars(X[rows, cols])` = colVars(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2733904 146.1    4703850 251.3  4703850 251.3
Vcells 3392564  25.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars_X_S = rowVars(X_S, na.rm = FALSE), `rowVars(X, cols, rows)` = rowVars(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowVars(X[cols, rows])` = rowVars(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars_X_S            | 0.151644| 0.1668560| 0.1808397| 0.1841870| 0.1913560| 0.228861|
|2  |colVars(X, rows, cols) | 0.170083| 0.1807875| 0.2003024| 0.1994730| 0.2123005| 0.301269|
|3  |colVars(X[rows, cols]) | 0.306938| 0.3353910| 0.4095123| 0.3700445| 0.3843945| 2.488952|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVars(X, rows, cols) | 1.121594| 1.083494| 1.107624| 1.082992| 1.109453|  1.316384|
|3  |colVars(X[rows, cols]) | 2.024069| 2.010063| 2.264504| 2.009070| 2.008793| 10.875387|
_Table: Benchmarking of rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars_X_S            | 0.175196| 0.1906510| 0.2059242| 0.2009325| 0.2117505| 0.287891|
|2  |rowVars(X, cols, rows) | 0.214329| 0.2361630| 0.2426542| 0.2446495| 0.2462865| 0.280800|
|3  |rowVars(X[cols, rows]) | 0.335719| 0.3680125| 0.4372794| 0.3829385| 0.3956985| 2.624563|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowVars(X, cols, rows) | 1.223367| 1.238719| 1.178367| 1.217571| 1.163098| 0.9753692|
|3  |rowVars(X[cols, rows]) | 1.916248| 1.930294| 2.123497| 1.905807| 1.868702| 9.1165163|
_Figure: Benchmarking of colVars_X_S(), colVars(X, rows, cols)() and colVars(X[rows, cols])() on double+1000x100 data  as well as rowVars_X_S(), rowVars(X, cols, rows)() and rowVars(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars_X_S,double,1000x100,benchmark.png)
![](figures/rowVars_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|      lq|     mean|   median|       uq|     max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colVars_X_S | 151.644| 166.856| 180.8397| 184.1870| 191.3560| 228.861|
|2  |rowVars_X_S | 175.196| 190.651| 205.9242| 200.9325| 211.7505| 287.891|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars_X_S | 1.155311| 1.142608| 1.138711| 1.090916| 1.106579| 1.257929|
_Figure: Benchmarking of colVars_X_S() and rowVars_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_X_S_vs_rowVars_X_S,double,1000x100,benchmark.png)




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
Total processing time was 18.22 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowVars_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:28:45 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



