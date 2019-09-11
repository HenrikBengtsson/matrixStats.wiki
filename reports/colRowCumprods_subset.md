




[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks  on subsetted computation

This report benchmark the performance of colCumprods() and rowCumprods() on subsetted computation.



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells 3127740 167.1    4823098 257.6  4823098 257.6
Vcells 5835426  44.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126091 167.0    4823098 257.6  4823098 257.6
Vcells 5830767  44.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.000951| 0.0011405| 0.0018744| 0.0011990| 0.0012760| 0.066580|
|2  |colCumprods(X, rows, cols) | 0.001077| 0.0013125| 0.0014175| 0.0013715| 0.0014240| 0.002725|
|3  |colCumprods(X[rows, cols]) | 0.001620| 0.0018885| 0.0020140| 0.0019600| 0.0020345| 0.005665|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.132492| 1.150811| 0.756242| 1.143870| 1.115987| 0.0409282|
|3  |colCumprods(X[rows, cols]) | 1.703470| 1.655853| 1.074450| 1.634696| 1.594436| 0.0850856|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.000938| 0.0011895| 0.0012654| 0.0012375| 0.0012950| 0.002725|
|2  |rowCumprods(X, cols, rows) | 0.001170| 0.0013515| 0.0021987| 0.0014500| 0.0015425| 0.073770|
|3  |rowCumprods(X[cols, rows]) | 0.001525| 0.0018740| 0.0020016| 0.0019635| 0.0020680| 0.004114|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X, cols, rows) | 1.247335| 1.136192| 1.737550| 1.171717| 1.191120| 27.071560|
|3  |rowCumprods(X[cols, rows]) | 1.625800| 1.575452| 1.581767| 1.586667| 1.596911|  1.509725|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            | min|     lq|    mean| median|   uq|   max|
|:--|:---------------|---:|------:|-------:|------:|----:|-----:|
|1  |colCumprods_X_S | 951| 1140.5| 1874.40| 1199.0| 1276| 66580|
|2  |rowCumprods_X_S | 938| 1189.5| 1265.42| 1237.5| 1295|  2725|


