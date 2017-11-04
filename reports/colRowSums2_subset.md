





[matrixStats]: Benchmark report

---------------------------------------




# colSums2() and rowSums2() benchmarks  on subsetted computation

This report benchmark the performance of colSums2() and rowSums2() on subsetted computation.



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
Ncells 1803477 96.4    3205452 171.2  3205452 171.2
Vcells 3650209 27.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802169 96.3    3205452 171.2  3205452 171.2
Vcells 3647694 27.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.001377| 0.0014805| 0.0018101| 0.0015960| 0.0016970| 0.021237|
|2  |colSums2(X, rows, cols) | 0.001645| 0.0017785| 0.0019010| 0.0018795| 0.0019565| 0.003202|
|3  |colSums2(X[rows, cols]) | 0.002276| 0.0024810| 0.0026402| 0.0025515| 0.0026455| 0.010007|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums2(X, rows, cols) | 1.194626| 1.201283| 1.050195| 1.177632| 1.152917| 0.1507746|
|3  |colSums2(X[rows, cols]) | 1.652869| 1.675785| 1.458597| 1.598684| 1.558928| 0.4712059|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.001269| 0.0013665| 0.0016309| 0.0014650| 0.0015505| 0.016102|
|2  |rowSums2(X, cols, rows) | 0.001516| 0.0016485| 0.0017860| 0.0017485| 0.0018405| 0.003417|
|3  |rowSums2(X[cols, rows]) | 0.002034| 0.0022975| 0.0024731| 0.0023655| 0.0024660| 0.007877|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2(X, cols, rows) | 1.194641| 1.206367| 1.095128| 1.193515| 1.187036| 0.2122097|
|3  |rowSums2(X[cols, rows]) | 1.602837| 1.681303| 1.516467| 1.614676| 1.590455| 0.4891939|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+10x10 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,10x10,benchmark.png)
![](figures/rowSums2_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowSums2_X_S | 1.269| 1.3665| 1.63085|  1.465| 1.5505| 16.102|
|1  |colSums2_X_S | 1.377| 1.4805| 1.81013|  1.596| 1.6970| 21.237|


|   |expr         |      min|       lq|    mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|-------:|--------:|--------:|
|2  |rowSums2_X_S | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|1  |colSums2_X_S | 1.085106| 1.083425| 1.10993| 1.08942| 1.094486| 1.318904|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800710 96.2    3205452 171.2  3205452 171.2
Vcells 3315861 25.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1800704 96.2    3205452 171.2  3205452 171.2
Vcells 3320944 25.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.008208| 0.0086700| 0.0091025| 0.0088570| 0.0091175| 0.027495|
|2  |colSums2(X, rows, cols) | 0.009694| 0.0102990| 0.0106387| 0.0105330| 0.0107755| 0.017707|
|3  |colSums2(X[rows, cols]) | 0.023733| 0.0250135| 0.0261070| 0.0255415| 0.0264560| 0.042034|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums2(X, rows, cols) | 1.181043| 1.187889| 1.168771| 1.189229| 1.181848| 0.644008|
|3  |colSums2(X[rows, cols]) | 2.891447| 2.885063| 2.868131| 2.883764| 2.901673| 1.528787|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.008229| 0.0087160| 0.0090942| 0.008977| 0.0092380| 0.014009|
|2  |rowSums2(X, cols, rows) | 0.009735| 0.0101645| 0.0109721| 0.010362| 0.0108050| 0.039562|
|3  |rowSums2(X[cols, rows]) | 0.023870| 0.0247570| 0.0261367| 0.025494| 0.0264085| 0.043149|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.183011| 1.166189| 1.206487| 1.154283| 1.169625| 2.824042|
|3  |rowSums2(X[cols, rows]) | 2.900717| 2.840408| 2.873981| 2.839924| 2.858681| 3.080091|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+100x100 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,100x100,benchmark.png)
![](figures/rowSums2_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|    lq|    mean| median|     uq|    max|
|:--|:------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colSums2_X_S | 8.208| 8.670| 9.10246|  8.857| 9.1175| 27.495|
|2  |rowSums2_X_S | 8.229| 8.716| 9.09425|  8.977| 9.2380| 14.009|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2_X_S | 1.002558| 1.005306| 0.999098| 1.013549| 1.013216| 0.5095108|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802111 96.3    3205452 171.2  3205452 171.2
Vcells 3320306 25.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802099 96.3    3205452 171.2  3205452 171.2
Vcells 3325379 25.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.009319| 0.0096855| 0.0101009| 0.0099350| 0.0102185| 0.022733|
|2  |colSums2(X, rows, cols) | 0.010540| 0.0108965| 0.0113473| 0.0112435| 0.0116220| 0.015645|
|3  |colSums2(X[rows, cols]) | 0.025380| 0.0264700| 0.0277492| 0.0268295| 0.0278705| 0.072219|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums2(X, rows, cols) | 1.131023| 1.125032| 1.123396| 1.131706| 1.137349| 0.6882066|
|3  |colSums2(X[rows, cols]) | 2.723468| 2.732951| 2.747205| 2.700503| 2.727455| 3.1768354|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.009320| 0.0097360| 0.0099857| 0.0098965| 0.0101605| 0.012788|
|2  |rowSums2(X, cols, rows) | 0.010801| 0.0112965| 0.0118694| 0.0115020| 0.0117775| 0.027038|
|3  |rowSums2(X[cols, rows]) | 0.024585| 0.0258930| 0.0265529| 0.0261920| 0.0268940| 0.038067|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.158906| 1.160281| 1.188638| 1.162229| 1.159146| 2.114326|
|3  |rowSums2(X[cols, rows]) | 2.637875| 2.659511| 2.659086| 2.646592| 2.646917| 2.976775|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+1000x10 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,1000x10,benchmark.png)
![](figures/rowSums2_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|     mean| median|      uq|    max|
|:--|:------------|-----:|------:|--------:|------:|-------:|------:|
|2  |rowSums2_X_S | 9.320| 9.7360|  9.98572| 9.8965| 10.1605| 12.788|
|1  |colSums2_X_S | 9.319| 9.6855| 10.10087| 9.9350| 10.2185| 22.733|


|   |expr         |       min|        lq|     mean|  median|       uq|      max|
|:--|:------------|---------:|---------:|--------:|-------:|--------:|--------:|
|2  |rowSums2_X_S | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colSums2_X_S | 0.9998927| 0.9948131| 1.011532| 1.00389| 1.005708| 1.777682|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802216 96.3    3205452 171.2  3205452 171.2
Vcells 3321055 25.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802210 96.3    3205452 171.2  3205452 171.2
Vcells 3326138 25.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colSums2_X_S            | 0.007508| 0.0079070| 0.0081296| 0.0080810| 0.008340| 0.009903|
|2  |colSums2(X, rows, cols) | 0.010815| 0.0110970| 0.0117125| 0.0113585| 0.011687| 0.027934|
|3  |colSums2(X[rows, cols]) | 0.022727| 0.0233235| 0.0243199| 0.0238450| 0.024194| 0.037319|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums2(X, rows, cols) | 1.440463| 1.403440| 1.440723| 1.405581| 1.401319| 2.820761|
|3  |colSums2(X[rows, cols]) | 3.027038| 2.949728| 2.991532| 2.950749| 2.900959| 3.768454|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.007630| 0.0079085| 0.0082129| 0.0081660| 0.0084010| 0.009948|
|2  |rowSums2(X, cols, rows) | 0.010502| 0.0107060| 0.0110512| 0.0108020| 0.0109285| 0.029571|
|3  |rowSums2(X[cols, rows]) | 0.023563| 0.0241555| 0.0245174| 0.0243845| 0.0245740| 0.032523|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.376409| 1.353733| 1.345593| 1.322802| 1.300857| 2.972557|
|3  |rowSums2(X[cols, rows]) | 3.088204| 3.054372| 2.985221| 2.986101| 2.925128| 3.269300|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+10x1000 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,10x1000,benchmark.png)
![](figures/rowSums2_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|    uq|   max|
|:--|:------------|-----:|------:|-------:|------:|-----:|-----:|
|1  |colSums2_X_S | 7.508| 7.9070| 8.12958|  8.081| 8.340| 9.903|
|2  |rowSums2_X_S | 7.630| 7.9085| 8.21292|  8.166| 8.401| 9.948|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2_X_S | 1.016249| 1.00019| 1.010252| 1.010519| 1.007314| 1.004544|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802325 96.3    3205452 171.2  3205452 171.2
Vcells 3343656 25.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802319 96.3    3205452 171.2  3205452 171.2
Vcells 3393739 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.054521| 0.0611075| 0.0635843| 0.0616410| 0.0637755| 0.098411|
|2  |colSums2(X, rows, cols) | 0.070729| 0.0782435| 0.0832225| 0.0786035| 0.0813075| 0.157831|
|3  |colSums2(X[rows, cols]) | 0.201737| 0.2236735| 0.2653290| 0.2266745| 0.2414585| 2.596412|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums2(X, rows, cols) | 1.297280| 1.280424| 1.308853| 1.275182| 1.274902|  1.603794|
|3  |colSums2(X[rows, cols]) | 3.700171| 3.660328| 4.172871| 3.677333| 3.786070| 26.383351|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.061756| 0.0637785| 0.0659901| 0.0645725| 0.0663795| 0.098097|
|2  |rowSums2(X, cols, rows) | 0.097461| 0.0987430| 0.1018368| 0.0994180| 0.1023170| 0.148159|
|3  |rowSums2(X[cols, rows]) | 0.218004| 0.2250680| 0.2560802| 0.2287420| 0.2346735| 2.693687|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums2(X, cols, rows) | 1.578162| 1.548218| 1.543214| 1.539634| 1.541395|  1.510332|
|3  |rowSums2(X[cols, rows]) | 3.530086| 3.528901| 3.880587| 3.542406| 3.535331| 27.459423|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+100x1000 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,100x1000,benchmark.png)
![](figures/rowSums2_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colSums2_X_S | 54.521| 61.1075| 63.58429| 61.6410| 63.7755| 98.411|
|2  |rowSums2_X_S | 61.756| 63.7785| 65.99008| 64.5725| 66.3795| 98.097|


|   |expr         |      min|      lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2_X_S | 1.132701| 1.04371| 1.037836| 1.047558| 1.040831| 0.9968093|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802432 96.3    3205452 171.2  3205452 171.2
Vcells 3344356 25.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802426 96.3    3205452 171.2  3205452 171.2
Vcells 3394439 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.065316| 0.0723470| 0.0735998| 0.0727265| 0.0751870| 0.093419|
|2  |colSums2(X, rows, cols) | 0.069553| 0.0770075| 0.0786076| 0.0774915| 0.0801920| 0.132923|
|3  |colSums2(X[rows, cols]) | 0.210679| 0.2302080| 0.2599798| 0.2337710| 0.2423375| 2.660553|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums2(X, rows, cols) | 1.064869| 1.064419| 1.068042| 1.065519| 1.066567|  1.422869|
|3  |colSums2(X[rows, cols]) | 3.225534| 3.181998| 3.532344| 3.214385| 3.223130| 28.479785|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowSums2_X_S            | 0.066323| 0.0733875| 0.0785992| 0.0742975| 0.077532| 0.120527|
|2  |rowSums2(X, cols, rows) | 0.081319| 0.0901670| 0.0953601| 0.0907240| 0.093995| 0.183901|
|3  |rowSums2(X[cols, rows]) | 0.215965| 0.2384405| 0.2788190| 0.2410415| 0.251056| 2.631031|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums2(X, cols, rows) | 1.226106| 1.228643| 1.213245| 1.221091| 1.212338|  1.525807|
|3  |rowSums2(X[cols, rows]) | 3.256261| 3.249061| 3.547351| 3.244275| 3.238095| 21.829391|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on integer+1000x100 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,integer,1000x100,benchmark.png)
![](figures/rowSums2_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|     uq|     max|
|:--|:------------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colSums2_X_S | 65.316| 72.3470| 73.59978| 72.7265| 75.187|  93.419|
|2  |rowSums2_X_S | 66.323| 73.3875| 78.59921| 74.2975| 77.532| 120.527|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2_X_S | 1.015417| 1.014382| 1.067927| 1.021602| 1.031189| 1.290177|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,integer,1000x100,benchmark.png)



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
Ncells 1802549 96.3    3205452 171.2  3205452 171.2
Vcells 3435390 26.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802534 96.3    3205452 171.2  3205452 171.2
Vcells 3435558 26.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.001287| 0.0013835| 0.0017249| 0.0014530| 0.0015795| 0.024932|
|2  |colSums2(X, rows, cols) | 0.001614| 0.0017320| 0.0018373| 0.0017805| 0.0018660| 0.003518|
|3  |colSums2(X[rows, cols]) | 0.002131| 0.0022940| 0.0024487| 0.0023775| 0.0025150| 0.005609|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums2(X, rows, cols) | 1.254079| 1.251897| 1.065121| 1.225396| 1.181386| 0.1411038|
|3  |colSums2(X[rows, cols]) | 1.655789| 1.658114| 1.419568| 1.636270| 1.592276| 0.2249719|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.001337| 0.0014325| 0.0016381| 0.0015135| 0.0016320| 0.010211|
|2  |rowSums2(X, cols, rows) | 0.001625| 0.0017525| 0.0018744| 0.0018320| 0.0019185| 0.003090|
|3  |rowSums2(X[cols, rows]) | 0.002201| 0.0023870| 0.0026014| 0.0024810| 0.0026380| 0.006274|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2(X, cols, rows) | 1.215408| 1.223386| 1.144242| 1.210439| 1.175552| 0.3026148|
|3  |rowSums2(X[cols, rows]) | 1.646223| 1.666318| 1.588023| 1.639247| 1.616422| 0.6144354|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+10x10 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,10x10,benchmark.png)
![](figures/rowSums2_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colSums2_X_S | 1.287| 1.3835| 1.72494| 1.4530| 1.5795| 24.932|
|2  |rowSums2_X_S | 1.337| 1.4325| 1.63815| 1.5135| 1.6320| 10.211|


|   |expr         |     min|       lq|      mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|---------:|--------:|--------:|--------:|
|1  |colSums2_X_S | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2_X_S | 1.03885| 1.035417| 0.9496852| 1.041638| 1.033238| 0.409554|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802648 96.3    3205452 171.2  3205452 171.2
Vcells 3441268 26.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802642 96.3    3205452 171.2  3205452 171.2
Vcells 3451351 26.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colSums2_X_S            | 0.009106| 0.0096105| 0.0101570| 0.0099100| 0.010247| 0.028424|
|2  |colSums2(X, rows, cols) | 0.010473| 0.0115255| 0.0124880| 0.0119465| 0.012605| 0.026425|
|3  |colSums2(X[rows, cols]) | 0.025297| 0.0278760| 0.0317632| 0.0302285| 0.034560| 0.059898|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums2(X, rows, cols) | 1.150121| 1.199261| 1.229490| 1.205499| 1.230116| 0.9296721|
|3  |colSums2(X[rows, cols]) | 2.778058| 2.900577| 3.127217| 3.050303| 3.372694| 2.1073037|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.008651| 0.008981| 0.0093987| 0.0092135| 0.0094710| 0.015778|
|2  |rowSums2(X, cols, rows) | 0.010266| 0.010770| 0.0112459| 0.0110570| 0.0113025| 0.030193|
|3  |rowSums2(X[cols, rows]) | 0.024059| 0.024644| 0.0265792| 0.0255200| 0.0267265| 0.042020|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.186684| 1.199198| 1.196531| 1.200087| 1.19338| 1.913614|
|3  |rowSums2(X[cols, rows]) | 2.781066| 2.744015| 2.827964| 2.769849| 2.82193| 2.663202|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+100x100 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,100x100,benchmark.png)
![](figures/rowSums2_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|     mean| median|     uq|    max|
|:--|:------------|-----:|------:|--------:|------:|------:|------:|
|2  |rowSums2_X_S | 8.651| 8.9810|  9.39872| 9.2135|  9.471| 15.778|
|1  |colSums2_X_S | 9.106| 9.6105| 10.15703| 9.9100| 10.247| 28.424|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colSums2_X_S | 1.052595| 1.070092| 1.080682| 1.075596| 1.081934| 1.801496|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802753 96.3    3205452 171.2  3205452 171.2
Vcells 3442600 26.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802747 96.3    3205452 171.2  3205452 171.2
Vcells 3452683 26.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.009288| 0.0095355| 0.0099991| 0.0097545| 0.0099760| 0.023189|
|2  |colSums2(X, rows, cols) | 0.010619| 0.0109790| 0.0113179| 0.0112470| 0.0115710| 0.013682|
|3  |colSums2(X[rows, cols]) | 0.025683| 0.0264185| 0.0281180| 0.0273205| 0.0285465| 0.050196|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colSums2(X, rows, cols) | 1.143303| 1.151382| 1.131889| 1.153006| 1.159884| 0.5900211|
|3  |colSums2(X[rows, cols]) | 2.765181| 2.770542| 2.812048| 2.800810| 2.861518| 2.1646470|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.009476| 0.0099345| 0.0103842| 0.0101555| 0.0104150| 0.022250|
|2  |rowSums2(X, cols, rows) | 0.011056| 0.0117395| 0.0125374| 0.0121120| 0.0124410| 0.039441|
|3  |rowSums2(X[cols, rows]) | 0.026156| 0.0273935| 0.0292991| 0.0282645| 0.0293055| 0.045522|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.166737| 1.181690| 1.207361| 1.192654| 1.194527| 1.772629|
|3  |rowSums2(X[cols, rows]) | 2.760236| 2.757411| 2.821522| 2.783172| 2.813778| 2.045933|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+1000x10 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,1000x10,benchmark.png)
![](figures/rowSums2_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|     mean|  median|     uq|    max|
|:--|:------------|-----:|------:|--------:|-------:|------:|------:|
|1  |colSums2_X_S | 9.288| 9.5355|  9.99912|  9.7545|  9.976| 23.189|
|2  |rowSums2_X_S | 9.476| 9.9345| 10.38416| 10.1555| 10.415| 22.250|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowSums2_X_S | 1.020241| 1.041844| 1.038507| 1.041109| 1.044006| 0.9595067|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802864 96.3    3205452 171.2  3205452 171.2
Vcells 3442675 26.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802858 96.3    3205452 171.2  3205452 171.2
Vcells 3452758 26.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.010998| 0.0113115| 0.0115932| 0.0116085| 0.0117930| 0.013167|
|2  |colSums2(X, rows, cols) | 0.013947| 0.0146485| 0.0154791| 0.0150385| 0.0154680| 0.040593|
|3  |colSums2(X[rows, cols]) | 0.027949| 0.0290720| 0.0303577| 0.0296955| 0.0309385| 0.043676|


|   |expr                    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colSums2(X, rows, cols) | 1.26814| 1.295009| 1.335182| 1.295473| 1.311626| 3.082935|
|3  |colSums2(X[rows, cols]) | 2.54128| 2.570128| 2.618571| 2.558082| 2.623463| 3.317081|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.010891| 0.0115910| 0.0119872| 0.0118525| 0.0121820| 0.024357|
|2  |rowSums2(X, cols, rows) | 0.012950| 0.0140455| 0.0149325| 0.0144570| 0.0152865| 0.033094|
|3  |rowSums2(X[cols, rows]) | 0.027461| 0.0289335| 0.0301033| 0.0299445| 0.0306035| 0.041650|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2(X, cols, rows) | 1.189055| 1.211759| 1.245700| 1.219743| 1.254843| 1.358706|
|3  |rowSums2(X[cols, rows]) | 2.521440| 2.496204| 2.511283| 2.526429| 2.512190| 1.709981|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+10x1000 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,10x1000,benchmark.png)
![](figures/rowSums2_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|     uq|    max|
|:--|:------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colSums2_X_S | 10.998| 11.3115| 11.59323| 11.6085| 11.793| 13.167|
|2  |rowSums2_X_S | 10.891| 11.5910| 11.98723| 11.8525| 12.182| 24.357|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2_X_S | 0.990271| 1.024709| 1.033985| 1.021019| 1.032986| 1.849852|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802973 96.3    3205452 171.2  3205452 171.2
Vcells 3488056 26.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1802967 96.3    3205452 171.2  3205452 171.2
Vcells 3588139 27.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colSums2_X_S            | 0.067907| 0.0685835| 0.0713909| 0.0704700| 0.071307| 0.094794|
|2  |colSums2(X, rows, cols) | 0.089278| 0.0900760| 0.0931554| 0.0913615| 0.093592| 0.180603|
|3  |colSums2(X[rows, cols]) | 0.243817| 0.2506245| 0.3078315| 0.2564780| 0.264045| 2.736838|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums2(X, rows, cols) | 1.314710| 1.313377| 1.304863| 1.296460| 1.312522|  1.905215|
|3  |colSums2(X[rows, cols]) | 3.590455| 3.654297| 4.311913| 3.639535| 3.702932| 28.871426|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.070898| 0.073400| 0.0817338| 0.0744860| 0.0839715| 0.156147|
|2  |rowSums2(X, cols, rows) | 0.118892| 0.120457| 0.1251332| 0.1244425| 0.1250925| 0.199351|
|3  |rowSums2(X[cols, rows]) | 0.260743| 0.279564| 0.3433821| 0.2912090| 0.3026605| 2.765609|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums2(X, cols, rows) | 1.676944| 1.641104| 1.530984| 1.670683| 1.489702|  1.276688|
|3  |rowSums2(X[cols, rows]) | 3.677720| 3.808774| 4.201224| 3.909580| 3.604324| 17.711573|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+100x1000 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,100x1000,benchmark.png)
![](figures/rowSums2_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean| median|      uq|     max|
|:--|:------------|------:|-------:|--------:|------:|-------:|-------:|
|1  |colSums2_X_S | 67.907| 68.5835| 71.39094| 70.470| 71.3070|  94.794|
|2  |rowSums2_X_S | 70.898| 73.4000| 81.73382| 74.486| 83.9715| 156.147|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colSums2_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowSums2_X_S | 1.044045| 1.070228| 1.144877| 1.056989| 1.177605| 1.647225|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1803080 96.3    3205452 171.2  3205452 171.2
Vcells 3488127 26.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colSums2_X_S = colSums2(X_S, na.rm = FALSE), `colSums2(X, rows, cols)` = colSums2(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colSums2(X[rows, cols])` = colSums2(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1803074 96.3    3205452 171.2  3205452 171.2
Vcells 3588210 27.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowSums2_X_S = rowSums2(X_S, na.rm = FALSE), `rowSums2(X, cols, rows)` = rowSums2(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowSums2(X[cols, rows])` = rowSums2(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colSums2_X_S            | 0.072451| 0.0732690| 0.0765879| 0.0752725| 0.0763925| 0.103178|
|2  |colSums2(X, rows, cols) | 0.080664| 0.0812395| 0.0872298| 0.0838270| 0.0845610| 0.178205|
|3  |colSums2(X[rows, cols]) | 0.253885| 0.2586405| 0.3175069| 0.2658790| 0.2722050| 2.704725|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colSums2(X, rows, cols) | 1.113359| 1.108784| 1.138950| 1.113647| 1.106928|  1.727161|
|3  |colSums2(X[rows, cols]) | 3.504230| 3.530013| 4.145654| 3.532220| 3.563242| 26.214164|
_Table: Benchmarking of rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowSums2_X_S            | 0.073815| 0.0748465| 0.0834317| 0.0769495| 0.0806635| 0.153501|
|2  |rowSums2(X, cols, rows) | 0.115893| 0.1168300| 0.1276678| 0.1205195| 0.1215345| 0.263812|
|3  |rowSums2(X[cols, rows]) | 0.255290| 0.2599875| 0.3298667| 0.2669680| 0.2794195| 2.772526|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowSums2_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowSums2(X, cols, rows) | 1.570047| 1.560928| 1.530208| 1.566215| 1.506685|  1.718634|
|3  |rowSums2(X[cols, rows]) | 3.458511| 3.473609| 3.953733| 3.469392| 3.464014| 18.061941|
_Figure: Benchmarking of colSums2_X_S(), colSums2(X, rows, cols)() and colSums2(X[rows, cols])() on double+1000x100 data  as well as rowSums2_X_S(), rowSums2(X, cols, rows)() and rowSums2(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colSums2_X_S,double,1000x100,benchmark.png)
![](figures/rowSums2_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colSums2_X_S | 72.451| 73.2690| 76.58789| 75.2725| 76.3925| 103.178|
|2  |rowSums2_X_S | 73.815| 74.8465| 83.43171| 76.9495| 80.6635| 153.501|


|   |expr         |      min|      lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|-------:|
|1  |colSums2_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowSums2_X_S | 1.018827| 1.02153| 1.089359| 1.022279| 1.055909| 1.48773|
_Figure: Benchmarking of colSums2_X_S() and rowSums2_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colSums2_X_S_vs_rowSums2_X_S,double,1000x100,benchmark.png)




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
Total processing time was 14.74 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowSums2_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:19:51 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>

