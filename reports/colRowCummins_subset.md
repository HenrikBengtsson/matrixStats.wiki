





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks on subsetted computation

This report benchmark the performance of colCummins() and rowCummins() on subsetted computation.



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
Ncells 1562381 83.5    2637877 140.9  2637877 140.9
Vcells 2712143 20.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561085 83.4    2637877 140.9  2637877 140.9
Vcells 2709720 20.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.001163| 0.001325| 0.0016720| 0.0014150| 0.0015275| 0.014502|
|2  |colCummins(X, rows, cols) | 0.001406| 0.001605| 0.0017035| 0.0016860| 0.0017655| 0.003043|
|3  |colCummins(X[rows, cols]) | 0.001939| 0.002160| 0.0023249| 0.0022395| 0.0023370| 0.005488|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X, rows, cols) | 1.208942| 1.211321| 1.018852| 1.191519| 1.155810| 0.2098331|
|3  |colCummins(X[rows, cols]) | 1.667240| 1.630189| 1.390520| 1.582685| 1.529951| 0.3784306|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.001215| 0.0013805| 0.0015724| 0.0014505| 0.0015650| 0.010090|
|2  |rowCummins(X, cols, rows) | 0.001477| 0.0016940| 0.0019602| 0.0017880| 0.0018985| 0.014738|
|3  |rowCummins(X[cols, rows]) | 0.002062| 0.0022025| 0.0024068| 0.0023080| 0.0025455| 0.005864|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X, cols, rows) | 1.215638| 1.227092| 1.246571| 1.232678| 1.213099| 1.4606541|
|3  |rowCummins(X[cols, rows]) | 1.697119| 1.595436| 1.530599| 1.591176| 1.626518| 0.5811695|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x10 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x10,benchmark.png)
![](figures/rowCummins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCummins_X_S | 1.163| 1.3250| 1.67195| 1.4150| 1.5275| 14.502|
|2  |rowCummins_X_S | 1.215| 1.3805| 1.57245| 1.4505| 1.5650| 10.090|


|   |expr           |      min|       lq|      mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|-------:|---------:|
|1  |colCummins_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowCummins_X_S | 1.044712| 1.041887| 0.9404887| 1.025088| 1.02455| 0.6957661|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1559633 83.3    2637877 140.9  2637877 140.9
Vcells 2378501 18.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1559627 83.3    2637877 140.9  2637877 140.9
Vcells 2383584 18.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.011085| 0.0114620| 0.0126673| 0.0119960| 0.0139415| 0.022784|
|2  |colCummins(X, rows, cols) | 0.011455| 0.0120215| 0.0136476| 0.0127580| 0.0150850| 0.019470|
|3  |colCummins(X[rows, cols]) | 0.025943| 0.0269710| 0.0294445| 0.0288165| 0.0317735| 0.042052|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X, rows, cols) | 1.033378| 1.048814| 1.077388| 1.063521| 1.082021| 0.8545471|
|3  |colCummins(X[rows, cols]) | 2.340370| 2.353080| 2.324439| 2.402176| 2.279059| 1.8456812|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.009018| 0.0093175| 0.0099983| 0.009558| 0.0102075| 0.023049|
|2  |rowCummins(X, cols, rows) | 0.013296| 0.0138470| 0.0147402| 0.014186| 0.0150600| 0.035598|
|3  |rowCummins(X[cols, rows]) | 0.023976| 0.0244565| 0.0256578| 0.024992| 0.0263115| 0.038093|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.474385| 1.486128| 1.474276| 1.484202| 1.475386| 1.544449|
|3  |rowCummins(X[cols, rows]) | 2.658683| 2.624792| 2.566218| 2.614773| 2.577663| 1.652696|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x100 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x100,benchmark.png)
![](figures/rowCummins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S |  9.018|  9.3175|  9.99830|  9.558| 10.2075| 23.049|
|1  |colCummins_X_S | 11.085| 11.4620| 12.66734| 11.996| 13.9415| 22.784|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.229208| 1.230158| 1.266949| 1.255074| 1.365809| 0.9885028|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561028 83.4    2637877 140.9  2637877 140.9
Vcells 2382930 18.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561022 83.4    2637877 140.9  2637877 140.9
Vcells 2388013 18.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.011928| 0.012273| 0.0126532| 0.0124270| 0.0127170| 0.016052|
|2  |colCummins(X, rows, cols) | 0.011996| 0.012392| 0.0126916| 0.0125285| 0.0128175| 0.015054|
|3  |colCummins(X[rows, cols]) | 0.027680| 0.028078| 0.0288086| 0.0283960| 0.0287755| 0.045870|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X, rows, cols) | 1.005701| 1.009696| 1.003040| 1.008168| 1.007903| 0.9378271|
|3  |colCummins(X[rows, cols]) | 2.320590| 2.287786| 2.276795| 2.285025| 2.262758| 2.8575878|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.010613| 0.0108955| 0.0113540| 0.0111080| 0.0115885| 0.018014|
|2  |rowCummins(X, cols, rows) | 0.014482| 0.0148350| 0.0159974| 0.0150995| 0.0156685| 0.066881|
|3  |rowCummins(X[cols, rows]) | 0.025705| 0.0261330| 0.0270330| 0.0266870| 0.0275450| 0.032378|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.364553| 1.361571| 1.408972| 1.359336| 1.352073| 3.712723|
|3  |rowCummins(X[cols, rows]) | 2.422030| 2.398513| 2.380930| 2.402503| 2.376925| 1.797380|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x10 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x10,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S | 10.613| 10.8955| 11.35396| 11.108| 11.5885| 18.014|
|1  |colCummins_X_S | 11.928| 12.2730| 12.65315| 12.427| 12.7170| 16.052|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.123905| 1.126428| 1.114426| 1.118743| 1.097381| 0.8910847|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561139 83.4    2637877 140.9  2637877 140.9
Vcells 2383699 18.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561133 83.4    2637877 140.9  2637877 140.9
Vcells 2388782 18.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.009138| 0.0093580| 0.0096985| 0.0095135| 0.0099645| 0.012841|
|2  |colCummins(X, rows, cols) | 0.013727| 0.0141025| 0.0147451| 0.0143135| 0.0147690| 0.034752|
|3  |colCummins(X[rows, cols]) | 0.024177| 0.0245735| 0.0257183| 0.0250555| 0.0260660| 0.038739|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X, rows, cols) | 1.502189| 1.506999| 1.520347| 1.504546| 1.482162| 2.706331|
|3  |colCummins(X[rows, cols]) | 2.645765| 2.625935| 2.651781| 2.633678| 2.615886| 3.016821|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.008978| 0.0092815| 0.0096728| 0.0095350| 0.0099305| 0.011730|
|2  |rowCummins(X, cols, rows) | 0.019247| 0.0200820| 0.0213370| 0.0205925| 0.0212665| 0.045931|
|3  |rowCummins(X[cols, rows]) | 0.024848| 0.0251950| 0.0261271| 0.0254230| 0.0265935| 0.038852|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 2.143796| 2.163659| 2.205879| 2.159675| 2.141534| 3.915686|
|3  |rowCummins(X[cols, rows]) | 2.767654| 2.714540| 2.701088| 2.666282| 2.677962| 3.312191|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+10x1000 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,10x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCummins_X_S | 9.138| 9.3580| 9.69848| 9.5135| 9.9645| 12.841|
|2  |rowCummins_X_S | 8.978| 9.2815| 9.67281| 9.5350| 9.9305| 11.730|