|   |expr            |       min|       lq|      mean|  median|      uq|       max|
|:--|:---------------|---------:|--------:|---------:|-------:|-------:|---------:|
|1  |colCumprods_X_S | 1.0000000| 1.000000| 1.0000000| 1.00000| 1.00000| 1.0000000|
|2  |rowCumprods_X_S | 0.9863302| 1.042964| 0.6751067| 1.03211| 1.01489| 0.0409282|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3124752 166.9    4823098 257.6  4823098 257.6
Vcells 5499661  42.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3124746 166.9    4823098 257.6  4823098 257.6
Vcells 5504744  42.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S            | 0.008764| 0.008958| 0.0092724| 0.0090875| 0.009247| 0.014501|
|2  |colCumprods(X, rows, cols) | 0.010668| 0.010984| 0.0112066| 0.0110915| 0.011267| 0.015433|
|3  |colCumprods(X[rows, cols]) | 0.016064| 0.016444| 0.0173268| 0.0166280| 0.016888| 0.059441|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.217252| 1.226167| 1.208595| 1.220523| 1.218449| 1.064271|
|3  |colCumprods(X[rows, cols]) | 1.832953| 1.835678| 1.868638| 1.829766| 1.826322| 4.099097|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.009257| 0.0096335| 0.0098225| 0.0097615| 0.0098725| 0.012147|
|2  |rowCumprods(X, cols, rows) | 0.012131| 0.0124395| 0.0127998| 0.0125745| 0.0127445| 0.018421|
|3  |rowCumprods(X[cols, rows]) | 0.016758| 0.0171260| 0.0177910| 0.0172660| 0.0175055| 0.043171|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.310468| 1.291275| 1.303112| 1.288173| 1.290909| 1.516506|
|3  |rowCumprods(X[cols, rows]) | 1.810306| 1.777755| 1.811249| 1.768785| 1.773158| 3.554046|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods_X_S | 8.764| 8.9580| 9.27242| 9.0875| 9.2470| 14.501|
|2  |rowCumprods_X_S | 9.257| 9.6335| 9.82252| 9.7615| 9.8725| 12.147|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.056253| 1.075408| 1.059327| 1.074168| 1.067644| 0.8376664|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125505  167    4823098 257.6  4823098 257.6
Vcells 5503726   42   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125499 167.0    4823098 257.6  4823098 257.6
Vcells 5508809  42.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.008701| 0.008941| 0.0118335| 0.0090955| 0.0163055| 0.041331|
|2  |colCumprods(X, rows, cols) | 0.010868| 0.011161| 0.0155012| 0.0113510| 0.0215145| 0.071906|
|3  |colCumprods(X[rows, cols]) | 0.016011| 0.016220| 0.0217403| 0.0165175| 0.0294945| 0.060086|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.249052| 1.248294| 1.309947| 1.247980| 1.319463| 1.739759|
|3  |colCumprods(X[rows, cols]) | 1.840133| 1.814115| 1.837186| 1.816008| 1.808868| 1.453776|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.010474| 0.0107750| 0.0145005| 0.0111435| 0.0124660| 0.078137|
|2  |rowCumprods(X, cols, rows) | 0.014205| 0.0149685| 0.0205244| 0.0157775| 0.0188920| 0.085633|
|3  |rowCumprods(X[cols, rows]) | 0.018796| 0.0194200| 0.0251374| 0.0202685| 0.0247345| 0.111240|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.356215| 1.389188| 1.415427| 1.415848| 1.515482| 1.095934|
|3  |rowCumprods(X[cols, rows]) | 1.794539| 1.802320| 1.733557| 1.818863| 1.984157| 1.423653|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCumprods_X_S |  8.701|  8.941| 11.83349|  9.0955| 16.3055| 41.331|
|2  |rowCumprods_X_S | 10.474| 10.775| 14.50049| 11.1435| 12.4660| 78.137|


|   |expr            |     min|       lq|     mean|   median|        uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|---------:|--------:|
|1  |colCumprods_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowCumprods_X_S | 1.20377| 1.205123| 1.225377| 1.225166| 0.7645273| 1.890518|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125711  167    4823098 257.6  4823098 257.6
Vcells 5504577   42   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125705 167.0    4823098 257.6  4823098 257.6
Vcells 5509660  42.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.009382| 0.0096985| 0.0138566| 0.0099045| 0.0124230| 0.056796|
|2  |colCumprods(X, rows, cols) | 0.012830| 0.0131960| 0.0198106| 0.0134325| 0.0197385| 0.076082|
|3  |colCumprods(X[rows, cols]) | 0.017760| 0.0181975| 0.0268415| 0.0185120| 0.0285280| 0.100334|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.367512| 1.360623| 1.429683| 1.356202| 1.588867| 1.339566|
|3  |colCumprods(X[rows, cols]) | 1.892987| 1.876321| 1.937086| 1.869049| 2.296386| 1.766568|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.008720| 0.0089880| 0.0100780| 0.009175| 0.0101045| 0.035672|
|2  |rowCumprods(X, cols, rows) | 0.011697| 0.0120165| 0.0127851| 0.012164| 0.0130235| 0.019787|
|3  |rowCumprods(X[cols, rows]) | 0.016070| 0.0163205| 0.0178983| 0.016587| 0.0184350| 0.030527|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X, cols, rows) | 1.341399| 1.336949| 1.268620| 1.325777| 1.288881| 0.5546928|
|3  |rowCumprods(X[cols, rows]) | 1.842890| 1.815810| 1.775988| 1.807847| 1.824435| 0.8557692|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|     mean| median|      uq|    max|
|:--|:---------------|-----:|------:|--------:|------:|-------:|------:|
|2  |rowCumprods_X_S | 8.720| 8.9880| 10.07796| 9.1750| 10.1045| 35.672|
|1  |colCumprods_X_S | 9.382| 9.6985| 13.85662| 9.9045| 12.4230| 56.796|


