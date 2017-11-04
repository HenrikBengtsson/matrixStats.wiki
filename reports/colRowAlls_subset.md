





[matrixStats]: Benchmark report

---------------------------------------



# colAlls() and rowAlls() benchmarks on subsetted computation

This report benchmark the performance of colAlls() and rowAlls() on subsetted computation.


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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1539894 82.3    2637877 140.9  2637877 140.9
Vcells 2336971 17.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538390 82.2    2637877 140.9  2637877 140.9
Vcells 2334061 17.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S            | 0.001696| 0.0018035| 0.0019991| 0.0018630| 0.0019580| 0.012981|
|2  |colAlls(X, rows, cols) | 0.001964| 0.0021025| 0.0023164| 0.0021585| 0.0022285| 0.015302|
|3  |colAlls(X[rows, cols]) | 0.002538| 0.0027185| 0.0028681| 0.0027985| 0.0029195| 0.006314|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAlls(X, rows, cols) | 1.158019| 1.165789| 1.158696| 1.158615| 1.138151| 1.1787998|
|3  |colAlls(X[rows, cols]) | 1.496462| 1.507347| 1.434668| 1.502147| 1.491062| 0.4864032|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S            | 0.001688| 0.0018885| 0.0020675| 0.0019540| 0.0020445| 0.011892|
|2  |rowAlls(X, cols, rows) | 0.001931| 0.0021105| 0.0022347| 0.0021890| 0.0022830| 0.004220|
|3  |rowAlls(X[cols, rows]) | 0.002526| 0.0027310| 0.0030092| 0.0028325| 0.0029420| 0.015927|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls(X, cols, rows) | 1.143957| 1.117554| 1.080906| 1.120266| 1.116654| 0.3548604|
|3  |rowAlls(X[cols, rows]) | 1.496446| 1.446121| 1.455484| 1.449591| 1.438983| 1.3393037|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 10x10 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x10,benchmark.png)
![](figures/rowAlls_X_S,10x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 1.696| 1.8035| 1.99911|  1.863| 1.9580| 12.981|
|2  |rowAlls_X_S | 1.688| 1.8885| 2.06747|  1.954| 2.0445| 11.892|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls_X_S | 0.995283| 1.047131| 1.034195| 1.048846| 1.044178| 0.9161082|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1536927 82.1    2637877 140.9  2637877 140.9
Vcells 2167566 16.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1536930 82.1    2637877 140.9  2637877 140.9
Vcells 2172664 16.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls_X_S            | 0.002251| 0.0025160| 0.0028770| 0.002702| 0.0028875| 0.014360|
|2  |colAlls(X, rows, cols) | 0.002768| 0.0030890| 0.0034995| 0.003281| 0.0034890| 0.016875|
|3  |colAlls(X[rows, cols]) | 0.017396| 0.0180175| 0.0187042| 0.018563| 0.0190325| 0.027122|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X, rows, cols) | 1.229676| 1.227742| 1.216366| 1.214286| 1.208312| 1.175139|
|3  |colAlls(X[rows, cols]) | 7.728121| 7.161168| 6.501338| 6.870096| 6.591342| 1.888719|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S            | 0.004518| 0.0048135| 0.0050364| 0.0049610| 0.0051805| 0.007766|
|2  |rowAlls(X, cols, rows) | 0.004727| 0.0050655| 0.0055116| 0.0052550| 0.0053985| 0.025708|
|3  |rowAlls(X[cols, rows]) | 0.019603| 0.0206365| 0.0214283| 0.0210325| 0.0213720| 0.037400|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(X, cols, rows) | 1.046259| 1.052353| 1.094351| 1.059262| 1.042081| 3.310327|
|3  |rowAlls(X[cols, rows]) | 4.338867| 4.287213| 4.254671| 4.239569| 4.125470| 4.815864|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 100x100 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x100,benchmark.png)
![](figures/rowAlls_X_S,100x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colAlls_X_S | 2.251| 2.5160| 2.87698|  2.702| 2.8875| 14.360|
|2  |rowAlls_X_S | 4.518| 4.8135| 5.03642|  4.961| 5.1805|  7.766|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAlls_X_S | 2.007108| 1.913156| 1.750593| 1.836047| 1.794113| 0.5408078|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538331 82.2    2637877 140.9  2637877 140.9
Vcells 2172016 16.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538325 82.2    2637877 140.9  2637877 140.9
Vcells 2177099 16.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAlls_X_S            | 0.001644| 0.0018145| 0.0019585| 0.0018905| 0.002023| 0.003695|
|2  |colAlls(X, rows, cols) | 0.002774| 0.0029355| 0.0031027| 0.0030690| 0.003181| 0.005582|
|3  |colAlls(X[rows, cols]) | 0.018183| 0.0185870| 0.0194395| 0.0187710| 0.019608| 0.041511|


|   |expr                   |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S            |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colAlls(X, rows, cols) |  1.687348|  1.617801| 1.584181| 1.623380| 1.572417|  1.51069|
|3  |colAlls(X[rows, cols]) | 11.060219| 10.243593| 9.925597| 9.929119| 9.692536| 11.23437|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAlls_X_S            | 0.004671| 0.0052355| 0.0055475| 0.0053955| 0.0057735| 0.008577|
|2  |rowAlls(X, cols, rows) | 0.006650| 0.0070295| 0.0074021| 0.0071655| 0.0073320| 0.028080|
|3  |rowAlls(X[cols, rows]) | 0.019669| 0.0209150| 0.0220067| 0.0215115| 0.0220735| 0.035391|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls(X, cols, rows) | 1.423678| 1.342661| 1.334314| 1.328051| 1.269940| 3.273872|
|3  |rowAlls(X[cols, rows]) | 4.210876| 3.994843| 3.966956| 3.986934| 3.823244| 4.126268|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 1000x10 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x10,benchmark.png)
![](figures/rowAlls_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|   max|
|:--|:-----------|-----:|------:|-------:|------:|------:|-----:|
|1  |colAlls_X_S | 1.644| 1.8145| 1.95852| 1.8905| 2.0230| 3.695|
|2  |rowAlls_X_S | 4.671| 5.2355| 5.54751| 5.3955| 5.7735| 8.577|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAlls_X_S | 2.841241| 2.885368| 2.832501| 2.854007| 2.85393| 2.321245|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538442 82.2    2637877 140.9  2637877 140.9
Vcells 2172756 16.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538436 82.2    2637877 140.9  2637877 140.9
Vcells 2177839 16.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S            | 0.010925| 0.0117170| 0.0127888| 0.0121315| 0.0132870| 0.024134|
|2  |colAlls(X, rows, cols) | 0.012880| 0.0145820| 0.0162169| 0.0153195| 0.0161795| 0.037812|
|3  |colAlls(X[rows, cols]) | 0.027211| 0.0287855| 0.0340043| 0.0300125| 0.0389750| 0.062768|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAlls(X, rows, cols) | 1.178947| 1.244517| 1.268054| 1.262787| 1.217694| 1.566752|
|3  |colAlls(X[rows, cols]) | 2.490709| 2.456729| 2.658905| 2.473931| 2.933318| 2.600812|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowAlls(X, cols, rows) | 0.011129| 0.0124810| 0.0142079| 0.013265| 0.0140085| 0.055735|
|1  |rowAlls_X_S            | 0.012552| 0.0140275| 0.0151691| 0.014730| 0.0155990| 0.027601|
|3  |rowAlls(X[cols, rows]) | 0.028929| 0.0311375| 0.0328238| 0.032261| 0.0336815| 0.053555|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAlls(X, cols, rows) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowAlls_X_S            | 1.127864| 1.123908| 1.067653| 1.110441| 1.113538| 0.4952184|
|3  |rowAlls(X[cols, rows]) | 2.599425| 2.494792| 2.310253| 2.432039| 2.404362| 0.9608863|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 10x1000 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,10x1000,benchmark.png)
![](figures/rowAlls_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAlls_X_S | 10.925| 11.7170| 12.78883| 12.1315| 13.287| 24.134|
|2  |rowAlls_X_S | 12.552| 14.0275| 15.16906| 14.7300| 15.599| 27.601|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 1.148924| 1.197192| 1.186118| 1.214195| 1.174005| 1.143656|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538550 82.2    2637877 140.9  2637877 140.9
Vcells 2195341 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538544 82.2    2637877 140.9  2637877 140.9
Vcells 2245424 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAlls_X_S            | 0.011673| 0.0126180| 0.0130230| 0.0129085| 0.0132165| 0.021804|
|2  |colAlls(X, rows, cols) | 0.012443| 0.0143485| 0.0153952| 0.0149010| 0.0156175| 0.050243|
|3  |colAlls(X[rows, cols]) | 0.174167| 0.1781930| 0.1884014| 0.1836495| 0.1889150| 0.238443|


|   |expr                   |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colAlls_X_S            |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|2  |colAlls(X, rows, cols) |  1.065964|  1.137145|  1.18215|  1.154356|  1.181667|  2.304302|
|3  |colAlls(X[rows, cols]) | 14.920500| 14.122127| 14.46680| 14.227021| 14.293875| 10.935746|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X, cols, rows) | 0.026256| 0.0296740| 0.0322124| 0.0310375| 0.0322650| 0.062682|
|1  |rowAlls_X_S            | 0.034327| 0.0365505| 0.0389212| 0.0375600| 0.0386535| 0.066636|
|3  |rowAlls(X[cols, rows]) | 0.179935| 0.1826685| 0.1927716| 0.1886770| 0.1899645| 0.325564|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAlls(X, cols, rows) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAlls_X_S            | 1.307396| 1.231735| 1.208268| 1.210149| 1.198001| 1.063080|
|3  |rowAlls(X[cols, rows]) | 6.853100| 6.155843| 5.984388| 6.079001| 5.887634| 5.193899|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 100x1000 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,100x1000,benchmark.png)
![](figures/rowAlls_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAlls_X_S | 11.673| 12.6180| 13.02302| 12.9085| 13.2165| 21.804|
|2  |rowAlls_X_S | 34.327| 36.5505| 38.92123| 37.5600| 38.6535| 66.636|


|   |expr        |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAlls_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAlls_X_S | 2.940718| 2.896695| 2.988649| 2.909711| 2.92464| 3.056137|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538658 82.2    2637877 140.9  2637877 140.9
Vcells 2195932 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAlls_X_S = colAlls(X_S), `colAlls(X, rows, cols)` = colAlls(X, rows = rows, 
+     cols = cols), `colAlls(X[rows, cols])` = colAlls(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1538652 82.2    2637877 140.9  2637877 140.9
Vcells 2246015 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAlls_X_S = rowAlls(X_S), `rowAlls(X, cols, rows)` = rowAlls(X, rows = cols, 
+     cols = rows), `rowAlls(X[cols, rows])` = rowAlls(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAlls_X_S            | 0.002241| 0.0025430| 0.0029631| 0.002747| 0.0030585| 0.007088|
|2  |colAlls(X, rows, cols) | 0.003561| 0.0038210| 0.0043365| 0.004060| 0.0043645| 0.019719|
|3  |colAlls(X[rows, cols]) | 0.151464| 0.1522075| 0.1576380| 0.152785| 0.1586870| 0.270067|


|   |expr                   |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAlls_X_S            |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colAlls(X, rows, cols) |  1.589023|  1.502556|  1.463523|  1.477976|  1.427007|  2.782026|
|3  |colAlls(X[rows, cols]) | 67.587684| 59.853519| 53.200903| 55.618857| 51.883930| 38.102003|
_Table: Benchmarking of rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowAlls(X, cols, rows) | 0.023052| 0.0238415| 0.0247329| 0.0243765| 0.0247460| 0.038328|
|1  |rowAlls_X_S            | 0.024827| 0.0256310| 0.0265765| 0.0262165| 0.0271210| 0.041784|
|3  |rowAlls(X[cols, rows]) | 0.189277| 0.1944995| 0.2012850| 0.1985000| 0.2024965| 0.357908|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAlls(X, cols, rows) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |rowAlls_X_S            | 1.077000| 1.075058| 1.074540| 1.075482| 1.095975| 1.090169|
|3  |rowAlls(X[cols, rows]) | 8.210871| 8.158023| 8.138352| 8.143089| 8.182999| 9.338030|
_Figure: Benchmarking of colAlls_X_S(), colAlls(X, rows, cols)() and colAlls(X[rows, cols])() on 1000x100 data  as well as rowAlls_X_S(), rowAlls(X, cols, rows)() and rowAlls(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAlls_X_S,1000x100,benchmark.png)
![](figures/rowAlls_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colAlls_X_S |  2.241|  2.543|  2.96307|  2.7470|  3.0585|  7.088|
|2  |rowAlls_X_S | 24.827| 25.631| 26.57649| 26.2165| 27.1210| 41.784|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAlls_X_S |  1.00000|  1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAlls_X_S | 11.07854| 10.07904| 8.969241| 9.543684| 8.867419| 5.895034|
_Figure: Benchmarking of colAlls_X_S() and rowAlls_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAlls_X_S_vs_rowAlls_X_S,1000x100,benchmark.png)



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
Total processing time was 6.51 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAlls_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:04:59 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