|   |expr           |       min|        lq|      mean|  median|        uq|       max|
|:--|:--------------|---------:|---------:|---------:|-------:|---------:|---------:|
|1  |colCummins_X_S | 1.0000000| 1.0000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|2  |rowCummins_X_S | 0.9824907| 0.9918252| 0.9973532| 1.00226| 0.9965879| 0.9134803|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561248 83.4    2637877 140.9  2637877 140.9
Vcells 2406300 18.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561242 83.4    2637877 140.9  2637877 140.9
Vcells 2456383 18.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCummins_X_S            | 0.094312| 0.0982400| 0.1016903| 0.1009220| 0.102659| 0.162787|
|2  |colCummins(X, rows, cols) | 0.100665| 0.1036300| 0.1095490| 0.1066495| 0.108360| 0.185040|
|3  |colCummins(X[rows, cols]) | 0.263843| 0.2739535| 0.3264051| 0.2787460| 0.284390| 2.706276|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCummins(X, rows, cols) | 1.067362| 1.054866| 1.077280| 1.056752| 1.055533|  1.13670|
|3  |colCummins(X[rows, cols]) | 2.797555| 2.788615| 3.209795| 2.761994| 2.770239| 16.62464|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.070749| 0.0737360| 0.0984904| 0.0760925| 0.0766375| 1.962768|
|2  |rowCummins(X, cols, rows) | 0.122515| 0.1241110| 0.1311011| 0.1274445| 0.1283850| 0.215516|
|3  |rowCummins(X[cols, rows]) | 0.210227| 0.2198035| 0.2598436| 0.2266295| 0.2306065| 2.135546|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X, cols, rows) | 1.731685| 1.683180| 1.331105| 1.674863| 1.675224| 0.1098021|
|3  |rowCummins(X[cols, rows]) | 2.971448| 2.980952| 2.638262| 2.978342| 3.009056| 1.0880277|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+100x1000 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,100x1000,benchmark.png)
![](figures/rowCummins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|      mean|   median|       uq|      max|
|:--|:--------------|------:|------:|---------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 70.749| 73.736|  98.49043|  76.0925|  76.6375| 1962.768|
|1  |colCummins_X_S | 94.312| 98.240| 101.69031| 100.9220| 102.6590|  162.787|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|1  |colCummins_X_S | 1.333051| 1.332321| 1.032489| 1.326307| 1.33954| 0.0829375|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561355 83.4    2637877 140.9  2637877 140.9
Vcells 2407005 18.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561349 83.4    2637877 140.9  2637877 140.9
Vcells 2457088 18.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |colCummins(X, rows, cols) | 0.093609| 0.1004535| 0.1029085| 0.100898| 0.1042510| 0.178896|
|1  |colCummins_X_S            | 0.100430| 0.1082365| 0.1103700| 0.109720| 0.1122675| 0.127488|
|3  |colCummins(X[rows, cols]) | 0.244553| 0.2619015| 0.3056202| 0.266743| 0.2747605| 2.082483|


|   |expr                      |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |colCummins(X, rows, cols) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |colCummins_X_S            | 1.072867| 1.077479| 1.072506| 1.087435| 1.076896|  0.7126375|
|3  |colCummins(X[rows, cols]) | 2.612494| 2.607191| 2.969825| 2.643690| 2.635567| 11.6407466|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.074558| 0.0751395| 0.0812020| 0.0776035| 0.0808845| 0.147444|
|2  |rowCummins(X, cols, rows) | 0.108214| 0.1089590| 0.1573081| 0.1126860| 0.1143565| 2.234060|
|3  |rowCummins(X[cols, rows]) | 0.238110| 0.2413810| 0.2552571| 0.2471210| 0.2543995| 0.483619|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X, cols, rows) | 1.451407| 1.450090| 1.937246| 1.452074| 1.413825| 15.151922|
|3  |rowCummins(X[cols, rows]) | 3.193621| 3.212438| 3.143485| 3.184405| 3.145219|  3.280018|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on integer+1000x100 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,integer,1000x100,benchmark.png)
![](figures/rowCummins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|      mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|---------:|--------:|--------:|-------:|
|2  |rowCummins_X_S |  74.558|  75.1395|  81.20195|  77.6035|  80.8845| 147.444|
|1  |colCummins_X_S | 100.430| 108.2365| 110.37003| 109.7200| 112.2675| 127.488|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.347005| 1.440474| 1.359204| 1.413854| 1.387998| 0.8646537|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,integer,1000x100,benchmark.png)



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
Ncells 1561472 83.4    2637877 140.9  2637877 140.9
Vcells 2498042 19.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561457 83.4    2637877 140.9  2637877 140.9
Vcells 2498210 19.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.001194| 0.0014070| 0.0016884| 0.0015080| 0.0016435| 0.017181|
|2  |colCummins(X, rows, cols) | 0.001447| 0.0016905| 0.0018073| 0.0017690| 0.0018580| 0.003399|
|3  |colCummins(X[rows, cols]) | 0.002054| 0.0022725| 0.0024970| 0.0024175| 0.0025830| 0.007733|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X, rows, cols) | 1.211893| 1.201493| 1.070447| 1.173077| 1.130514| 0.1978348|
|3  |colCummins(X[rows, cols]) | 1.720268| 1.615139| 1.478947| 1.603117| 1.571646| 0.4500902|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.001250| 0.0014120| 0.0016009| 0.0015030| 0.0016055| 0.010104|
|2  |rowCummins(X, cols, rows) | 0.001519| 0.0016705| 0.0018084| 0.0017700| 0.0018970| 0.003165|
|3  |rowCummins(X[cols, rows]) | 0.002042| 0.0022740| 0.0025177| 0.0023625| 0.0025390| 0.005970|