|   |expr            |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.075917| 1.07905| 1.374943| 1.079509| 1.229452| 1.592173|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125910 167.0    4823098 257.6  4823098 257.6
Vcells 5527241  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3125904 167.0    4823098 257.6  4823098 257.6
Vcells 5577324  42.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.081541| 0.0849415| 0.0929776| 0.0874980| 0.0903040| 0.205700|
|2  |colCumprods(X, rows, cols) | 0.103637| 0.1099210| 0.1297882| 0.1134845| 0.1198035| 0.487401|
|3  |colCumprods(X[rows, cols]) | 0.155679| 0.1633340| 0.1934019| 0.1703830| 0.1817780| 0.781824|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.270980| 1.294079| 1.395908| 1.296995| 1.326669| 2.369475|
|3  |colCumprods(X[rows, cols]) | 1.909211| 1.922900| 2.080091| 1.947279| 2.012956| 3.800797|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.081215| 0.0871555| 0.0893761| 0.0884405| 0.0917365| 0.114777|
|2  |rowCumprods(X, cols, rows) | 0.108066| 0.1115780| 0.1185389| 0.1176855| 0.1224380| 0.166340|
|3  |rowCumprods(X[cols, rows]) | 0.143913| 0.1515595| 0.1570992| 0.1563290| 0.1612935| 0.176934|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.330616| 1.280218| 1.326293| 1.330674| 1.334671| 1.449245|
|3  |rowCumprods(X[cols, rows]) | 1.772000| 1.738955| 1.757731| 1.767618| 1.758226| 1.541546|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colCumprods_X_S | 81.541| 84.9415| 92.97762| 87.4980| 90.3040| 205.700|
|2  |rowCumprods_X_S | 81.215| 87.1555| 89.37613| 88.4405| 91.7365| 114.777|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 0.996002| 1.026065| 0.961265| 1.010772| 1.015863| 0.5579825|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126122 167.0    4823098 257.6  4823098 257.6
Vcells 5528024  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126116 167.0    4823098 257.6  4823098 257.6
Vcells 5578107  42.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.077916| 0.0801095| 0.0839084| 0.0845255| 0.0869825| 0.099496|
|2  |colCumprods(X, rows, cols) | 0.097110| 0.1001290| 0.1048762| 0.1054950| 0.1085050| 0.123964|
|3  |colCumprods(X[rows, cols]) | 0.140322| 0.1448635| 0.1522897| 0.1525315| 0.1567185| 0.204380|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.246342| 1.249902| 1.249889| 1.248085| 1.247435| 1.245919|
|3  |colCumprods(X[rows, cols]) | 1.800939| 1.808319| 1.814952| 1.804562| 1.801724| 2.054153|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.082356| 0.0857325| 0.0891187| 0.0897130| 0.0920640| 0.107666|
|2  |rowCumprods(X, cols, rows) | 0.111337| 0.1167460| 0.1212785| 0.1211675| 0.1244760| 0.140745|
|3  |rowCumprods(X[cols, rows]) | 0.152963| 0.1580270| 0.1660292| 0.1660490| 0.1706015| 0.250209|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.351899| 1.361747| 1.360865| 1.350612| 1.352059| 1.307237|
|3  |rowCumprods(X[cols, rows]) | 1.857339| 1.843257| 1.863011| 1.850891| 1.853075| 2.323937|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|     max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colCumprods_X_S | 77.916| 80.1095| 83.90840| 84.5255| 86.9825|  99.496|
|2  |rowCumprods_X_S | 82.356| 85.7325| 89.11874| 89.7130| 92.0640| 107.666|


