





[matrixStats]: Benchmark report

---------------------------------------



# colDiffs() and rowDiffs() benchmarks on subsetted computation

This report benchmark the performance of colDiffs() and rowDiffs() on subsetted computation.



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
Ncells 1577675 84.3    2637877 140.9  2637877 140.9
Vcells 2865244 21.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577684 84.3    2637877 140.9  2637877 140.9
Vcells 2865838 21.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.001529| 0.0016865| 0.0018984| 0.0017825| 0.0018600| 0.009970|
|2  |colDiffs(X, rows, cols) | 0.001826| 0.0020115| 0.0021557| 0.0020950| 0.0021860| 0.004288|
|3  |colDiffs(X[rows, cols]) | 0.002443| 0.0025760| 0.0027312| 0.0026605| 0.0027835| 0.005769|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.194245| 1.192707| 1.135557| 1.175316| 1.175269| 0.4300903|
|3  |colDiffs(X[rows, cols]) | 1.597776| 1.527424| 1.438693| 1.492567| 1.496505| 0.5786359|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.001545| 0.0017205| 0.0019081| 0.0017825| 0.0019055| 0.011815|
|2  |rowDiffs(X, cols, rows) | 0.001821| 0.0020405| 0.0021568| 0.0021175| 0.0022350| 0.003918|
|3  |rowDiffs(X[cols, rows]) | 0.002362| 0.0025930| 0.0028804| 0.0027005| 0.0028305| 0.015514|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 1.178641| 1.185992| 1.130329| 1.187938| 1.172921| 0.3316124|
|3  |rowDiffs(X[cols, rows]) | 1.528803| 1.507120| 1.509570| 1.515007| 1.485437| 1.3130766|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 1.529| 1.6865| 1.89839| 1.7825| 1.8600|  9.970|
|2  |rowDiffs_X_S | 1.545| 1.7205| 1.90810| 1.7825| 1.9055| 11.815|


|   |expr         |      min|      lq|     mean| median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.00000| 1.000000|      1| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.010464| 1.02016| 1.005115|      1| 1.024462| 1.185055|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1576232 84.2    2637877 140.9  2637877 140.9
Vcells 2534011 19.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1576226 84.2    2637877 140.9  2637877 140.9
Vcells 2539094 19.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.007581| 0.0082665| 0.0097928| 0.0087185| 0.0112595| 0.032216|
|2  |colDiffs(X, rows, cols) | 0.012538| 0.0138510| 0.0154223| 0.0144560| 0.0164425| 0.030986|
|3  |colDiffs(X[rows, cols]) | 0.022530| 0.0246925| 0.0269459| 0.0260670| 0.0288145| 0.039942|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.653871| 1.675558| 1.574855| 1.658083| 1.460322| 0.9618202|
|3  |colDiffs(X[rows, cols]) | 2.971903| 2.987056| 2.751603| 2.989849| 2.559128| 1.2398187|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.007462| 0.007703| 0.0081142| 0.0080725| 0.0083285| 0.009858|
|2  |rowDiffs(X, cols, rows) | 0.011778| 0.012097| 0.0129396| 0.0122760| 0.0128520| 0.030595|
|3  |rowDiffs(X[cols, rows]) | 0.022482| 0.022890| 0.0240559| 0.0235120| 0.0244975| 0.038791|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.578397| 1.570427| 1.594682| 1.520719| 1.543135| 3.103571|
|3  |rowDiffs(X[cols, rows]) | 3.012865| 2.971570| 2.964660| 2.912605| 2.941406| 3.934977|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|      uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-------:|------:|
|2  |rowDiffs_X_S | 7.462| 7.7030| 8.11423| 8.0725|  8.3285|  9.858|
|1  |colDiffs_X_S | 7.581| 8.2665| 9.79281| 8.7185| 11.2595| 32.216|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.015948| 1.073153| 1.206869| 1.080025| 1.351924| 3.268006|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577622 84.3    2637877 140.9  2637877 140.9
Vcells 2538453 19.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577616 84.3    2637877 140.9  2637877 140.9
Vcells 2543536 19.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.007688| 0.0083190| 0.0094193| 0.0086780| 0.0097025| 0.019959|
|2  |colDiffs(X, rows, cols) | 0.013290| 0.0141320| 0.0158006| 0.0148390| 0.0154925| 0.029306|
|3  |colDiffs(X[rows, cols]) | 0.023320| 0.0245975| 0.0272893| 0.0258355| 0.0267535| 0.058814|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.728668| 1.698762| 1.677461| 1.709956| 1.596753| 1.468310|
|3  |colDiffs(X[rows, cols]) | 3.033299| 2.956786| 2.897157| 2.977126| 2.757382| 2.946741|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.008007| 0.0083465| 0.0089105| 0.0086365| 0.0090020| 0.015436|
|2  |rowDiffs(X, cols, rows) | 0.013931| 0.0143340| 0.0155426| 0.0148395| 0.0154415| 0.042970|
|3  |rowDiffs(X[cols, rows]) | 0.023150| 0.0237370| 0.0246894| 0.0244365| 0.0249345| 0.031395|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.739853| 1.717367| 1.744297| 1.718231| 1.715341| 2.783752|
|3  |rowDiffs(X[cols, rows]) | 2.891220| 2.843947| 2.770810| 2.829445| 2.769884| 2.033882|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 8.007| 8.3465| 8.91054| 8.6365| 9.0020| 15.436|
|1  |colDiffs_X_S | 7.688| 8.3190| 9.41934| 8.6780| 9.7025| 19.959|


