





[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks on subsetted computation

This report benchmark the performance of colMedians() and rowMedians() on subsetted computation.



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
Ncells 1599863 85.5    2637877 140.9  2637877 140.9
Vcells 3077424 23.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599239 85.5    2637877 140.9  2637877 140.9
Vcells 3076542 23.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.001500| 0.0016490| 0.0018911| 0.0017195| 0.0018535| 0.013867|
|2  |colMedians(X, rows, cols) | 0.001789| 0.0019195| 0.0020504| 0.0020010| 0.0021120| 0.003999|
|3  |colMedians(X[rows, cols]) | 0.002346| 0.0025030| 0.0026874| 0.0026215| 0.0027380| 0.006590|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X, rows, cols) | 1.192667| 1.164039| 1.084221| 1.163710| 1.139466| 0.2883825|
|3  |colMedians(X[rows, cols]) | 1.564000| 1.517890| 1.421106| 1.524571| 1.477205| 0.4752290|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.001523| 0.0016695| 0.0019268| 0.0017500| 0.0018870| 0.011942|
|2  |rowMedians(X, cols, rows) | 0.001825| 0.0019340| 0.0021129| 0.0020345| 0.0021420| 0.005511|
|3  |rowMedians(X[cols, rows]) | 0.002390| 0.0025315| 0.0027754| 0.0026220| 0.0028145| 0.006437|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X, cols, rows) | 1.198293| 1.158431| 1.096612| 1.162571| 1.135135| 0.4614805|
|3  |rowMedians(X[cols, rows]) | 1.569271| 1.516322| 1.440421| 1.498286| 1.491521| 0.5390219|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+10x10 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x10,benchmark.png)
![](figures/rowMedians_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colMedians_X_S | 1.500| 1.6490| 1.89109| 1.7195| 1.8535| 13.867|
|2  |rowMedians_X_S | 1.523| 1.6695| 1.92677| 1.7500| 1.8870| 11.942|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians_X_S | 1.015333| 1.012432| 1.018867| 1.017738| 1.018074| 0.8611812|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1597787 85.4    2637877 140.9  2637877 140.9
Vcells 2745323 21.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1597781 85.4    2637877 140.9  2637877 140.9
Vcells 2750406 21.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.069981| 0.0721935| 0.0745313| 0.0738665| 0.0752310| 0.100158|
|2  |colMedians(X, rows, cols) | 0.072677| 0.0750980| 0.0767303| 0.0764570| 0.0778110| 0.091687|
|3  |colMedians(X[rows, cols]) | 0.086056| 0.0898900| 0.0917485| 0.0911400| 0.0935295| 0.108846|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X, rows, cols) | 1.038525| 1.040232| 1.029505| 1.035070| 1.034294| 0.9154236|
|3  |colMedians(X[rows, cols]) | 1.229705| 1.245126| 1.231006| 1.233847| 1.243231| 1.0867429|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.070324| 0.0724230| 0.0753217| 0.0741895| 0.0755670| 0.101110|
|2  |rowMedians(X, cols, rows) | 0.072176| 0.0747055| 0.0780744| 0.0767955| 0.0791130| 0.108602|
|3  |rowMedians(X[cols, rows]) | 0.086830| 0.0880680| 0.0913029| 0.0905060| 0.0924325| 0.131194|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.026335| 1.031516| 1.036546| 1.035126| 1.046925| 1.074097|
|3  |rowMedians(X[cols, rows]) | 1.234714| 1.216023| 1.212172| 1.219930| 1.223186| 1.297537|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+100x100 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x100,benchmark.png)
![](figures/rowMedians_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|-------:|
|1  |colMedians_X_S | 69.981| 72.1935| 74.53129| 73.8665| 75.231| 100.158|
|2  |rowMedians_X_S | 70.324| 72.4230| 75.32172| 74.1895| 75.567| 101.110|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.004901| 1.003179| 1.010605| 1.004373| 1.004466| 1.009505|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599182 85.5    2637877 140.9  2637877 140.9
Vcells 2749754 21.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599176 85.5    2637877 140.9  2637877 140.9
Vcells 2754837 21.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S            | 0.065090| 0.0665345| 0.0690128| 0.0683830| 0.070080| 0.085253|
|2  |colMedians(X, rows, cols) | 0.067604| 0.0693530| 0.0724440| 0.0718475| 0.074085| 0.102667|
|3  |colMedians(X[rows, cols]) | 0.080625| 0.0837505| 0.0863820| 0.0855725| 0.086905| 0.142268|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.038623| 1.042361| 1.049718| 1.050663| 1.057149| 1.204263|
|3  |colMedians(X[rows, cols]) | 1.238670| 1.258753| 1.251680| 1.251371| 1.240083| 1.668774|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.065440| 0.0686355| 0.0708192| 0.0694290| 0.0706015| 0.101191|
|2  |rowMedians(X, cols, rows) | 0.068463| 0.0723280| 0.0753661| 0.0738555| 0.0758885| 0.106500|
|3  |rowMedians(X[cols, rows]) | 0.081327| 0.0845165| 0.0874035| 0.0857020| 0.0885660| 0.129053|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.046195| 1.053799| 1.064204| 1.063756| 1.074885| 1.052465|
|3  |rowMedians(X[cols, rows]) | 1.242772| 1.231382| 1.234178| 1.234383| 1.254449| 1.275341|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+1000x10 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x10,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|      lq|     mean| median|      uq|     max|
|:--|:--------------|-----:|-------:|--------:|------:|-------:|-------:|
|1  |colMedians_X_S | 65.09| 66.5345| 69.01282| 68.383| 70.0800|  85.253|
|2  |rowMedians_X_S | 65.44| 68.6355| 70.81920| 69.429| 70.6015| 101.191|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.005377| 1.031578| 1.026175| 1.015296| 1.007442| 1.186949|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599293 85.5    2637877 140.9  2637877 140.9
Vcells 2750574 21.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599287 85.5    2637877 140.9  2637877 140.9
Vcells 2755657 21.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.051433| 0.0547745| 0.0567202| 0.0566790| 0.0584940| 0.068650|
|2  |colMedians(X, rows, cols) | 0.057675| 0.0620100| 0.0640718| 0.0634120| 0.0651335| 0.100562|
|3  |colMedians(X[rows, cols]) | 0.065979| 0.0699205| 0.0723560| 0.0717785| 0.0742920| 0.090723|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.121362| 1.132096| 1.129612| 1.118792| 1.113507| 1.464851|
|3  |colMedians(X[rows, cols]) | 1.282814| 1.276515| 1.275664| 1.266404| 1.270079| 1.321530|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.050981| 0.054103| 0.0560516| 0.055566| 0.0576545| 0.064618|
|2  |rowMedians(X, cols, rows) | 0.057318| 0.060829| 0.0626912| 0.062247| 0.0642710| 0.091054|
|3  |rowMedians(X[cols, rows]) | 0.066580| 0.070637| 0.0732376| 0.072763| 0.0747575| 0.091892|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.124301| 1.124318| 1.118455| 1.120235| 1.114761| 1.409112|
|3  |rowMedians(X[cols, rows]) | 1.305977| 1.305602| 1.306612| 1.309488| 1.296646| 1.422081|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+10x1000 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,10x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowMedians_X_S | 50.981| 54.1030| 56.05158| 55.566| 57.6545| 64.618|
|1  |colMedians_X_S | 51.433| 54.7745| 56.72023| 56.679| 58.4940| 68.650|


|   |expr           |      min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colMedians_X_S | 1.008866| 1.012412| 1.011929| 1.02003| 1.014561| 1.062398|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599402 85.5    2637877 140.9  2637877 140.9
Vcells 2773186 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599396 85.5    2637877 140.9  2637877 140.9
Vcells 2823269 21.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colMedians_X_S            | 0.652627| 0.654740| 0.6870749| 0.6574310| 0.703519| 0.871196|
|2  |colMedians(X, rows, cols) | 0.671735| 0.674934| 0.7193413| 0.6920050| 0.728361| 1.004901|
|3  |colMedians(X[rows, cols]) | 0.792767| 0.800679| 0.8546104| 0.8233475| 0.872756| 1.253552|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.029279| 1.030843| 1.046962| 1.052590| 1.035311| 1.153473|
|3  |colMedians(X[rows, cols]) | 1.214732| 1.222896| 1.243839| 1.252371| 1.240558| 1.438886|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.652723| 0.6558165| 0.6986341| 0.6618845| 0.7085305| 0.999673|
|2  |rowMedians(X, cols, rows) | 0.672024| 0.6817395| 0.7257256| 0.7045375| 0.7446230| 0.896166|
|3  |rowMedians(X[cols, rows]) | 0.773139| 0.7769675| 0.8422871| 0.7926155| 0.9104010| 1.174031|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians(X, cols, rows) | 1.029570| 1.039528| 1.038778| 1.064442| 1.050940| 0.8964591|
|3  |rowMedians(X[cols, rows]) | 1.184483| 1.184733| 1.205620| 1.197513| 1.284914| 1.1744150|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+100x1000 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,100x1000,benchmark.png)
![](figures/rowMedians_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians_X_S | 652.627| 654.7400| 687.0749| 657.4310| 703.5190| 871.196|
|2  |rowMedians_X_S | 652.723| 655.8165| 698.6341| 661.8845| 708.5305| 999.673|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.000147| 1.001644| 1.016824| 1.006774| 1.007124| 1.147472|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599509 85.5    2637877 140.9  2637877 140.9
Vcells 2773904 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599503 85.5    2637877 140.9  2637877 140.9
Vcells 2823987 21.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMedians(X, rows, cols) | 0.563182| 0.5703215| 0.6006417| 0.5727025| 0.6102250| 0.789632|
|1  |colMedians_X_S            | 0.552285| 0.5553185| 0.5965969| 0.5738210| 0.6225145| 0.747399|
|3  |colMedians(X[rows, cols]) | 0.680582| 0.6845995| 0.7382713| 0.6957035| 0.8024445| 1.098765|


|   |expr                      |      min|        lq|      mean|   median|       uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |colMedians(X, rows, cols) | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S            | 0.980651| 0.9736938| 0.9932658| 1.001953| 1.020139| 0.9465156|
|3  |colMedians(X[rows, cols]) | 1.208458| 1.2003747| 1.2291375| 1.214773| 1.314998| 1.3914900|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.555425| 0.5644625| 0.6093823| 0.5984010| 0.6384540| 0.792211|
|2  |rowMedians(X, cols, rows) | 0.577315| 0.5849835| 0.6293083| 0.6038075| 0.6518575| 0.906307|
|3  |rowMedians(X[cols, rows]) | 0.691991| 0.7026375| 0.7694489| 0.7418640| 0.7925035| 1.577834|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.039411| 1.036355| 1.032699| 1.009035| 1.020994| 1.144022|
|3  |rowMedians(X[cols, rows]) | 1.245877| 1.244790| 1.262670| 1.239744| 1.241285| 1.991684|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on integer+1000x100 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,integer,1000x100,benchmark.png)
![](figures/rowMedians_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|  median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMedians_X_S | 552.285| 555.3185| 596.5969| 573.821| 622.5145| 747.399|
|2  |rowMedians_X_S | 555.425| 564.4625| 609.3823| 598.401| 638.4540| 792.211|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 1.005686| 1.016466| 1.02143| 1.042836| 1.025605| 1.059957|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,integer,1000x100,benchmark.png)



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
Ncells 1599626 85.5    2637877 140.9  2637877 140.9
Vcells 2864956 21.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599611 85.5    2637877 140.9  2637877 140.9
Vcells 2865124 21.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.001746| 0.0018310| 0.0020474| 0.0018990| 0.0019710| 0.013459|
|2  |colMedians(X, rows, cols) | 0.001992| 0.0021550| 0.0022798| 0.0022340| 0.0023290| 0.004092|
|3  |colMedians(X[rows, cols]) | 0.002597| 0.0027445| 0.0029084| 0.0028275| 0.0029585| 0.006098|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colMedians(X, rows, cols) | 1.140894| 1.176953| 1.113545| 1.176409| 1.181634| 0.3040345|
|3  |colMedians(X[rows, cols]) | 1.487400| 1.498908| 1.420572| 1.488941| 1.501015| 0.4530797|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.001700| 0.0018240| 0.0020627| 0.0019150| 0.0020100| 0.014596|
|2  |rowMedians(X, cols, rows) | 0.001991| 0.0021005| 0.0022094| 0.0021705| 0.0022425| 0.004139|
|3  |rowMedians(X[cols, rows]) | 0.002576| 0.0027155| 0.0029384| 0.0028315| 0.0030305| 0.007680|