|   |expr            |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowCumprods_X_S | 1.056984| 1.070191| 1.062096| 1.061372| 1.05842| 1.082114|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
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
Ncells 3126346 167.0    4823098 257.6  4823098 257.6
Vcells 5619140  42.9   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126331 167.0    4823098 257.6  4823098 257.6
Vcells 5619308  42.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.000938| 0.0011860| 0.0015408| 0.001229| 0.0013610| 0.026490|
|2  |colCumprods(X, rows, cols) | 0.001048| 0.0013415| 0.0014462| 0.001396| 0.0014820| 0.004550|
|3  |colCumprods(X[rows, cols]) | 0.001800| 0.0020415| 0.0022164| 0.002116| 0.0022405| 0.009638|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.117271| 1.131113| 0.938596| 1.135883| 1.088905| 0.1717629|
|3  |colCumprods(X[rows, cols]) | 1.918977| 1.721332| 1.438473| 1.721725| 1.646216| 0.3638354|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.001037| 0.0012115| 0.0013217| 0.0012680| 0.0013670| 0.003031|
|2  |rowCumprods(X, cols, rows) | 0.001243| 0.0013835| 0.0017764| 0.0014415| 0.0015830| 0.029312|
|3  |rowCumprods(X[cols, rows]) | 0.001426| 0.0019545| 0.0020927| 0.0020370| 0.0021435| 0.005783|


|   |expr                       |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.19865| 1.141973| 1.344044| 1.136830| 1.158010| 9.670736|
|3  |rowCumprods(X[cols, rows]) | 1.37512| 1.613289| 1.583338| 1.606467| 1.568032| 1.907951|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x10,benchmark.png)
![](figures/rowCumprods_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |  min|     lq|    mean| median|   uq|   max|
|:--|:---------------|----:|------:|-------:|------:|----:|-----:|
|1  |colCumprods_X_S |  938| 1186.0| 1540.78|   1229| 1361| 26490|
|2  |rowCumprods_X_S | 1037| 1211.5| 1321.72|   1268| 1367|  3031|


|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.105544| 1.021501| 0.8578253| 1.031733| 1.004409| 0.1144205|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126545  167    4823098 257.6  4823098 257.6
Vcells 5625100   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126539  167    4823098 257.6  4823098 257.6
Vcells 5635183   43   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.004850| 0.005394| 0.0067878| 0.0056790| 0.0065960| 0.028249|
|2  |colCumprods(X, rows, cols) | 0.007030| 0.007467| 0.0086952| 0.0077085| 0.0083370| 0.023560|
|3  |colCumprods(X[rows, cols]) | 0.020447| 0.021006| 0.0247476| 0.0215695| 0.0237875| 0.073682|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.449485| 1.384316| 1.280998| 1.357369| 1.263948| 0.8340118|
|3  |colCumprods(X[rows, cols]) | 4.215876| 3.894327| 3.645890| 3.798116| 3.606352| 2.6083047|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.004674| 0.0062630| 0.0065846| 0.006613| 0.0069175| 0.010900|
|2  |rowCumprods(X, cols, rows) | 0.006928| 0.0075680| 0.0082397| 0.007745| 0.0080425| 0.037991|
|3  |rowCumprods(X[cols, rows]) | 0.012109| 0.0138995| 0.0147491| 0.014294| 0.0146715| 0.056779|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.482242| 1.208367| 1.251358| 1.171178| 1.162631| 3.485413|
|3  |rowCumprods(X[cols, rows]) | 2.590715| 2.219304| 2.239945| 2.161500| 2.120925| 5.209083|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x100,benchmark.png)
![](figures/rowCumprods_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|    lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colCumprods_X_S | 4.850| 5.394| 6.78781|  5.679| 6.5960| 28.249|
|2  |rowCumprods_X_S | 4.674| 6.263| 6.58460|  6.613| 6.9175| 10.900|


|   |expr            |       min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 0.9637113| 1.161105| 0.9700625| 1.164466| 1.048742| 0.3858544|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126755  167    4823098 257.6  4823098 257.6
Vcells 5626520   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126749 167.0    4823098 257.6  4823098 257.6
Vcells 5636603  43.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.006116| 0.0064425| 0.0067532| 0.0066045| 0.0068045| 0.010846|
|2  |colCumprods(X, rows, cols) | 0.007230| 0.0076580| 0.0083208| 0.0078400| 0.0081055| 0.045722|
|3  |colCumprods(X[rows, cols]) | 0.021798| 0.0221100| 0.0232539| 0.0223690| 0.0226795| 0.053581|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.182145| 1.188669| 1.232133| 1.187069| 1.191197| 4.215563|
|3  |colCumprods(X[rows, cols]) | 3.564094| 3.431898| 3.443421| 3.386933| 3.333015| 4.940162|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.005653| 0.0061080| 0.0066921| 0.0062905| 0.0065705| 0.034537|
|2  |rowCumprods(X, cols, rows) | 0.009321| 0.0099800| 0.0105897| 0.0102740| 0.0105825| 0.025202|
|3  |rowCumprods(X[cols, rows]) | 0.014571| 0.0157595| 0.0163961| 0.0160525| 0.0164835| 0.028804|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X, cols, rows) | 1.648859| 1.633923| 1.582420| 1.633256| 1.610608| 0.7297102|
|3  |rowCumprods(X[cols, rows]) | 2.577569| 2.580141| 2.450075| 2.551864| 2.508713| 0.8340041|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCumprods_X_S | 5.653| 6.1080| 6.69209| 6.2905| 6.5705| 34.537|
|1  |colCumprods_X_S | 6.116| 6.4425| 6.75315| 6.6045| 6.8045| 10.846|


