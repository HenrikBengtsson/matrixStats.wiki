





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks  on subsetted computation

This report benchmark the performance of colAnyMissings() and rowAnyMissings() on subsetted computation.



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544410 82.5    2637877 140.9  2637877 140.9
Vcells 2553321 19.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544052 82.5    2637877 140.9  2637877 140.9
Vcells 2553041 19.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.002481| 0.0026065| 0.0035599| 0.0027515| 0.0028850| 0.076956|
|2  |colAnyMissings(X, rows, cols) | 0.002760| 0.0029000| 0.0031056| 0.0030470| 0.0032290| 0.004693|
|3  |colAnyMissings(X[rows, cols]) | 0.003378| 0.0036125| 0.0039427| 0.0037345| 0.0038775| 0.017077|


|   |expr                          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X, rows, cols) | 1.112455| 1.112603| 0.8723784| 1.107396| 1.119237| 0.0609829|
|3  |colAnyMissings(X[rows, cols]) | 1.361548| 1.385958| 1.1075423| 1.357260| 1.344021| 0.2219060|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.002591| 0.0027215| 0.0036904| 0.0028575| 0.0030175| 0.079281|
|2  |rowAnyMissings(X, cols, rows) | 0.002891| 0.0030360| 0.0033317| 0.0031150| 0.0033400| 0.008543|
|3  |rowAnyMissings(X[cols, rows]) | 0.003539| 0.0036990| 0.0039913| 0.0038525| 0.0040400| 0.008523|