|   |expr         |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 0.9601599| 0.9967052| 1.057101| 1.004805| 1.077816| 1.293016|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577733 84.3    2637877 140.9  2637877 140.9
Vcells 2539194 19.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577727 84.3    2637877 140.9  2637877 140.9
Vcells 2544277 19.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.007155| 0.0075675| 0.0081544| 0.0079425| 0.0083005| 0.013193|
|2  |colDiffs(X, rows, cols) | 0.012704| 0.0134910| 0.0147131| 0.0139665| 0.0145025| 0.050694|
|3  |colDiffs(X[rows, cols]) | 0.022195| 0.0234310| 0.0246209| 0.0244170| 0.0252560| 0.035920|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.775542| 1.782755| 1.804323| 1.758451| 1.747184| 3.842492|
|3  |colDiffs(X[rows, cols]) | 3.102027| 3.096267| 3.019353| 3.074221| 3.042708| 2.722656|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.006718| 0.0069605| 0.0074398| 0.0073080| 0.0076060| 0.011028|
|2  |rowDiffs(X, cols, rows) | 0.011044| 0.0113920| 0.0120543| 0.0118945| 0.0120645| 0.029349|
|3  |rowDiffs(X[cols, rows]) | 0.022386| 0.0230385| 0.0240293| 0.0238865| 0.0244530| 0.036859|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.643942| 1.636664| 1.620239| 1.627600| 1.586182| 2.661317|
|3  |rowDiffs(X[cols, rows]) | 3.332242| 3.309891| 3.229811| 3.268541| 3.214962| 3.342310|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 6.718| 6.9605| 7.43984| 7.3080| 7.6060| 11.028|
|1  |colDiffs_X_S | 7.155| 7.5675| 8.15435| 7.9425| 8.3005| 13.193|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.065049| 1.087206| 1.096038| 1.086823| 1.091309| 1.196319|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577842 84.3    2637877 140.9  2637877 140.9
Vcells 2561786 19.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577836 84.3    2637877 140.9  2637877 140.9
Vcells 2611869 20.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.058876| 0.0595420| 0.0830058| 0.0612825| 0.0625645| 1.927111|
|2  |colDiffs(X, rows, cols) | 0.109970| 0.1106525| 0.1384196| 0.1120730| 0.1148805| 2.089229|
|3  |colDiffs(X[rows, cols]) | 0.223737| 0.2362770| 0.2440098| 0.2396230| 0.2451740| 0.310235|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.867824| 1.858394| 1.667589| 1.828793| 1.836193| 1.0841249|
|3  |colDiffs(X[rows, cols]) | 3.800139| 3.968241| 2.939671| 3.910137| 3.918740| 0.1609845|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.059071| 0.0594360| 0.0623584| 0.061382| 0.0629705| 0.103894|
|2  |rowDiffs(X, cols, rows) | 0.100120| 0.1007910| 0.1056015| 0.104206| 0.1050805| 0.153616|
|3  |rowDiffs(X[cols, rows]) | 0.215193| 0.2191935| 0.2641092| 0.223545| 0.2282945| 2.164180|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X, cols, rows) | 1.694910| 1.695790| 1.693461| 1.697664| 1.668726|  1.478584|
|3  |rowDiffs(X[cols, rows]) | 3.642955| 3.687891| 4.235342| 3.641866| 3.625420| 20.830654|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean|  median|      uq|      max|
|:--|:------------|------:|------:|--------:|-------:|-------:|--------:|
|1  |colDiffs_X_S | 58.876| 59.542| 83.00581| 61.2825| 62.5645| 1927.111|
|2  |rowDiffs_X_S | 59.071| 59.436| 62.35840| 61.3820| 62.9705|  103.894|