|   |expr            |      min|       lq|     mean|   median|       uq|     max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |colCumprods_X_S | 1.081903| 1.054764| 1.009124| 1.049916| 1.035614| 0.31404|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126961  167    4823098 257.6  4823098 257.6
Vcells 5626657   43   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3126955 167.0    4823098 257.6  4823098 257.6
Vcells 5636740  43.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.004545| 0.0050840| 0.0061153| 0.0059155| 0.0064200| 0.034334|
|2  |colCumprods(X, rows, cols) | 0.008685| 0.0092400| 0.0096359| 0.0093980| 0.0096090| 0.026962|
|3  |colCumprods(X[rows, cols]) | 0.013627| 0.0143545| 0.0156860| 0.0154475| 0.0159805| 0.046508|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.910891| 1.817467| 1.575705| 1.588708| 1.496729| 0.7852857|
|3  |colCumprods(X[rows, cols]) | 2.998240| 2.823466| 2.565045| 2.611360| 2.489174| 1.3545756|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.004086| 0.0048655| 0.0060450| 0.006067| 0.006317| 0.022486|
|2  |rowCumprods(X, cols, rows) | 0.006600| 0.0071175| 0.0074959| 0.007413| 0.007691| 0.009786|
|3  |rowCumprods(X[cols, rows]) | 0.011755| 0.0123320| 0.0140037| 0.013845| 0.014324| 0.044046|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X, cols, rows) | 1.615272| 1.462851| 1.240003| 1.221856| 1.217508| 0.4352041|
|3  |rowCumprods(X[cols, rows]) | 2.876897| 2.534580| 2.316556| 2.282017| 2.267532| 1.9588188|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCumprods_X_S | 4.545| 5.0840| 6.11530| 5.9155| 6.420| 34.334|
|2  |rowCumprods_X_S | 4.086| 4.8655| 6.04505| 6.0670| 6.317| 22.486|