|   |expr                          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X, cols, rows) | 1.115785| 1.115561| 0.9028075| 1.090114| 1.106877| 0.1077560|
|3  |rowAnyMissings(X[cols, rows]) | 1.365882| 1.359177| 1.0815357| 1.348207| 1.338857| 0.1075037|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|     uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings_X_S | 2.481| 2.6065| 3.55990| 2.7515| 2.8850| 76.956|
|2  |rowAnyMissings_X_S | 2.591| 2.7215| 3.69041| 2.8575| 3.0175| 79.281|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.044337| 1.044121| 1.036661| 1.038524| 1.045927| 1.030212|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542557 82.4    2637877 140.9  2637877 140.9
Vcells 2221204 17.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542551 82.4    2637877 140.9  2637877 140.9
Vcells 2226287 17.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.004951| 0.0053360| 0.0057299| 0.0055650| 0.0058025| 0.020453|
|2  |colAnyMissings(X, rows, cols) | 0.007895| 0.0082540| 0.0086228| 0.0084975| 0.0088120| 0.015096|
|3  |colAnyMissings(X[rows, cols]) | 0.020717| 0.0213255| 0.0222329| 0.0219035| 0.0226180| 0.035528|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X, rows, cols) | 1.594627| 1.546852| 1.504867| 1.526954| 1.518656| 0.7380824|
|3  |colAnyMissings(X[rows, cols]) | 4.184407| 3.996533| 3.880142| 3.935939| 3.897975| 1.7370557|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.006478| 0.006806| 0.0071188| 0.0069705| 0.0071645| 0.016852|
|2  |rowAnyMissings(X, cols, rows) | 0.008955| 0.009348| 0.0098026| 0.0095355| 0.0098300| 0.029904|
|3  |rowAnyMissings(X[cols, rows]) | 0.021802| 0.022169| 0.0229448| 0.0224550| 0.0232740| 0.036454|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.382371| 1.373494| 1.376995| 1.367979| 1.372043| 1.774507|
|3  |rowAnyMissings(X[cols, rows]) | 3.365545| 3.257273| 3.223123| 3.221433| 3.248517| 2.163185|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|    mean| median|     uq|    max|
|:--|:------------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colAnyMissings_X_S | 4.951| 5.336| 5.72993| 5.5650| 5.8025| 20.453|
|2  |rowAnyMissings_X_S | 6.478| 6.806| 7.11882| 6.9705| 7.1645| 16.852|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings_X_S | 1.308423| 1.275487| 1.242392| 1.252561| 1.234726| 0.8239378|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1543953 82.5    2637877 140.9  2637877 140.9
Vcells 2225648 17.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1543947 82.5    2637877 140.9  2637877 140.9
Vcells 2230731 17.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 0.004320| 0.0045730| 0.0049516| 0.0046920| 0.004835| 0.017576|
|2  |colAnyMissings(X, rows, cols) | 0.007719| 0.0080290| 0.0084302| 0.0082540| 0.008460| 0.021414|
|3  |colAnyMissings(X[rows, cols]) | 0.020364| 0.0209885| 0.0218887| 0.0215985| 0.022024| 0.041272|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.786806| 1.755740| 1.702518| 1.759165| 1.749742| 1.218366|
|3  |colAnyMissings(X[rows, cols]) | 4.713889| 4.589657| 4.420532| 4.603261| 4.555119| 2.348202|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.006985| 0.007265| 0.0074686| 0.0074180| 0.0075670| 0.010532|
|2  |rowAnyMissings(X, cols, rows) | 0.010600| 0.010924| 0.0116791| 0.0112585| 0.0115355| 0.043661|
|3  |rowAnyMissings(X[cols, rows]) | 0.022864| 0.023565| 0.0246125| 0.0244030| 0.0248485| 0.037143|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.517538| 1.503648| 1.563768| 1.517727| 1.524448| 4.145556|
|3  |rowAnyMissings(X[cols, rows]) | 3.273300| 3.243634| 3.295467| 3.289701| 3.283798| 3.526681|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 4.320| 4.573| 4.95159|  4.692| 4.835| 17.576|
|2  |rowAnyMissings_X_S | 6.985| 7.265| 7.46859|  7.418| 7.567| 10.532|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings_X_S | 1.616898| 1.588673| 1.508322| 1.580989| 1.565047| 0.5992262|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544064 82.5    2637877 140.9  2637877 140.9
Vcells 2226495 17.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544058 82.5    2637877 140.9  2637877 140.9
Vcells 2231578 17.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.006844| 0.0071980| 0.0074825| 0.0073780| 0.0076680| 0.009422|
|2  |colAnyMissings(X, rows, cols) | 0.011000| 0.0112895| 0.0119378| 0.0114855| 0.0117750| 0.031717|
|3  |colAnyMissings(X[rows, cols]) | 0.022271| 0.0228300| 0.0235655| 0.0233990| 0.0237235| 0.031341|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.607247| 1.568422| 1.595416| 1.556723| 1.535602| 3.366270|
|3  |colAnyMissings(X[rows, cols]) | 3.254091| 3.171714| 3.149397| 3.171456| 3.093831| 3.326364|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.007582| 0.007947| 0.0082129| 0.0081585| 0.0083765| 0.009700|
|2  |rowAnyMissings(X, cols, rows) | 0.010947| 0.011392| 0.0121427| 0.0116505| 0.0118980| 0.040467|
|3  |rowAnyMissings(X[cols, rows]) | 0.023761| 0.024943| 0.0257204| 0.0252510| 0.0261380| 0.039451|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.443814| 1.433497| 1.478489| 1.428020| 1.420402| 4.171856|
|3  |rowAnyMissings(X[cols, rows]) | 3.133870| 3.138669| 3.131705| 3.095054| 3.120396| 4.067113|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|    lq|    mean| median|     uq|   max|
|:--|:------------------|-----:|-----:|-------:|------:|------:|-----:|
|1  |colAnyMissings_X_S | 6.844| 7.198| 7.48253| 7.3780| 7.6680| 9.422|
|2  |rowAnyMissings_X_S | 7.582| 7.947| 8.21291| 8.1585| 8.3765| 9.700|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.107832| 1.104057| 1.097611| 1.105787| 1.092397| 1.029505|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544163 82.5    2637877 140.9  2637877 140.9
Vcells 2249099 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544166 82.5    2637877 140.9  2637877 140.9
Vcells 2299197 17.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.022693| 0.0237335| 0.0245185| 0.0241320| 0.0248175| 0.032432|
|2  |colAnyMissings(X, rows, cols) | 0.050590| 0.0529360| 0.0544752| 0.0536250| 0.0549075| 0.117505|
|3  |colAnyMissings(X[rows, cols]) | 0.183947| 0.2009585| 0.2120266| 0.2069365| 0.2271365| 0.286438|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 2.229322| 2.230434| 2.221795| 2.222153| 2.212451| 3.623119|
|3  |colAnyMissings(X[rows, cols]) | 8.105892| 8.467293| 8.647607| 8.575191| 9.152272| 8.831956|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.040420| 0.0423575| 0.0448892| 0.0436340| 0.0455995| 0.076520|
|2  |rowAnyMissings(X, cols, rows) | 0.064070| 0.0671295| 0.0698908| 0.0693600| 0.0723420| 0.082241|
|3  |rowAnyMissings(X[cols, rows]) | 0.184798| 0.1924450| 0.2052249| 0.1973795| 0.2087805| 0.363794|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.585106| 1.584831| 1.556965| 1.589586| 1.586465| 1.074765|
|3  |rowAnyMissings(X[cols, rows]) | 4.571945| 4.543351| 4.571815| 4.523525| 4.578570| 4.754234|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean| median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colAnyMissings_X_S | 22.693| 23.7335| 24.51853| 24.132| 24.8175| 32.432|
|2  |rowAnyMissings_X_S | 40.420| 42.3575| 44.88915| 43.634| 45.5995| 76.520|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.781166| 1.784714| 1.830825| 1.808139| 1.837393| 2.359398|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544280 82.5    2637877 140.9  2637877 140.9
Vcells 2249846 17.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544274 82.5    2637877 140.9  2637877 140.9
Vcells 2299929 17.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.021817| 0.0229665| 0.0249573| 0.0234855| 0.0253455| 0.044048|
|2  |colAnyMissings(X, rows, cols) | 0.048018| 0.0497345| 0.0522288| 0.0507255| 0.0513335| 0.120310|
|3  |colAnyMissings(X[rows, cols]) | 0.178794| 0.1841120| 0.1942646| 0.1898195| 0.1957735| 0.325123|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 2.200944| 2.165524| 2.092728| 2.159865| 2.025350| 2.731339|
|3  |colAnyMissings(X[rows, cols]) | 8.195169| 8.016546| 7.783884| 8.082413| 7.724192| 7.381107|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.038033| 0.0395940| 0.0413413| 0.040524| 0.0413760| 0.060262|
|2  |rowAnyMissings(X, cols, rows) | 0.064431| 0.0651440| 0.0678612| 0.067207| 0.0683835| 0.107979|
|3  |rowAnyMissings(X[cols, rows]) | 0.201660| 0.2049165| 0.2115688| 0.206879| 0.2125580| 0.284129|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.694082| 1.645300| 1.641487| 1.658449| 1.652734| 1.791826|
|3  |rowAnyMissings(X[cols, rows]) | 5.302238| 5.175443| 5.117612| 5.105098| 5.137229| 4.714895|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on integer+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|      uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings_X_S | 21.817| 22.9665| 24.95729| 23.4855| 25.3455| 44.048|
|2  |rowAnyMissings_X_S | 38.033| 39.5940| 41.34131| 40.5240| 41.3760| 60.262|