|   |expr                      |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowMedians(X, cols, rows) | 1.171177| 1.151590| 1.071131| 1.13342| 1.115672| 0.2835708|
|3  |rowMedians(X[cols, rows]) | 1.515294| 1.488761| 1.424554| 1.47859| 1.507711| 0.5261716|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+10x10 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x10,benchmark.png)
![](figures/rowMedians_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|    mean| median|    uq|    max|
|:--|:--------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colMedians_X_S | 1.746| 1.831| 2.04738|  1.899| 1.971| 13.459|
|2  |rowMedians_X_S | 1.700| 1.824| 2.06266|  1.915| 2.010| 14.596|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 0.9736541| 0.996177| 1.007463| 1.008425| 1.019787| 1.084479|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599725 85.5    2637877 140.9  2637877 140.9
Vcells 2870856 22.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599719 85.5    2637877 140.9  2637877 140.9
Vcells 2880939 22.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.116414| 0.1211825| 0.1242775| 0.1221875| 0.1264310| 0.148039|
|2  |colMedians(X, rows, cols) | 0.118859| 0.1232165| 0.1264982| 0.1242225| 0.1282460| 0.179126|
|3  |colMedians(X[rows, cols]) | 0.132140| 0.1369885| 0.1417332| 0.1416560| 0.1448785| 0.169937|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.021003| 1.016785| 1.017869| 1.016655| 1.014356| 1.209992|
|3  |colMedians(X[rows, cols]) | 1.135087| 1.130431| 1.140457| 1.159333| 1.145910| 1.147920|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowMedians(X, cols, rows) | 0.111094| 0.1191155| 0.1214443| 0.1198065| 0.1240180| 0.156427|
|1  |rowMedians_X_S            | 0.109305| 0.1182780| 0.1218878| 0.1212565| 0.1252345| 0.147000|
|3  |rowMedians(X[cols, rows]) | 0.122764| 0.1326340| 0.1367699| 0.1369330| 0.1411060| 0.153632|


|   |expr                      |       min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMedians(X, cols, rows) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMedians_X_S            | 0.9838965| 0.992969| 1.003653| 1.012103| 1.009809| 0.9397355|
|3  |rowMedians(X[cols, rows]) | 1.1050462| 1.113491| 1.126195| 1.142951| 1.137787| 0.9821322|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+100x100 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x100,benchmark.png)
![](figures/rowMedians_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMedians_X_S | 109.305| 118.2780| 121.8879| 121.2565| 125.2345| 147.000|
|1  |colMedians_X_S | 116.414| 121.1825| 124.2775| 122.1875| 126.4310| 148.039|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 1.065038| 1.024557| 1.019605| 1.007678| 1.009554| 1.007068|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599830 85.5    2637877 140.9  2637877 140.9
Vcells 2872211 22.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599824 85.5    2637877 140.9  2637877 140.9
Vcells 2882294 22.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.108150| 0.1159065| 0.1183890| 0.1168005| 0.1203665| 0.134548|
|2  |colMedians(X, rows, cols) | 0.110806| 0.1187825| 0.1220571| 0.1194525| 0.1237170| 0.151298|
|3  |colMedians(X[rows, cols]) | 0.126987| 0.1321950| 0.1362332| 0.1350465| 0.1380615| 0.175147|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.024558| 1.024813| 1.030984| 1.022705| 1.027836| 1.124491|
|3  |colMedians(X[rows, cols]) | 1.174175| 1.140531| 1.150726| 1.156215| 1.147009| 1.301744|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.106047| 0.1167455| 0.1187035| 0.1173205| 0.1212420| 0.153648|
|2  |rowMedians(X, cols, rows) | 0.107981| 0.1201855| 0.1225382| 0.1209865| 0.1246215| 0.155367|
|3  |rowMedians(X[cols, rows]) | 0.120728| 0.1328595| 0.1356669| 0.1346765| 0.1383755| 0.155873|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.018237| 1.029466| 1.032305| 1.031248| 1.027874| 1.011188|
|3  |rowMedians(X[cols, rows]) | 1.138439| 1.138027| 1.142906| 1.147937| 1.141317| 1.014481|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+1000x10 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x10,benchmark.png)
![](figures/rowMedians_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians_X_S | 108.150| 115.9065| 118.3890| 116.8005| 120.3665| 134.548|
|2  |rowMedians_X_S | 106.047| 116.7455| 118.7035| 117.3205| 121.2420| 153.648|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians_X_S | 0.9805548| 1.007239| 1.002657| 1.004452| 1.007274| 1.141957|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599941 85.5    2637877 140.9  2637877 140.9
Vcells 2872286 22.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1599935 85.5    2637877 140.9  2637877 140.9
Vcells 2882369 22.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians_X_S            | 0.087000| 0.0892780| 0.0916739| 0.0906855| 0.0933155| 0.112300|
|2  |colMedians(X, rows, cols) | 0.093003| 0.0953735| 0.0989025| 0.0976380| 0.1008520| 0.139927|
|3  |colMedians(X[rows, cols]) | 0.103315| 0.1054235| 0.1087943| 0.1080610| 0.1115960| 0.122393|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.069000| 1.068275| 1.078851| 1.076666| 1.080764| 1.246011|
|3  |colMedians(X[rows, cols]) | 1.187529| 1.180845| 1.186753| 1.191602| 1.195900| 1.089875|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMedians_X_S            | 0.087339| 0.0886390| 0.0906881| 0.0903750| 0.092263| 0.099640|
|2  |rowMedians(X, cols, rows) | 0.091445| 0.0936470| 0.0965152| 0.0957285| 0.097465| 0.138633|
|3  |rowMedians(X[cols, rows]) | 0.103013| 0.1053335| 0.1082942| 0.1073380| 0.110072| 0.138583|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.047012| 1.056499| 1.064254| 1.059236| 1.056382| 1.391339|
|3  |rowMedians(X[cols, rows]) | 1.179462| 1.188343| 1.194138| 1.187696| 1.193024| 1.390837|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+10x1000 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,10x1000,benchmark.png)
![](figures/rowMedians_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowMedians_X_S | 87.339| 88.639| 90.68813| 90.3750| 92.2630|  99.64|
|1  |colMedians_X_S | 87.000| 89.278| 91.67388| 90.6855| 93.3155| 112.30|


|   |expr           |       min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 1.0000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colMedians_X_S | 0.9961186| 1.007209| 1.01087| 1.003436| 1.011408| 1.127057|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600050 85.5    2637877 140.9  2637877 140.9
Vcells 2917709 22.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600044 85.5    2637877 140.9  2637877 140.9
Vcells 3017792 23.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|     mean|    median|       uq|      max|
|:--|:-------------------------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |colMedians_X_S            | 0.937569| 0.9426210| 0.990117| 0.9770335| 1.009502| 1.239521|
|2  |colMedians(X, rows, cols) | 0.960854| 0.9641355| 1.029248| 0.9989345| 1.057925| 1.417888|
|3  |colMedians(X[rows, cols]) | 1.088388| 1.0952645| 1.189793| 1.1464855| 1.203990| 3.126665|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colMedians(X, rows, cols) | 1.024836| 1.022824| 1.039521| 1.022416| 1.047967| 1.143900|
|3  |colMedians(X[rows, cols]) | 1.160862| 1.161935| 1.201669| 1.173435| 1.192657| 2.522478|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 0.938891| 0.9420320| 1.006356| 0.974633| 1.023252| 1.403644|
|2  |rowMedians(X, cols, rows) | 0.972311| 0.9757915| 1.044508| 0.992201| 1.062324| 1.613228|
|3  |rowMedians(X[cols, rows]) | 1.088921| 1.1081705| 1.194130| 1.131579| 1.181384| 3.252404|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.035595| 1.035837| 1.037911| 1.018025| 1.038184| 1.149314|
|3  |rowMedians(X[cols, rows]) | 1.159795| 1.176362| 1.186588| 1.161031| 1.154538| 2.317115|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+100x1000 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,100x1000,benchmark.png)
![](figures/rowMedians_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|      lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 938.891| 942.032| 1006.356| 974.6330| 1023.253| 1403.644|
|1  |colMedians_X_S | 937.569| 942.621|  990.117| 977.0335| 1009.503| 1239.521|


|   |expr           |      min|       lq|      mean|   median|        uq|       max|
|:--|:--------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMedians_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMedians_X_S | 0.998592| 1.000625| 0.9838632| 1.002463| 0.9865625| 0.8830736|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600157 85.5    2637877 140.9  2637877 140.9
Vcells 2917780 22.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMedians_X_S = colMedians(X_S, na.rm = FALSE), `colMedians(X, rows, cols)` = colMedians(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colMedians(X[rows, cols])` = colMedians(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600151 85.5    2637877 140.9  2637877 140.9
Vcells 3017863 23.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMedians_X_S = rowMedians(X_S, na.rm = FALSE), `rowMedians(X, cols, rows)` = rowMedians(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowMedians(X[cols, rows])` = rowMedians(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |colMedians(X, rows, cols) | 0.889778| 0.9005235| 0.9522307| 0.9243805| 0.9601805| 1.300114|
|1  |colMedians_X_S            | 0.870719| 0.8991715| 0.9476411| 0.9290415| 0.9721110| 1.194394|
|3  |colMedians(X[rows, cols]) | 1.022128| 1.0571860| 1.1381143| 1.0777805| 1.1317730| 3.049502|


|   |expr                      |       min|        lq|      mean|   median|       uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|2  |colMedians(X, rows, cols) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMedians_X_S            | 0.9785801| 0.9984987| 0.9951801| 1.005042| 1.012425| 0.9186841|
|3  |colMedians(X[rows, cols]) | 1.1487450| 1.1739683| 1.1952086| 1.165949| 1.178709| 2.3455651|
_Table: Benchmarking of rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians_X_S            | 0.885945| 0.9181075| 0.9632904| 0.9268215| 0.9795835| 1.357423|
|2  |rowMedians(X, cols, rows) | 0.910078| 0.9433345| 0.9982891| 0.9591105| 1.0060360| 1.492852|
|3  |rowMedians(X[cols, rows]) | 1.027723| 1.0593820| 1.1382380| 1.0853710| 1.1528540| 3.061898|


|   |expr                      |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians(X, cols, rows) | 1.02724| 1.027477| 1.036332| 1.034838| 1.027004| 1.099769|
|3  |rowMedians(X[cols, rows]) | 1.16003| 1.153876| 1.181615| 1.171068| 1.176882| 2.255670|
_Figure: Benchmarking of colMedians_X_S(), colMedians(X, rows, cols)() and colMedians(X[rows, cols])() on double+1000x100 data  as well as rowMedians_X_S(), rowMedians(X, cols, rows)() and rowMedians(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians_X_S,double,1000x100,benchmark.png)
![](figures/rowMedians_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMedians_X_S | 885.945| 918.1075| 963.2904| 926.8215| 979.5835| 1357.423|
|1  |colMedians_X_S | 870.719| 899.1715| 947.6411| 929.0415| 972.1110| 1194.394|


|   |expr           |       min|       lq|      mean|   median|        uq|       max|
|:--|:--------------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMedians_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMedians_X_S | 0.9828138| 0.979375| 0.9837543| 1.002395| 0.9923718| 0.8798982|
_Figure: Benchmarking of colMedians_X_S() and rowMedians_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_X_S_vs_rowMedians_X_S,double,1000x100,benchmark.png)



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
Total processing time was 15.4 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowMedians_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:12:28 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