|   |expr            |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCumprods_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowCumprods_X_S | 0.8990099| 0.957022| 0.9885124| 1.025611| 0.9839564| 0.6549193|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3127160 167.1    4823098 257.6  4823098 257.6
Vcells 5672109  43.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3127154 167.1    4823098 257.6  4823098 257.6
Vcells 5772192  44.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.040224| 0.044910| 0.0532987| 0.0500445| 0.0537090| 0.192950|
|2  |colCumprods(X, rows, cols) | 0.063875| 0.068687| 0.1298669| 0.0798865| 0.0835345| 4.542852|
|3  |colCumprods(X[rows, cols]) | 0.192702| 0.208580| 0.2460320| 0.2357330| 0.2464360| 0.635552|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X, rows, cols) | 1.587982| 1.529437| 2.436585| 1.596309| 1.555317| 23.544193|
|3  |colCumprods(X[rows, cols]) | 4.790722| 4.644400| 4.616096| 4.710468| 4.588356|  3.293869|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.033627| 0.0349180| 0.0383352| 0.036319| 0.0387770| 0.097474|
|2  |rowCumprods(X, cols, rows) | 0.056338| 0.0569225| 0.0626208| 0.058144| 0.0661915| 0.166182|
|3  |rowCumprods(X[cols, rows]) | 0.105065| 0.1098495| 0.1600418| 0.112862| 0.1246040| 4.428774|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X, cols, rows) | 1.675380| 1.630176| 1.633508| 1.600925| 1.706978|  1.704885|
|3  |rowCumprods(X[cols, rows]) | 3.124424| 3.145928| 4.174802| 3.107519| 3.213348| 45.435439|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|     uq|     max|
|:--|:---------------|------:|------:|--------:|-------:|------:|-------:|
|2  |rowCumprods_X_S | 33.627| 34.918| 38.33518| 36.3190| 38.777|  97.474|
|1  |colCumprods_X_S | 40.224| 44.910| 53.29872| 50.0445| 53.709| 192.950|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.196182| 1.286156| 1.390334| 1.377915| 1.385074| 1.979502|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3127372 167.1    4823098 257.6  4823098 257.6
Vcells 5672252  43.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3127366 167.1    4823098 257.6  4823098 257.6
Vcells 5772335  44.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.067101| 0.0678730| 0.0725807| 0.0686275| 0.0776735| 0.100983|
|2  |colCumprods(X, rows, cols) | 0.074954| 0.0755365| 0.0810942| 0.0759225| 0.0863675| 0.139186|
|3  |colCumprods(X[rows, cols]) | 0.135165| 0.1365575| 0.1900350| 0.1416230| 0.1554805| 4.422789|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colCumprods(X, rows, cols) | 1.117033| 1.112909| 1.117296| 1.106299| 1.111930|  1.378311|
|3  |colCumprods(X[rows, cols]) | 2.014352| 2.011956| 2.618256| 2.063648| 2.001719| 43.797362|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.053037| 0.055262| 0.0610092| 0.0595305| 0.065068| 0.094423|
|2  |rowCumprods(X, cols, rows) | 0.078064| 0.079137| 0.0873465| 0.0808420| 0.096319| 0.126144|
|3  |rowCumprods(X[cols, rows]) | 0.128880| 0.131351| 0.1970194| 0.1354760| 0.156450| 5.437782|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X, cols, rows) | 1.471878| 1.432033| 1.431693| 1.357993| 1.480282|  1.335946|
|3  |rowCumprods(X[cols, rows]) | 2.430002| 2.376877| 3.229338| 2.275741| 2.404408| 57.589591|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|     max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|-------:|
|2  |rowCumprods_X_S | 53.037| 55.262| 61.00922| 59.5305| 65.0680|  94.423|
|1  |colCumprods_X_S | 67.101| 67.873| 72.58073| 68.6275| 77.6735| 100.983|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.265173| 1.228204| 1.189668| 1.152812| 1.193728| 1.069475|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x100,benchmark.png)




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
Total processing time was 24.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowCumprods_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 15:01:22 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



