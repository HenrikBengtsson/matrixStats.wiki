





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks on subsetted computation

This report benchmark the performance of colMins() and rowMins() on subsetted computation.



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
Ncells 1605216 85.8    2637877 140.9  2637877 140.9
Vcells 3130838 23.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604803 85.8    2637877 140.9  2637877 140.9
Vcells 3130448 23.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.001265| 0.0014105| 0.0017416| 0.0015415| 0.0016120| 0.022000|
|2  |colMins(X, rows, cols) | 0.001541| 0.0016585| 0.0018552| 0.0017695| 0.0019200| 0.006024|
|3  |colMins(X[rows, cols]) | 0.002137| 0.0023100| 0.0025788| 0.0024560| 0.0026245| 0.009540|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X, rows, cols) | 1.218182| 1.175824| 1.065245| 1.147908| 1.191067| 0.2738182|
|3  |colMins(X[rows, cols]) | 1.689328| 1.637717| 1.480696| 1.593253| 1.628102| 0.4336364|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.001244| 0.0013545| 0.0016083| 0.0014645| 0.0015965| 0.011968|
|2  |rowMins(X, cols, rows) | 0.001498| 0.0015975| 0.0017426| 0.0016970| 0.0018200| 0.003401|
|3  |rowMins(X[cols, rows]) | 0.002027| 0.0022335| 0.0024435| 0.0023515| 0.0025355| 0.006048|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X, cols, rows) | 1.204180| 1.179402| 1.083502| 1.158757| 1.139994| 0.2841745|
|3  |rowMins(X[cols, rows]) | 1.629421| 1.648948| 1.519281| 1.605668| 1.588162| 0.5053476|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+10x10 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x10,benchmark.png)
![](figures/rowMins_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMins_X_S | 1.244| 1.3545| 1.60834| 1.4645| 1.5965| 11.968|
|1  |colMins_X_S | 1.265| 1.4105| 1.74160| 1.5415| 1.6120| 22.000|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMins_X_S | 1.016881| 1.041344| 1.082856| 1.052578| 1.009709| 1.838235|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1603343 85.7    2637877 140.9  2637877 140.9
Vcells 2798613 21.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1603337 85.7    2637877 140.9  2637877 140.9
Vcells 2803696 21.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins_X_S            | 0.008163| 0.0086130| 0.0090385| 0.008801| 0.0090050| 0.021703|
|2  |colMins(X, rows, cols) | 0.010851| 0.0111620| 0.0115776| 0.011379| 0.0116645| 0.021635|
|3  |colMins(X[rows, cols]) | 0.023701| 0.0244295| 0.0257496| 0.024991| 0.0271690| 0.031973|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X, rows, cols) | 1.329291| 1.295948| 1.280921| 1.292921| 1.295336| 0.9968668|
|3  |colMins(X[rows, cols]) | 2.903467| 2.836352| 2.848888| 2.839564| 3.017102| 1.4732065|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.011646| 0.0119890| 0.0122374| 0.0121345| 0.0123355| 0.015545|
|2  |rowMins(X, cols, rows) | 0.011864| 0.0125525| 0.0131619| 0.0127720| 0.0129480| 0.031963|
|3  |rowMins(X[cols, rows]) | 0.026824| 0.0274255| 0.0279852| 0.0276425| 0.0279315| 0.035667|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.018719| 1.047001| 1.075549| 1.052536| 1.049653| 2.056160|
|3  |rowMins(X[cols, rows]) | 2.303280| 2.287555| 2.286859| 2.278009| 2.264318| 2.294436|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+100x100 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x100,benchmark.png)
![](figures/rowMins_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S |  8.163|  8.613|  9.03847|  8.8010|  9.0050| 21.703|
|2  |rowMins_X_S | 11.646| 11.989| 12.23738| 12.1345| 12.3355| 15.545|


|   |expr        |      min|       lq|     mean|   median|      uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowMins_X_S | 1.426681| 1.391966| 1.353922| 1.378764| 1.36985| 0.7162604|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604738 85.8    2637877 140.9  2637877 140.9
Vcells 2803045 21.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604732 85.8    2637877 140.9  2637877 140.9
Vcells 2808128 21.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.005382| 0.0056705| 0.0058476| 0.0058190| 0.0059615| 0.007782|
|2  |colMins(X, rows, cols) | 0.009848| 0.0101000| 0.0104323| 0.0102560| 0.0105115| 0.020865|
|3  |colMins(X[rows, cols]) | 0.021179| 0.0217230| 0.0227339| 0.0224075| 0.0227655| 0.040629|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.829803| 1.781148| 1.784014| 1.762502| 1.763231| 2.681187|
|3  |colMins(X[rows, cols]) | 3.935154| 3.830879| 3.887698| 3.850748| 3.818754| 5.220894|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.009429| 0.0096475| 0.0101000| 0.0098090| 0.0100575| 0.022760|
|2  |rowMins(X, cols, rows) | 0.012520| 0.0127155| 0.0132229| 0.0129285| 0.0131995| 0.033261|
|3  |rowMins(X[cols, rows]) | 0.024605| 0.0250170| 0.0259610| 0.0255780| 0.0261875| 0.032573|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.327818| 1.318010| 1.309198| 1.318024| 1.312404| 1.461380|
|3  |rowMins(X[cols, rows]) | 2.609503| 2.593107| 2.570399| 2.607605| 2.603778| 1.431151|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+1000x10 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x10,benchmark.png)
![](figures/rowMins_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|     mean| median|      uq|    max|
|:--|:-----------|-----:|------:|--------:|------:|-------:|------:|
|1  |colMins_X_S | 5.382| 5.6705|  5.84764|  5.819|  5.9615|  7.782|
|2  |rowMins_X_S | 9.429| 9.6475| 10.10000|  9.809| 10.0575| 22.760|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.751951| 1.701349| 1.727192| 1.685685| 1.687075| 2.924698|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604849 85.8    2637877 140.9  2637877 140.9
Vcells 2803787 21.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604843 85.8    2637877 140.9  2637877 140.9
Vcells 2808870 21.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.019702| 0.0201240| 0.0203285| 0.0202895| 0.0204820| 0.021822|
|2  |colMins(X, rows, cols) | 0.020122| 0.0216535| 0.0230567| 0.0224230| 0.0232605| 0.058782|
|3  |colMins(X[rows, cols]) | 0.034869| 0.0354200| 0.0360147| 0.0356470| 0.0360305| 0.042091|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.021318| 1.076004| 1.134208| 1.105153| 1.135656| 2.693704|
|3  |colMins(X[rows, cols]) | 1.769820| 1.760088| 1.771638| 1.756919| 1.759130| 1.928833|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMins(X, cols, rows) | 0.016494| 0.0173910| 0.0187594| 0.0178195| 0.0185185| 0.043317|
|1  |rowMins_X_S            | 0.021245| 0.0219125| 0.0226804| 0.0222690| 0.0226795| 0.035862|
|3  |rowMins(X[cols, rows]) | 0.037448| 0.0383940| 0.0399210| 0.0389190| 0.0401965| 0.052598|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins(X, cols, rows) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMins_X_S            | 1.288044| 1.259991| 1.209021| 1.249698| 1.224694| 0.8278967|
|3  |rowMins(X[cols, rows]) | 2.270401| 2.207694| 2.128059| 2.184068| 2.170613| 1.2142577|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+10x1000 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,10x1000,benchmark.png)
![](figures/rowMins_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S | 19.702| 20.1240| 20.32848| 20.2895| 20.4820| 21.822|
|2  |rowMins_X_S | 21.245| 21.9125| 22.68044| 22.2690| 22.6795| 35.862|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.078317| 1.088874| 1.115698| 1.097563| 1.107289| 1.643387|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604958 85.8    2637877 140.9  2637877 140.9
Vcells 2826382 21.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1604952 85.8    2637877 140.9  2637877 140.9
Vcells 2876465 22.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.065824| 0.0676360| 0.0717735| 0.0695900| 0.0718645| 0.117152|
|2  |colMins(X, rows, cols) | 0.119573| 0.1206145| 0.1251251| 0.1236905| 0.1252515| 0.207933|
|3  |colMins(X[rows, cols]) | 0.231238| 0.2427930| 0.2678095| 0.2517875| 0.2745715| 0.738882|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.816556| 1.783289| 1.743334| 1.777418| 1.742884| 1.774899|
|3  |colMins(X[rows, cols]) | 3.512974| 3.589701| 3.731316| 3.618156| 3.820683| 6.307037|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins_X_S            | 0.089868| 0.0995210| 0.1052609| 0.103399| 0.1072910| 0.155415|
|2  |rowMins(X, cols, rows) | 0.107587| 0.1204250| 0.1301106| 0.123634| 0.1287955| 0.201056|
|3  |rowMins(X[cols, rows]) | 0.222153| 0.2476085| 0.2629016| 0.252773| 0.2632920| 0.407753|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.197167| 1.210046| 1.236077| 1.195698| 1.200432| 1.293672|
|3  |rowMins(X[cols, rows]) | 2.471992| 2.488002| 2.497619| 2.444637| 2.453999| 2.623640|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+100x1000 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,100x1000,benchmark.png)
![](figures/rowMins_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|      mean|  median|       uq|     max|
|:--|:-----------|------:|------:|---------:|-------:|--------:|-------:|
|1  |colMins_X_S | 65.824| 67.636|  71.77348|  69.590|  71.8645| 117.152|
|2  |rowMins_X_S | 89.868| 99.521| 105.26090| 103.399| 107.2910| 155.415|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins_X_S | 1.365277| 1.471421| 1.466571| 1.485831| 1.492962| 1.32661|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605065 85.8    2637877 140.9  2637877 140.9
Vcells 2827079 21.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605059 85.8    2637877 140.9  2637877 140.9
Vcells 2877162 22.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.042744| 0.0444550| 0.0462452| 0.0453485| 0.0470650| 0.071148|
|2  |colMins(X, rows, cols) | 0.078167| 0.0812835| 0.0847382| 0.0816170| 0.0845665| 0.197383|
|3  |colMins(X[rows, cols]) | 0.179989| 0.1886595| 0.1941721| 0.1900125| 0.1965830| 0.251285|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.828725| 1.828445| 1.832367| 1.799773| 1.796802| 2.774259|
|3  |colMins(X[rows, cols]) | 4.210860| 4.243831| 4.198752| 4.190050| 4.176840| 3.531863|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.077931| 0.0866255| 0.0902261| 0.0878345| 0.0902230| 0.122573|
|2  |rowMins(X, cols, rows) | 0.092948| 0.1000910| 0.1032818| 0.1008190| 0.1047255| 0.139671|
|3  |rowMins(X[cols, rows]) | 0.232454| 0.2523675| 0.2638457| 0.2618545| 0.2661810| 0.364653|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.192696| 1.155445| 1.144700| 1.147829| 1.160741| 1.139492|
|3  |rowMins(X[cols, rows]) | 2.982818| 2.913317| 2.924273| 2.981226| 2.950257| 2.974986|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on integer+1000x100 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,integer,1000x100,benchmark.png)
![](figures/rowMins_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|     max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMins_X_S | 42.744| 44.4550| 46.24519| 45.3485| 47.065|  71.148|
|2  |rowMins_X_S | 77.931| 86.6255| 90.22609| 87.8345| 90.223| 122.573|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.823203| 1.948611| 1.951037| 1.936878| 1.916987| 1.722789|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,integer,1000x100,benchmark.png)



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
Ncells 1605182 85.8    2637877 140.9  2637877 140.9
Vcells 2918102 22.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605167 85.8    2637877 140.9  2637877 140.9
Vcells 2918270 22.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.001199| 0.0012870| 0.0014728| 0.0013575| 0.0014250| 0.011265|
|2  |colMins(X, rows, cols) | 0.001427| 0.0015280| 0.0016605| 0.0016235| 0.0017160| 0.003557|
|3  |colMins(X[rows, cols]) | 0.002006| 0.0021995| 0.0024670| 0.0022675| 0.0023905| 0.015623|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMins(X, rows, cols) | 1.190158| 1.187257| 1.127496| 1.195948| 1.204211| 0.3157568|
|3  |colMins(X[rows, cols]) | 1.673061| 1.709013| 1.675125| 1.670350| 1.677544| 1.3868620|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.001333| 0.0014105| 0.0016415| 0.0014990| 0.0015805| 0.013157|
|2  |rowMins(X, cols, rows) | 0.001544| 0.0016895| 0.0018160| 0.0017600| 0.0018385| 0.004188|
|3  |rowMins(X[cols, rows]) | 0.002181| 0.0023020| 0.0024929| 0.0024075| 0.0025445| 0.007259|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins(X, cols, rows) | 1.158290| 1.197802| 1.106292| 1.174116| 1.163239| 0.3183096|
|3  |rowMins(X[cols, rows]) | 1.636159| 1.632045| 1.518687| 1.606071| 1.609934| 0.5517215|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+10x10 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x10,benchmark.png)
![](figures/rowMins_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colMins_X_S | 1.199| 1.2870| 1.47275| 1.3575| 1.4250| 11.265|
|2  |rowMins_X_S | 1.333| 1.4105| 1.64151| 1.4990| 1.5805| 13.157|


|   |expr        |     min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.11176| 1.09596| 1.114588| 1.104236| 1.109123| 1.167954|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605281 85.8    2637877 140.9  2637877 140.9
Vcells 2923972 22.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605275 85.8    2637877 140.9  2637877 140.9
Vcells 2934055 22.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.008294| 0.0089170| 0.0095493| 0.0091820| 0.0094845| 0.033199|
|2  |colMins(X, rows, cols) | 0.012040| 0.0128250| 0.0133852| 0.0131180| 0.0134600| 0.026427|
|3  |colMins(X[rows, cols]) | 0.023755| 0.0253655| 0.0293365| 0.0288935| 0.0316780| 0.046738|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.451652| 1.438264| 1.401693| 1.428665| 1.419158| 0.796018|
|3  |colMins(X[rows, cols]) | 2.864119| 2.844623| 3.072100| 3.146755| 3.339976| 1.407814|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.011770| 0.012225| 0.0128928| 0.0124555| 0.0132575| 0.025936|
|2  |rowMins(X, cols, rows) | 0.013857| 0.014402| 0.0153076| 0.0146490| 0.0155725| 0.036734|
|3  |rowMins(X[cols, rows]) | 0.027439| 0.027853| 0.0292090| 0.0285985| 0.0299160| 0.038609|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.177315| 1.178078| 1.187302| 1.176107| 1.174618| 1.416332|
|3  |rowMins(X[cols, rows]) | 2.331266| 2.278364| 2.265528| 2.296054| 2.256534| 1.488626|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+100x100 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x100,benchmark.png)
![](figures/rowMins_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S |  8.294|  8.917|  9.54932|  9.1820|  9.4845| 33.199|
|2  |rowMins_X_S | 11.770| 12.225| 12.89279| 12.4555| 13.2575| 25.936|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins_X_S | 1.419098| 1.370977| 1.350127| 1.356513| 1.397807| 0.7812284|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605386 85.8    2637877 140.9  2637877 140.9
Vcells 2925304 22.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605380 85.8    2637877 140.9  2637877 140.9
Vcells 2935387 22.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.007179| 0.007564| 0.0079092| 0.0078015| 0.0079985| 0.011182|
|2  |colMins(X, rows, cols) | 0.011141| 0.011676| 0.0120724| 0.0119850| 0.0123430| 0.018182|
|3  |colMins(X[rows, cols]) | 0.023712| 0.024707| 0.0263083| 0.0253225| 0.0264775| 0.060084|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.551887| 1.543628| 1.526377| 1.536243| 1.543164| 1.626006|
|3  |colMins(X[rows, cols]) | 3.302967| 3.266393| 3.326297| 3.245850| 3.310308| 5.373278|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.010879| 0.0111200| 0.0113876| 0.0112245| 0.0115565| 0.015887|
|2  |rowMins(X, cols, rows) | 0.013915| 0.0142560| 0.0149922| 0.0145370| 0.0148835| 0.040225|
|3  |rowMins(X[cols, rows]) | 0.027119| 0.0278625| 0.0289028| 0.0283605| 0.0291550| 0.043693|


|   |expr                   |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 1.279070| 1.282014| 1.31654| 1.295113| 1.287890| 2.531944|
|3  |rowMins(X[cols, rows]) | 2.492784| 2.505621| 2.53809| 2.526660| 2.522823| 2.750236|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+1000x10 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x10,benchmark.png)
![](figures/rowMins_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins_X_S |  7.179|  7.564|  7.90918|  7.8015|  7.9985| 11.182|
|2  |rowMins_X_S | 10.879| 11.120| 11.38760| 11.2245| 11.5565| 15.887|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.515392| 1.470122| 1.439795| 1.438762| 1.444833| 1.420765|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605497 85.8    2637877 140.9  2637877 140.9
Vcells 2925379 22.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605491 85.8    2637877 140.9  2637877 140.9
Vcells 2935462 22.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.014037| 0.0165875| 0.0178388| 0.0179410| 0.0190920| 0.027566|
|2  |colMins(X, rows, cols) | 0.023098| 0.0260915| 0.0283944| 0.0278245| 0.0292785| 0.063705|
|3  |colMins(X[rows, cols]) | 0.030537| 0.0334155| 0.0350906| 0.0348960| 0.0362200| 0.049493|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMins(X, rows, cols) | 1.645508| 1.572962| 1.591724| 1.550889| 1.533548| 2.310999|
|3  |colMins(X[rows, cols]) | 2.175465| 2.014499| 1.967092| 1.945042| 1.897130| 1.795436|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.021825| 0.0228390| 0.0236674| 0.0236785| 0.0241830| 0.028119|
|2  |rowMins(X, cols, rows) | 0.020717| 0.0239095| 0.0251887| 0.0250200| 0.0257875| 0.052383|
|3  |rowMins(X[cols, rows]) | 0.038721| 0.0400900| 0.0417051| 0.0407545| 0.0420250| 0.056608|


|   |expr                   |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins_X_S            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins(X, cols, rows) | 0.9492325| 1.046872| 1.064277| 1.056655| 1.066348| 1.862904|
|3  |rowMins(X[cols, rows]) | 1.7741581| 1.755331| 1.762133| 1.721161| 1.737791| 2.013158|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+10x1000 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,10x1000,benchmark.png)
![](figures/rowMins_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins_X_S | 14.037| 16.5875| 17.83880| 17.9410| 19.092| 27.566|
|2  |rowMins_X_S | 21.825| 22.8390| 23.66742| 23.6785| 24.183| 28.119|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.554819| 1.37688| 1.326738| 1.319798| 1.266656| 1.020061|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605606 85.8    2637877 140.9  2637877 140.9
Vcells 2970747 22.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605600 85.8    2637877 140.9  2637877 140.9
Vcells 3070830 23.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.082533| 0.0934935| 0.0950204| 0.0948855| 0.0973655| 0.110302|
|2  |colMins(X, rows, cols) | 0.114212| 0.1331925| 0.1345303| 0.1344665| 0.1387835| 0.212760|
|3  |colMins(X[rows, cols]) | 0.226955| 0.2546410| 0.2852814| 0.2688770| 0.2716595| 2.479233|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colMins(X, rows, cols) | 1.383834| 1.424618| 1.415803| 1.417145| 1.425387|  1.928886|
|3  |colMins(X[rows, cols]) | 2.749870| 2.723622| 3.002316| 2.833700| 2.790100| 22.476773|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.092877| 0.1059570| 0.1093946| 0.1072915| 0.1110800| 0.176237|
|2  |rowMins(X, cols, rows) | 0.122797| 0.1384135| 0.1434835| 0.1401455| 0.1451375| 0.207293|
|3  |rowMins(X[cols, rows]) | 0.253427| 0.2884205| 0.3223843| 0.2929135| 0.3033320| 2.522664|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowMins(X, cols, rows) | 1.322146| 1.306318| 1.311614| 1.306212| 1.306603|  1.176217|
|3  |rowMins(X[cols, rows]) | 2.728630| 2.722052| 2.946984| 2.730072| 2.730753| 14.314043|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+100x1000 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,100x1000,benchmark.png)
![](figures/rowMins_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|       lq|      mean|   median|       uq|     max|
|:--|:-----------|------:|--------:|---------:|--------:|--------:|-------:|
|1  |colMins_X_S | 82.533|  93.4935|  95.02044|  94.8855|  97.3655| 110.302|
|2  |rowMins_X_S | 92.877| 105.9570| 109.39465| 107.2915| 111.0800| 176.237|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.125332| 1.133309| 1.151275| 1.130747| 1.140856| 1.597768|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605713 85.8    2637877 140.9  2637877 140.9
Vcells 2970818 22.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins_X_S = colMins(X_S, na.rm = FALSE), `colMins(X, rows, cols)` = colMins(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMins(X[rows, cols])` = colMins(X[rows, cols], na.rm = FALSE), 
+     unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1605707 85.8    2637877 140.9  2637877 140.9
Vcells 3070901 23.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins_X_S = rowMins(X_S, na.rm = FALSE), `rowMins(X, cols, rows)` = rowMins(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMins(X[cols, rows])` = rowMins(X[cols, rows], na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins_X_S            | 0.059540| 0.062055| 0.0637100| 0.0634810| 0.0645480| 0.075276|
|2  |colMins(X, rows, cols) | 0.093185| 0.096765| 0.0993811| 0.0969840| 0.1006130| 0.175640|
|3  |colMins(X[rows, cols]) | 0.226145| 0.237093| 0.2633100| 0.2411385| 0.2466055| 2.390764|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colMins(X, rows, cols) | 1.565082| 1.559343| 1.559897| 1.527764| 1.558731|  2.33328|
|3  |colMins(X[rows, cols]) | 3.798203| 3.820691| 4.132944| 3.798593| 3.820498| 31.75998|
_Table: Benchmarking of rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins_X_S            | 0.082743| 0.0885085| 0.0925536| 0.0904485| 0.0931495| 0.161915|
|2  |rowMins(X, cols, rows) | 0.109238| 0.1174335| 0.1204865| 0.1179970| 0.1222760| 0.147076|
|3  |rowMins(X[cols, rows]) | 0.244705| 0.2569450| 0.2942012| 0.2649455| 0.2722090| 2.468349|


|   |expr                   |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowMins_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |rowMins(X, cols, rows) | 1.320208| 1.326805| 1.301803| 1.304577| 1.312685|  0.9083531|
|3  |rowMins(X[cols, rows]) | 2.957410| 2.903055| 3.178711| 2.929241| 2.922281| 15.2447210|
_Figure: Benchmarking of colMins_X_S(), colMins(X, rows, cols)() and colMins(X[rows, cols])() on double+1000x100 data  as well as rowMins_X_S(), rowMins(X, cols, rows)() and rowMins(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins_X_S,double,1000x100,benchmark.png)
![](figures/rowMins_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|     max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colMins_X_S | 59.540| 62.0550| 63.71003| 63.4810| 64.5480|  75.276|
|2  |rowMins_X_S | 82.743| 88.5085| 92.55361| 90.4485| 93.1495| 161.915|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins_X_S | 1.389704| 1.426291| 1.452732| 1.424812| 1.443104| 2.150951|
_Figure: Benchmarking of colMins_X_S() and rowMins_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_X_S_vs_rowMins_X_S,double,1000x100,benchmark.png)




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
Total processing time was 13.53 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMins_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:13:06 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