|   |expr               |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.743274| 1.723989| 1.656482| 1.72549| 1.632479| 1.368098|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544396 82.5    2637877 140.9  2637877 140.9
Vcells 2340913 17.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544381 82.5    2637877 140.9  2637877 140.9
Vcells 2341081 17.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.002445| 0.002562| 0.0028502| 0.0026610| 0.0027800| 0.017532|
|2  |colAnyMissings(X, rows, cols) | 0.002601| 0.002890| 0.0030496| 0.0029730| 0.0030585| 0.004970|
|3  |colAnyMissings(X[rows, cols]) | 0.003391| 0.003554| 0.0038403| 0.0036715| 0.0037705| 0.016633|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X, rows, cols) | 1.063804| 1.128025| 1.069961| 1.117249| 1.100180| 0.2834816|
|3  |colAnyMissings(X[rows, cols]) | 1.386912| 1.387198| 1.347390| 1.379744| 1.356295| 0.9487223|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 0.002601| 0.0029755| 0.0047139| 0.003778| 0.004732| 0.035066|
|2  |rowAnyMissings(X, cols, rows) | 0.002943| 0.0032670| 0.0049245| 0.004284| 0.005121| 0.020955|
|3  |rowAnyMissings(X[cols, rows]) | 0.003540| 0.0039485| 0.0066190| 0.005216| 0.006971| 0.028189|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X, cols, rows) | 1.131488| 1.097967| 1.044668| 1.133933| 1.082206| 0.5975874|
|3  |rowAnyMissings(X[cols, rows]) | 1.361015| 1.327004| 1.404140| 1.380625| 1.473162| 0.8038841|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+10x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 2.445| 2.5620| 2.85017|  2.661| 2.780| 17.532|
|2  |rowAnyMissings_X_S | 2.601| 2.9755| 4.71391|  3.778| 4.732| 35.066|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.063804| 1.161397| 1.653905| 1.419767| 1.702158| 2.000114|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544495 82.5    2637877 140.9  2637877 140.9
Vcells 2346827 18.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544489 82.5    2637877 140.9  2637877 140.9
Vcells 2356910 18.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.006657| 0.007202| 0.0076379| 0.0073885| 0.0075950| 0.022988|
|2  |colAnyMissings(X, rows, cols) | 0.009275| 0.009812| 0.0102771| 0.0101395| 0.0103700| 0.018742|
|3  |colAnyMissings(X[rows, cols]) | 0.022104| 0.023313| 0.0244213| 0.0237195| 0.0245335| 0.038206|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colAnyMissings(X, rows, cols) | 1.393270| 1.362399| 1.345547| 1.372335| 1.365372| 0.8152949|
|3  |colAnyMissings(X[rows, cols]) | 3.320415| 3.237017| 3.197391| 3.210327| 3.230217| 1.6619976|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.006671| 0.0069135| 0.0072858| 0.0070930| 0.0072705| 0.012206|
|2  |rowAnyMissings(X, cols, rows) | 0.010057| 0.0105170| 0.0110312| 0.0107235| 0.0109405| 0.035399|
|3  |rowAnyMissings(X[cols, rows]) | 0.022150| 0.0226995| 0.0231761| 0.0229535| 0.0232105| 0.027725|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.507570| 1.521227| 1.514063| 1.511843| 1.504780| 2.900131|
|3  |rowAnyMissings(X[cols, rows]) | 3.320342| 3.283359| 3.180976| 3.236078| 3.192421| 2.271424|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+100x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|     uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnyMissings_X_S | 6.671| 6.9135| 7.28584| 7.0930| 7.2705| 12.206|
|1  |colAnyMissings_X_S | 6.657| 7.2020| 7.63787| 7.3885| 7.5950| 22.988|