|   |expr         |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs_X_S | 1.003312| 0.9982197| 0.7512534| 1.001624| 1.006489| 0.0539118|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577949 84.3    2637877 140.9  2637877 140.9
Vcells 2562430 19.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1577943 84.3    2637877 140.9  2637877 140.9
Vcells 2612513 20.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|        max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |colDiffs_X_S            | 0.059810| 0.0624020| 0.0697998| 0.0634750| 0.073180|   0.116130|
|2  |colDiffs(X, rows, cols) | 0.108294| 0.1094455| 0.1424464| 0.1133110| 0.132412|   2.058936|
|3  |colDiffs(X[rows, cols]) | 0.203868| 0.2121080| 1.4733657| 0.2157675| 0.256550| 123.866532|


|   |expr                    |      min|       lq|      mean|   median|       uq|        max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|----------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|    1.00000|
|2  |colDiffs(X, rows, cols) | 1.810634| 1.753878|  2.040784| 1.785128| 1.809402|   17.72958|
|3  |colDiffs(X[rows, cols]) | 3.408594| 3.399058| 21.108442| 3.399252| 3.505739| 1066.61958|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.055993| 0.0602575| 0.0641254| 0.0620700| 0.0632185| 0.111343|
|2  |rowDiffs(X, cols, rows) | 0.099737| 0.1044335| 0.1296709| 0.1077195| 0.1110500| 2.072212|
|3  |rowDiffs(X[cols, rows]) | 0.216056| 0.2256820| 0.2626691| 0.2311800| 0.2355975| 2.496690|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowDiffs(X, cols, rows) | 1.781241| 1.733120| 2.022146| 1.735452| 1.756606| 18.61107|
|3  |rowDiffs(X[cols, rows]) | 3.858625| 3.745293| 4.096180| 3.724505| 3.726718| 22.42341|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean| median|      uq|     max|
|:--|:------------|------:|-------:|--------:|------:|-------:|-------:|
|2  |rowDiffs_X_S | 55.993| 60.2575| 64.12538| 62.070| 63.2185| 111.343|
|1  |colDiffs_X_S | 59.810| 62.4020| 69.79983| 63.475| 73.1800| 116.130|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.068169| 1.035589| 1.08849| 1.022636| 1.157572| 1.042993|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,1000x100,benchmark.png)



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
Ncells 1578066 84.3    2637877 140.9  2637877 140.9
Vcells 2653450 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578051 84.3    2637877 140.9  2637877 140.9
Vcells 2653618 20.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.001432| 0.0016785| 0.0018596| 0.0017530| 0.0018520| 0.010889|
|2  |colDiffs(X, rows, cols) | 0.001730| 0.0019625| 0.0020876| 0.0020460| 0.0021885| 0.003449|
|3  |colDiffs(X[rows, cols]) | 0.002381| 0.0025740| 0.0027171| 0.0026895| 0.0027755| 0.005946|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.208101| 1.169199| 1.122596| 1.167142| 1.181696| 0.3167417|
|3  |colDiffs(X[rows, cols]) | 1.662710| 1.533512| 1.461131| 1.534227| 1.498650| 0.5460557|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.001425| 0.0016280| 0.0019744| 0.001726| 0.0018215| 0.015063|
|2  |rowDiffs(X, cols, rows) | 0.001734| 0.0019245| 0.0020357| 0.001995| 0.0020890| 0.003884|
|3  |rowDiffs(X[cols, rows]) | 0.002245| 0.0025135| 0.0026913| 0.002608| 0.0027270| 0.006281|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 1.216842| 1.182125| 1.031058| 1.155852| 1.146857| 0.2578504|
|3  |rowDiffs(X[cols, rows]) | 1.575439| 1.543919| 1.363115| 1.511008| 1.497118| 0.4169820|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x10,benchmark.png)
![](figures/rowDiffs_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 1.425| 1.6280| 1.97439|  1.726| 1.8215| 15.063|
|1  |colDiffs_X_S | 1.432| 1.6785| 1.85960|  1.753| 1.8520| 10.889|


|   |expr         |      min|      lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|-------:|---------:|--------:|--------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs_X_S | 1.004912| 1.03102| 0.9418605| 1.015643| 1.016744| 0.7228972|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578165 84.3    2637877 140.9  2637877 140.9
Vcells 2659315 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578159 84.3    2637877 140.9  2637877 140.9
Vcells 2669398 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.005426| 0.0060330| 0.0070164| 0.006202| 0.0066555| 0.019564|
|2  |colDiffs(X, rows, cols) | 0.010448| 0.0110090| 0.0121946| 0.011350| 0.0120720| 0.025189|
|3  |colDiffs(X[rows, cols]) | 0.020496| 0.0212975| 0.0235906| 0.022208| 0.0238120| 0.037857|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.925544| 1.824797| 1.738012| 1.830055| 1.813838| 1.287518|
|3  |colDiffs(X[rows, cols]) | 3.777368| 3.530167| 3.362203| 3.580780| 3.577793| 1.935034|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs_X_S            | 0.005600| 0.0059945| 0.0066632| 0.0062360| 0.006558| 0.021056|
|2  |rowDiffs(X, cols, rows) | 0.010485| 0.0111115| 0.0120856| 0.0114915| 0.012051| 0.036065|
|3  |rowDiffs(X[cols, rows]) | 0.020609| 0.0214070| 0.0228670| 0.0221270| 0.023347| 0.036321|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.872321| 1.853616| 1.813770| 1.842768| 1.837603| 1.712813|
|3  |rowDiffs(X[cols, rows]) | 3.680179| 3.571107| 3.431824| 3.548268| 3.560079| 1.724972|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x100,benchmark.png)
![](figures/rowDiffs_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 5.426| 6.0330| 7.01642|  6.202| 6.6555| 19.564|
|2  |rowDiffs_X_S | 5.600| 5.9945| 6.66323|  6.236| 6.5580| 21.056|


|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowDiffs_X_S | 1.032068| 0.9936184| 0.9496624| 1.005482| 0.9853505| 1.076262|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578270 84.3    2637877 140.9  2637877 140.9
Vcells 2660631 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578264 84.3    2637877 140.9  2637877 140.9
Vcells 2670714 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.005875| 0.0063185| 0.0084736| 0.0071915| 0.0107170| 0.020612|
|2  |colDiffs(X, rows, cols) | 0.011620| 0.0122315| 0.0162597| 0.0133920| 0.0215735| 0.035912|
|3  |colDiffs(X[rows, cols]) | 0.023013| 0.0238315| 0.0311695| 0.0262615| 0.0422055| 0.052278|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.977872| 1.935823| 1.918873| 1.862198| 2.013017| 1.742286|
|3  |colDiffs(X[rows, cols]) | 3.917106| 3.771702| 3.678442| 3.651742| 3.938182| 2.536290|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.005800| 0.006237| 0.0070165| 0.006422| 0.0067885| 0.024719|
|2  |rowDiffs(X, cols, rows) | 0.012543| 0.013291| 0.0144116| 0.013810| 0.0143575| 0.039680|
|3  |rowDiffs(X[cols, rows]) | 0.022146| 0.023007| 0.0243697| 0.024011| 0.0247890| 0.037248|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 2.162586| 2.130993| 2.053956| 2.150420| 2.114974| 1.605243|
|3  |rowDiffs(X[cols, rows]) | 3.818276| 3.688793| 3.473194| 3.738866| 3.651617| 1.506857|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|      uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-------:|------:|
|2  |rowDiffs_X_S | 5.800| 6.2370| 7.01651| 6.4220|  6.7885| 24.719|
|1  |colDiffs_X_S | 5.875| 6.3185| 8.47356| 7.1915| 10.7170| 20.612|


|   |expr         |      min|       lq|    mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs_X_S | 1.012931| 1.013067| 1.20766| 1.119822| 1.578699| 0.8338525|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578381 84.3    2637877 140.9  2637877 140.9
Vcells 2660706 20.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578375 84.3    2637877 140.9  2637877 140.9
Vcells 2670789 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.005313| 0.0057570| 0.0064617| 0.0059885| 0.0064440| 0.018610|
|2  |colDiffs(X, rows, cols) | 0.011807| 0.0124650| 0.0135522| 0.0128100| 0.0133545| 0.057441|
|3  |colDiffs(X[rows, cols]) | 0.021756| 0.0228435| 0.0240570| 0.0234760| 0.0243770| 0.036184|


|   |expr                    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 2.222285| 2.165190| 2.097308| 2.13910| 2.072393| 3.086566|
|3  |colDiffs(X[rows, cols]) | 4.094862| 3.967952| 3.723005| 3.92018| 3.782899| 1.944331|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.004789| 0.0055745| 0.0062831| 0.0057795| 0.0062360| 0.018666|
|2  |rowDiffs(X, cols, rows) | 0.009886| 0.0107050| 0.0114642| 0.0110985| 0.0115055| 0.028807|
|3  |rowDiffs(X[cols, rows]) | 0.021178| 0.0226680| 0.0239163| 0.0235315| 0.0241880| 0.037542|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 2.064314| 1.920352| 1.824602| 1.920322| 1.845013| 1.543287|
|3  |rowDiffs(X[cols, rows]) | 4.422218| 4.066374| 3.806437| 4.071546| 3.878768| 2.011250|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|    uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowDiffs_X_S | 4.789| 5.5745| 6.28313| 5.7795| 6.236| 18.666|
|1  |colDiffs_X_S | 5.313| 5.7570| 6.46173| 5.9885| 6.444| 18.610|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colDiffs_X_S | 1.109417| 1.032738| 1.028425| 1.036162| 1.033355| 0.9969999|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578490 84.4    2637877 140.9  2637877 140.9
Vcells 2706069 20.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578484 84.4    2637877 140.9  2637877 140.9
Vcells 2806152 21.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.041769| 0.0456310| 0.0726711| 0.0491435| 0.0561795| 1.962278|
|2  |colDiffs(X, rows, cols) | 0.092449| 0.0961105| 0.1614084| 0.0968495| 0.1014220| 2.081203|
|3  |colDiffs(X[rows, cols]) | 0.209117| 0.2206625| 0.2534439| 0.2263350| 0.2328000| 2.357640|


|   |expr                    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |colDiffs(X, rows, cols) | 2.213340| 2.106254| 2.221080| 1.970749| 1.80532| 1.060606|
|3  |colDiffs(X[rows, cols]) | 5.006512| 4.835802| 3.487545| 4.605594| 4.14386| 1.201481|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.040026| 0.0439375| 0.0680892| 0.0460605| 0.0534850| 1.940733|
|2  |rowDiffs(X, cols, rows) | 0.089811| 0.0928710| 0.1385322| 0.0933915| 0.0964270| 2.349641|
|3  |rowDiffs(X[cols, rows]) | 0.223334| 0.2327790| 0.3012023| 0.2394995| 0.2464035| 2.272813|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 2.243816| 2.113707| 2.034571| 2.027583| 1.802879| 1.210698|
|3  |rowDiffs(X[cols, rows]) | 5.579723| 5.297957| 4.423646| 5.199672| 4.606965| 1.171111|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|      max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowDiffs_X_S | 40.026| 43.9375| 68.08915| 46.0605| 53.4850| 1940.733|
|1  |colDiffs_X_S | 41.769| 45.6310| 72.67113| 49.1435| 56.1795| 1962.278|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.043547| 1.038543| 1.067294| 1.066934| 1.050379| 1.011102|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578597 84.4    2637877 140.9  2637877 140.9
Vcells 2706140 20.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1578591 84.4    2637877 140.9  2637877 140.9
Vcells 2806223 21.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.042291| 0.0446765| 0.0674146| 0.0468035| 0.0510855| 1.932713|
|2  |colDiffs(X, rows, cols) | 0.090825| 0.0924345| 0.1560810| 0.0949320| 0.0976350| 2.061598|
|3  |colDiffs(X[rows, cols]) | 0.231514| 0.2405595| 0.2844684| 0.2438995| 0.2485260| 2.190611|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 2.147620| 2.068974| 2.315241| 2.028310| 1.911208| 1.066686|
|3  |colDiffs(X[rows, cols]) | 5.474309| 5.384475| 4.219687| 5.211138| 4.864903| 1.133438|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.041045| 0.0461865| 0.0566581| 0.0509240| 0.0587565| 0.235944|
|2  |rowDiffs(X, cols, rows) | 0.099141| 0.1000150| 0.1144488| 0.1006465| 0.1058445| 0.524018|
|3  |rowDiffs(X[cols, rows]) | 0.231410| 0.2379425| 0.3731246| 0.2421440| 0.2545895| 2.407318|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X, cols, rows) | 2.415422| 2.165460| 2.019991| 1.976406| 1.801409|  2.220942|
|3  |rowDiffs(X[cols, rows]) | 5.637958| 5.151776| 6.585551| 4.755007| 4.332959| 10.202921|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|      max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|--------:|
|1  |colDiffs_X_S | 42.291| 44.6765| 67.41456| 46.8035| 51.0855| 1932.713|
|2  |rowDiffs_X_S | 41.045| 46.1865| 56.65806| 50.9240| 58.7565|  235.944|


|   |expr         |       min|       lq|      mean|   median|      uq|       max|
|:--|:------------|---------:|--------:|---------:|--------:|-------:|---------:|
|1  |colDiffs_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |rowDiffs_X_S | 0.9705375| 1.033799| 0.8404425| 1.088038| 1.15016| 0.1220792|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x100,benchmark.png)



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
Total processing time was 13.45 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowDiffs_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:08:52 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