|   |expr                      |    min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCummins_X_S            | 1.0000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCummins(X, cols, rows) | 1.2152| 1.183074| 1.129668| 1.177645| 1.181563| 0.3132423|
|3  |rowCummins(X[cols, rows]) | 1.6336| 1.610482| 1.572736| 1.571856| 1.581439| 0.5908551|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x10 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x10,benchmark.png)
![](figures/rowCummins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowCummins_X_S | 1.250| 1.412| 1.60086|  1.503| 1.6055| 10.104|
|1  |colCummins_X_S | 1.194| 1.407| 1.68835|  1.508| 1.6435| 17.181|


|   |expr           |    min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.0000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 0.9552| 0.9964589| 1.054652| 1.003327| 1.023669| 1.700416|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561571 83.4    2637877 140.9  2637877 140.9
Vcells 2503928 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561565 83.4    2637877 140.9  2637877 140.9
Vcells 2514011 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.015836| 0.0166495| 0.0183026| 0.0173265| 0.0182395| 0.026820|
|2  |colCummins(X, rows, cols) | 0.017144| 0.0176455| 0.0196198| 0.0184515| 0.0196370| 0.028194|
|3  |colCummins(X[rows, cols]) | 0.031667| 0.0319395| 0.0349233| 0.0331185| 0.0357940| 0.058467|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X, rows, cols) | 1.082597| 1.059822| 1.071966| 1.064929| 1.076619| 1.051230|
|3  |colCummins(X[rows, cols]) | 1.999684| 1.918346| 1.908101| 1.911436| 1.962444| 2.179978|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.008521| 0.0089870| 0.0095091| 0.0092405| 0.0095545| 0.017693|
|2  |rowCummins(X, cols, rows) | 0.010815| 0.0117045| 0.0128316| 0.0122105| 0.0127385| 0.033324|
|3  |rowCummins(X[cols, rows]) | 0.023471| 0.0249700| 0.0264618| 0.0260595| 0.0265405| 0.042632|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.269217| 1.302381| 1.349396| 1.321411| 1.333246| 1.883457|
|3  |rowCummins(X[cols, rows]) | 2.754489| 2.778458| 2.782776| 2.820140| 2.777801| 2.409540|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x100 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x100,benchmark.png)
![](figures/rowCummins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S |  8.521|  8.9870|  9.50912|  9.2405|  9.5545| 17.693|
|1  |colCummins_X_S | 15.836| 16.6495| 18.30264| 17.3265| 18.2395| 26.820|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.858467| 1.852621| 1.924746| 1.875061| 1.908996| 1.515854|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561676 83.5    2637877 140.9  2637877 140.9
Vcells 2505266 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561670 83.5    2637877 140.9  2637877 140.9
Vcells 2515349 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.017612| 0.0186060| 0.0199474| 0.0194925| 0.0203715| 0.033524|
|2  |colCummins(X, rows, cols) | 0.018812| 0.0198375| 0.0211520| 0.0207470| 0.0217955| 0.035488|
|3  |colCummins(X[rows, cols]) | 0.034132| 0.0359660| 0.0383129| 0.0379820| 0.0391040| 0.073715|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X, rows, cols) | 1.068135| 1.066188| 1.060391| 1.064358| 1.069902| 1.058585|
|3  |colCummins(X[rows, cols]) | 1.937997| 1.933032| 1.920700| 1.948544| 1.919544| 2.198872|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.009238| 0.0098385| 0.0103609| 0.0101050| 0.0104345| 0.019796|
|2  |rowCummins(X, cols, rows) | 0.013907| 0.0146890| 0.0159522| 0.0152035| 0.0158845| 0.035942|
|3  |rowCummins(X[cols, rows]) | 0.025591| 0.0264260| 0.0281285| 0.0275030| 0.0285975| 0.039279|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.505412| 1.493012| 1.539645| 1.504552| 1.522306| 1.815619|
|3  |rowCummins(X[cols, rows]) | 2.770188| 2.685979| 2.714859| 2.721722| 2.740668| 1.984189|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x10 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x10,benchmark.png)
![](figures/rowCummins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCummins_X_S |  9.238|  9.8385| 10.36094| 10.1050| 10.4345| 19.796|
|1  |colCummins_X_S | 17.612| 18.6060| 19.94738| 19.4925| 20.3715| 33.524|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 1.906473| 1.891142| 1.925248| 1.928996| 1.952322| 1.693473|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561787 83.5    2637877 140.9  2637877 140.9
Vcells 2505341 19.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561781 83.5    2637877 140.9  2637877 140.9
Vcells 2515424 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.009210| 0.0095625| 0.0103152| 0.0097305| 0.0102225| 0.022595|
|2  |colCummins(X, rows, cols) | 0.014396| 0.0150260| 0.0158791| 0.0154640| 0.0160760| 0.037786|
|3  |colCummins(X[rows, cols]) | 0.025709| 0.0261900| 0.0274292| 0.0267950| 0.0276365| 0.041358|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCummins(X, rows, cols) | 1.563084| 1.571346| 1.539397| 1.589230| 1.572609| 1.672317|
|3  |colCummins(X[rows, cols]) | 2.791422| 2.738824| 2.659112| 2.753713| 2.703497| 1.830405|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.008397| 0.0088235| 0.0105709| 0.0090770| 0.0097420| 0.024432|
|2  |rowCummins(X, cols, rows) | 0.011387| 0.0120165| 0.0150094| 0.0124425| 0.0136565| 0.050452|
|3  |rowCummins(X[cols, rows]) | 0.024855| 0.0253145| 0.0301838| 0.0260915| 0.0278670| 0.062625|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.356080| 1.361875| 1.419871| 1.370772| 1.401817| 2.064997|
|3  |rowCummins(X[cols, rows]) | 2.959986| 2.868986| 2.855350| 2.874463| 2.860501| 2.563237|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+10x1000 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,10x1000,benchmark.png)
![](figures/rowCummins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|     mean| median|      uq|    max|
|:--|:--------------|-----:|------:|--------:|------:|-------:|------:|
|2  |rowCummins_X_S | 8.397| 8.8235| 10.57095| 9.0770|  9.7420| 24.432|
|1  |colCummins_X_S | 9.210| 9.5625| 10.31517| 9.7305| 10.2225| 22.595|


|   |expr           |     min|       lq|      mean|   median|       uq|       max|
|:--|:--------------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins_X_S | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins_X_S | 1.09682| 1.083754| 0.9758035| 1.071995| 1.049322| 0.9248117|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561896 83.5    2637877 140.9  2637877 140.9
Vcells 2550724 19.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561890 83.5    2637877 140.9  2637877 140.9
Vcells 2650807 20.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCummins_X_S            | 0.143338| 0.1482300| 0.1714004| 0.1497900| 0.1545345| 1.928523|
|2  |colCummins(X, rows, cols) | 0.154726| 0.1603710| 0.1709617| 0.1660160| 0.1708800| 0.286581|
|3  |colCummins(X[rows, cols]) | 0.320182| 0.3357105| 0.4333242| 0.3386805| 0.3497250| 2.778492|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCummins_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colCummins(X, rows, cols) | 1.079449| 1.081907| 0.9974408| 1.108325| 1.105773| 0.1486013|
|3  |colCummins(X[rows, cols]) | 2.233755| 2.264795| 2.5281400| 2.261035| 2.263087| 1.4407357|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowCummins_X_S            | 0.067876| 0.0731570| 0.1009200| 0.0801510| 0.0912710|   1.919880|
|2  |rowCummins(X, cols, rows) | 0.096437| 0.0979725| 0.1542275| 0.1075745| 0.1247970|   2.186825|
|3  |rowCummins(X[cols, rows]) | 0.256121| 0.2669195| 1.5131764| 0.2910605| 0.3450705| 116.951851|


|   |expr                      |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCummins(X, cols, rows) | 1.420782| 1.339209|  1.528215| 1.342148| 1.367324|  1.139042|
|3  |rowCummins(X[cols, rows]) | 3.773366| 3.648585| 14.993813| 3.631402| 3.780724| 60.916230|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+100x1000 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,100x1000,benchmark.png)
![](figures/rowCummins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|-------:|--------:|-------:|--------:|--------:|
|2  |rowCummins_X_S |  67.876|  73.157| 100.9201|  80.151|  91.2710| 1919.880|
|1  |colCummins_X_S | 143.338| 148.230| 171.4004| 149.790| 154.5345| 1928.523|


|   |expr           |      min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCummins_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins_X_S | 2.111763| 2.02619| 1.698378| 1.868848| 1.693139| 1.004502|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1562003 83.5    2637877 140.9  2637877 140.9
Vcells 2550795 19.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCummins_X_S = colCummins(X_S), `colCummins(X, rows, cols)` = colCummins(X, 
+     rows = rows, cols = cols), `colCummins(X[rows, cols])` = colCummins(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1561997 83.5    2637877 140.9  2637877 140.9
Vcells 2650878 20.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCummins_X_S = rowCummins(X_S), `rowCummins(X, cols, rows)` = rowCummins(X, 
+     rows = cols, cols = rows), `rowCummins(X[cols, rows])` = rowCummins(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colCummins(X, rows, cols) | 0.157067| 0.1627185| 0.1909077| 0.1637545| 0.1701235| 2.084988|
|1  |colCummins_X_S            | 0.154736| 0.1605175| 0.1664668| 0.1645790| 0.1691320| 0.195112|
|3  |colCummins(X[rows, cols]) | 0.331445| 0.3450400| 0.4412550| 0.3522200| 0.3664635| 2.207553|


|   |expr                      |       min|        lq|      mean|   median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |colCummins(X, rows, cols) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCummins_X_S            | 0.9851592| 0.9864736| 0.8719755| 1.005035| 0.9941719| 0.0935794|
|3  |colCummins(X[rows, cols]) | 2.1102141| 2.1204719| 2.3113523| 2.150903| 2.1541028| 1.0587845|
_Table: Benchmarking of rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCummins_X_S            | 0.068236| 0.0714590| 0.1128081| 0.073388| 0.0776040| 1.940834|
|2  |rowCummins(X, cols, rows) | 0.099828| 0.1032955| 0.1453677| 0.104185| 0.1110905| 1.979539|
|3  |rowCummins(X[cols, rows]) | 0.238187| 0.2476665| 0.3026133| 0.254346| 0.2599450| 3.036128|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCummins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCummins(X, cols, rows) | 1.462981| 1.445521| 1.288628| 1.419646| 1.431505| 1.019942|
|3  |rowCummins(X[cols, rows]) | 3.490635| 3.465854| 2.682549| 3.465771| 3.349634| 1.564342|
_Figure: Benchmarking of colCummins_X_S(), colCummins(X, rows, cols)() and colCummins(X[rows, cols])() on double+1000x100 data  as well as rowCummins_X_S(), rowCummins(X, cols, rows)() and rowCummins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins_X_S,double,1000x100,benchmark.png)
![](figures/rowCummins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|      uq|      max|
|:--|:--------------|-------:|--------:|--------:|-------:|-------:|--------:|
|2  |rowCummins_X_S |  68.236|  71.4590| 112.8081|  73.388|  77.604| 1940.834|
|1  |colCummins_X_S | 154.736| 160.5175| 166.4668| 164.579| 169.132|  195.112|


|   |expr           |      min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCummins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCummins_X_S | 2.267659| 2.246288| 1.475664| 2.242587| 2.179424| 0.10053|
_Figure: Benchmarking of colCummins_X_S() and rowCummins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_X_S_vs_rowCummins_X_S,double,1000x100,benchmark.png)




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
Total processing time was 13.38 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCummins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:07:02 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