|   |expr               |       min|      lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings_X_S | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings_X_S | 0.9979014| 1.04173| 1.048317| 1.041661| 1.044632| 1.883336|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544601 82.5    2637877 140.9  2637877 140.9
Vcells 2348213 18.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544595 82.5    2637877 140.9  2637877 140.9
Vcells 2358296 18.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.006206| 0.0065615| 0.0067574| 0.0067090| 0.0068470| 0.008644|
|2  |colAnyMissings(X, rows, cols) | 0.009400| 0.0099745| 0.0103387| 0.0101965| 0.0103920| 0.022931|
|3  |colAnyMissings(X[rows, cols]) | 0.022772| 0.0239345| 0.0250510| 0.0242430| 0.0252825| 0.048601|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.514663| 1.520155| 1.529968| 1.519824| 1.517745| 2.652823|
|3  |colAnyMissings(X[rows, cols]) | 3.669352| 3.647718| 3.707172| 3.613504| 3.692493| 5.622513|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.006851| 0.0071600| 0.0079627| 0.0072985| 0.0074630| 0.055517|
|2  |rowAnyMissings(X, cols, rows) | 0.011194| 0.0118695| 0.0124968| 0.0122560| 0.0125675| 0.038829|
|3  |rowAnyMissings(X[cols, rows]) | 0.023189| 0.0243160| 0.0253294| 0.0247540| 0.0257100| 0.038192|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings(X, cols, rows) | 1.633922| 1.657751| 1.569421| 1.679249| 1.683974| 0.6994074|
|3  |rowAnyMissings(X[cols, rows]) | 3.384761| 3.396089| 3.180997| 3.391656| 3.444995| 0.6879334|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+1000x10 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x10,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colAnyMissings_X_S | 6.206| 6.5615| 6.75745| 6.7090| 6.847|  8.644|
|2  |rowAnyMissings_X_S | 6.851| 7.1600| 7.96271| 7.2985| 7.463| 55.517|


|   |expr               |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings_X_S | 1.103932| 1.091214| 1.17836| 1.087867| 1.089966| 6.422605|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544712 82.5    2637877 140.9  2637877 140.9
Vcells 2348288 18.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544706 82.5    2637877 140.9  2637877 140.9
Vcells 2358371 18.0    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.008902| 0.0092385| 0.0095650| 0.0094525| 0.0097090| 0.013747|
|2  |colAnyMissings(X, rows, cols) | 0.012834| 0.0133290| 0.0140097| 0.0135420| 0.0140735| 0.041460|
|3  |colAnyMissings(X[rows, cols]) | 0.025508| 0.0260940| 0.0273737| 0.0265920| 0.0279975| 0.041157|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.441698| 1.442767| 1.464686| 1.432637| 1.449531| 3.015931|
|3  |colAnyMissings(X[rows, cols]) | 2.865423| 2.824485| 2.861858| 2.813224| 2.883665| 2.993890|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.007737| 0.0081715| 0.0086590| 0.0084125| 0.0087570| 0.014236|
|2  |rowAnyMissings(X, cols, rows) | 0.011992| 0.0125645| 0.0134135| 0.0129595| 0.0134160| 0.046740|
|3  |rowAnyMissings(X[cols, rows]) | 0.024622| 0.0256460| 0.0270492| 0.0262890| 0.0274195| 0.045569|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.549955| 1.537600| 1.549080| 1.540505| 1.532031| 3.283226|
|3  |rowAnyMissings(X[cols, rows]) | 3.182370| 3.138469| 3.123819| 3.124993| 3.131152| 3.200969|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+10x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,10x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |   min|     lq|    mean| median|    uq|    max|
|:--|:------------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowAnyMissings_X_S | 7.737| 8.1715| 8.65903| 8.4125| 8.757| 14.236|
|1  |colAnyMissings_X_S | 8.902| 9.2385| 9.56501| 9.4525| 9.709| 13.747|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colAnyMissings_X_S | 1.150575| 1.130576| 1.104628| 1.123626| 1.108713| 0.9656505|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544820 82.6    2637877 140.9  2637877 140.9
Vcells 2393721 18.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544814 82.6    2637877 140.9  2637877 140.9
Vcells 2493804 19.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.040710| 0.0426730| 0.0446978| 0.0435515| 0.0452360| 0.063191|
|2  |colAnyMissings(X, rows, cols) | 0.069101| 0.0698450| 0.0729314| 0.0719990| 0.0726625| 0.162588|
|3  |colAnyMissings(X[rows, cols]) | 0.206200| 0.2140715| 0.2384292| 0.2175215| 0.2245165| 2.118049|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.697396| 1.636749| 1.631654| 1.653192| 1.606298|  2.572961|
|3  |colAnyMissings(X[rows, cols]) | 5.065095| 5.016556| 5.334245| 4.994581| 4.963226| 33.518207|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 0.039954| 0.0417055| 0.0454702| 0.043539| 0.046538| 0.076471|
|2  |rowAnyMissings(X, cols, rows) | 0.076043| 0.0779095| 0.0823757| 0.080312| 0.081360| 0.139180|
|3  |rowAnyMissings(X[cols, rows]) | 0.222329| 0.2292945| 0.2558565| 0.233280| 0.237574| 2.138433|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowAnyMissings(X, cols, rows) | 1.903264| 1.868087| 1.811641| 1.844599| 1.748249|  1.820036|
|3  |rowAnyMissings(X[cols, rows]) | 5.564624| 5.497944| 5.626904| 5.357955| 5.104946| 27.963973|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+100x1000 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,100x1000,benchmark.png)
![](figures/rowAnyMissings_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|     uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|------:|------:|
|2  |rowAnyMissings_X_S | 39.954| 41.7055| 45.47021| 43.5390| 46.538| 76.471|
|1  |colAnyMissings_X_S | 40.710| 42.6730| 44.69784| 43.5515| 45.236| 63.191|


|   |expr               |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowAnyMissings_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colAnyMissings_X_S | 1.018922| 1.023198| 0.9830137| 1.000287| 0.9720229| 0.8263394|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544928 82.6    2637877 140.9  2637877 140.9
Vcells 2393793 18.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings_X_S = colAnyMissings(X_S), `colAnyMissings(X, rows, cols)` = colAnyMissings(X, 
+     rows = rows, cols = cols), `colAnyMissings(X[rows, cols])` = colAnyMissings(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1544922 82.6    2637877 140.9  2637877 140.9
Vcells 2493876 19.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings_X_S = rowAnyMissings(X_S), `rowAnyMissings(X, cols, rows)` = rowAnyMissings(X, 
+     rows = cols, cols = rows), `rowAnyMissings(X[cols, rows])` = rowAnyMissings(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings_X_S            | 0.039350| 0.0403125| 0.0450765| 0.0414375| 0.0439810| 0.082813|
|2  |colAnyMissings(X, rows, cols) | 0.066722| 0.0672005| 0.0718014| 0.0677840| 0.0698785| 0.150156|
|3  |colAnyMissings(X[rows, cols]) | 0.220162| 0.2249560| 0.2679404| 0.2306450| 0.2404930| 2.285187|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colAnyMissings(X, rows, cols) | 1.695604| 1.666989| 1.592878| 1.635813| 1.588834|  1.813194|
|3  |colAnyMissings(X[rows, cols]) | 5.594968| 5.580304| 5.944124| 5.566094| 5.468111| 27.594544|
_Table: Benchmarking of rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings_X_S            | 0.039561| 0.0413110| 0.0443986| 0.0423180| 0.0446680| 0.077144|
|2  |rowAnyMissings(X, cols, rows) | 0.078360| 0.0792950| 0.0810612| 0.0800135| 0.0821125| 0.102789|
|3  |rowAnyMissings(X[cols, rows]) | 0.207190| 0.2174735| 0.2458763| 0.2242535| 0.2321265| 2.196563|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowAnyMissings(X, cols, rows) | 1.980739| 1.919464| 1.825758| 1.890767| 1.838285|  1.33243|
|3  |rowAnyMissings(X[cols, rows]) | 5.237229| 5.264300| 5.537923| 5.299246| 5.196707| 28.47354|
_Figure: Benchmarking of colAnyMissings_X_S(), colAnyMissings(X, rows, cols)() and colAnyMissings(X[rows, cols])() on double+1000x100 data  as well as rowAnyMissings_X_S(), rowAnyMissings(X, cols, rows)() and rowAnyMissings(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings_X_S,double,1000x100,benchmark.png)
![](figures/rowAnyMissings_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |    min|      lq|     mean|  median|     uq|    max|
|:--|:------------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings_X_S | 39.350| 40.3125| 45.07651| 41.4375| 43.981| 82.813|
|2  |rowAnyMissings_X_S | 39.561| 41.3110| 44.39865| 42.3180| 44.668| 77.144|


|   |expr               |      min|       lq|     mean|   median|      uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colAnyMissings_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAnyMissings_X_S | 1.005362| 1.024769| 0.984962| 1.021249| 1.01562| 0.9315446|
_Figure: Benchmarking of colAnyMissings_X_S() and rowAnyMissings_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_X_S_vs_rowAnyMissings_X_S,double,1000x100,benchmark.png)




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
Total processing time was 12.9 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowAnyMissings_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:05:30 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



