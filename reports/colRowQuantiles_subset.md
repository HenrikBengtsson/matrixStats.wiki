





[matrixStats]: Benchmark report

---------------------------------------



# colQuantiles() and rowQuantiles() benchmarks on subsetted computation

This report benchmark the performance of colQuantiles() and rowQuantiles() on subsetted computation.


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
> data <- rmatrices(mode = "double")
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
Ncells 1788257 95.6    3205452 171.2  3205452 171.2
Vcells 3629500 27.7    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786348 95.5    3205452 171.2  3205452 171.2
Vcells 3625581 27.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colQuantiles_X_S            | 0.253228| 0.2749625| 0.2932846| 0.2941790| 0.3040805| 0.554347|
|2  |colQuantiles(X, rows, cols) | 0.254139| 0.2795525| 0.2947492| 0.2971955| 0.3063545| 0.352306|
|3  |colQuantiles(X[rows, cols]) | 0.252470| 0.2811270| 0.2956931| 0.2987520| 0.3077590| 0.361036|


|   |expr                        |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colQuantiles(X, rows, cols) | 1.0035975| 1.016693| 1.004994| 1.010254| 1.007478| 0.6355333|
|3  |colQuantiles(X[rows, cols]) | 0.9970067| 1.022419| 1.008212| 1.015545| 1.012097| 0.6512816|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |rowQuantiles(X[cols, rows]) | 0.261208| 0.2863745| 0.2995276| 0.3012075| 0.3099035| 0.377310|
|1  |rowQuantiles_X_S            | 0.260481| 0.2935685| 0.3025143| 0.3015815| 0.3093785| 0.538431|
|2  |rowQuantiles(X, cols, rows) | 0.266745| 0.2975415| 0.3049390| 0.3058690| 0.3134345| 0.391309|


|   |expr                        |       min|       lq|     mean|   median|        uq|      max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|3  |rowQuantiles(X[cols, rows]) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |rowQuantiles_X_S            | 0.9972168| 1.025121| 1.009971| 1.001242| 0.9983059| 1.427026|
|2  |rowQuantiles(X, cols, rows) | 1.0211977| 1.038994| 1.018066| 1.015476| 1.0113939| 1.037102|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 10x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x10,benchmark.png)
![](figures/rowQuantiles_X_S,10x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colQuantiles_X_S | 253.228| 274.9625| 293.2846| 294.1790| 304.0805| 554.347|
|2  |rowQuantiles_X_S | 260.481| 293.5685| 302.5143| 301.5815| 309.3785| 538.431|


|   |expr             |      min|       lq|    mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.028642| 1.067667| 1.03147| 1.025163| 1.017423| 0.9712887|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784897 95.4    3205452 171.2  3205452 171.2
Vcells 3296732 25.2    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1784891 95.4    3205452 171.2  3205452 171.2
Vcells 3306815 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |colQuantiles(X, rows, cols) | 1.610581| 1.736731| 1.858208| 1.831700| 1.945172|   3.122805|
|1  |colQuantiles_X_S            | 1.591245| 1.758315| 1.942320| 1.877641| 1.957890|   6.894228|
|3  |colQuantiles(X[rows, cols]) | 1.589991| 1.740303| 3.555564| 1.932492| 1.982578| 143.817324|


|   |expr                        |       min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |colQuantiles(X, rows, cols) | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colQuantiles_X_S            | 0.9879944| 1.012428| 1.045265| 1.025081| 1.006538|  2.207704|
|3  |colQuantiles(X[rows, cols]) | 0.9872158| 1.002057| 1.913437| 1.055027| 1.019230| 46.053892|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |rowQuantiles(X[cols, rows]) | 1.601879| 1.723648| 1.971794| 1.850947| 2.005950| 7.286964|
|1  |rowQuantiles_X_S            | 1.588197| 1.715151| 1.959900| 1.855490| 1.961262| 7.136370|
|2  |rowQuantiles(X, cols, rows) | 1.611926| 1.743883| 2.041056| 1.879614| 1.993975| 7.148892|


|   |expr                        |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|3  |rowQuantiles(X[cols, rows]) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowQuantiles_X_S            | 0.9914588| 0.9950701| 0.9939678| 1.002454| 0.9777223| 0.9793338|
|2  |rowQuantiles(X, cols, rows) | 1.0062720| 1.0117393| 1.0351265| 1.015488| 0.9940300| 0.9810522|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 100x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x100,benchmark.png)
![](figures/rowQuantiles_X_S,100x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowQuantiles_X_S | 1.588197| 1.715151| 1.95990| 1.855490| 1.961262| 7.136370|
|1  |colQuantiles_X_S | 1.591245| 1.758315| 1.94232| 1.877641| 1.957890| 6.894228|


|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowQuantiles_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colQuantiles_X_S | 1.001919| 1.025166| 0.9910301| 1.011938| 0.9982804| 0.9660693|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786292 95.4    3205452 171.2  3205452 171.2
Vcells 3301162 25.2    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786286 95.4    3205452 171.2  3205452 171.2
Vcells 3311245 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|      mean|   median|        uq|      max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colQuantiles_X_S            | 0.598701| 0.640932| 0.7467520| 0.678854| 0.6958105| 4.110765|
|2  |colQuantiles(X, rows, cols) | 0.602806| 0.661683| 0.7421288| 0.694407| 0.7307770| 3.895516|
|3  |colQuantiles(X[rows, cols]) | 0.601970| 0.665346| 0.8053133| 0.698683| 0.7221295| 4.062089|


|   |expr                        |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colQuantiles(X, rows, cols) | 1.006857| 1.032376| 0.9938089| 1.022911| 1.050253| 0.9476377|
|3  |colQuantiles(X[rows, cols]) | 1.005460| 1.038091| 1.0784213| 1.029210| 1.037825| 0.9881589|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowQuantiles_X_S            | 0.583762| 0.6385655| 0.6757380| 0.6767975| 0.6964175| 0.996916|
|2  |rowQuantiles(X, cols, rows) | 0.611197| 0.6674465| 0.8471654| 0.7025305| 0.7340260| 4.072317|
|3  |rowQuantiles(X[cols, rows]) | 0.616835| 0.6631710| 0.8009922| 0.7051480| 0.7334050| 4.090748|


|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles(X, cols, rows) | 1.046997| 1.045228| 1.253689| 1.038022| 1.054003| 4.084915|
|3  |rowQuantiles(X[cols, rows]) | 1.056655| 1.038533| 1.185359| 1.041889| 1.053111| 4.103403|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 1000x10 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x10,benchmark.png)
![](figures/rowQuantiles_X_S,1000x10,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |     min|       lq|    mean|   median|       uq|      max|
|:--|:----------------|-------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowQuantiles_X_S | 583.762| 638.5655| 675.738| 676.7975| 696.4175|  996.916|
|1  |colQuantiles_X_S | 598.701| 640.9320| 746.752| 678.8540| 695.8105| 4110.765|


|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colQuantiles_X_S | 1.025591| 1.003706| 1.105091| 1.003039| 0.9991284| 4.123482|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786403 95.5    3205452 171.2  3205452 171.2
Vcells 3302088 25.2    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786397 95.5    3205452 171.2  3205452 171.2
Vcells 3312171 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S            | 11.35215| 12.25025| 12.89390| 12.73001| 13.18786| 16.65872|
|3  |colQuantiles(X[rows, cols]) | 11.34907| 12.24527| 13.13917| 12.73143| 13.49286| 17.53652|
|2  |colQuantiles(X, rows, cols) | 11.54606| 12.36491| 13.46488| 12.94212| 14.16118| 18.23487|


|   |expr                        |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S            | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colQuantiles(X[rows, cols]) | 0.999729| 0.9995935| 1.019022| 1.000112| 1.023127| 1.052694|
|2  |colQuantiles(X, rows, cols) | 1.017082| 1.0093599| 1.044283| 1.016662| 1.073804| 1.094614|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |rowQuantiles(X[cols, rows]) | 11.47072| 12.45712| 13.25997| 12.74011| 13.50604| 18.11246|
|1  |rowQuantiles_X_S            | 11.53975| 12.28909| 13.14508| 12.79239| 13.52225| 16.90582|
|2  |rowQuantiles(X, cols, rows) | 11.41180| 12.42435| 13.21250| 12.86925| 13.34846| 22.58780|


|   |expr                        |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|3  |rowQuantiles(X[cols, rows]) | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |rowQuantiles_X_S            | 1.0060185| 0.9865111| 0.9913356| 1.004103| 1.0012006| 0.9333805|
|2  |rowQuantiles(X, cols, rows) | 0.9948641| 0.9973696| 0.9964199| 1.010136| 0.9883325| 1.2470861|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 10x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,10x1000,benchmark.png)
![](figures/rowQuantiles_X_S,10x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 11.35215| 12.25025| 12.89390| 12.73001| 13.18786| 16.65872|
|2  |rowQuantiles_X_S | 11.53975| 12.28909| 13.14508| 12.79239| 13.52225| 16.90582|


|   |expr             |      min|      lq|     mean| median|       uq|      max|
|:--|:----------------|--------:|-------:|--------:|------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.00000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |rowQuantiles_X_S | 1.016526| 1.00317| 1.019481| 1.0049| 1.025356| 1.014833|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786512 95.5    3205452 171.2  3205452 171.2
Vcells 3346762 25.6    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786506 95.5    3205452 171.2  3205452 171.2
Vcells 3446845 26.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S            | 15.50927| 16.74352| 18.36736| 17.70976| 20.56062|  23.17168|
|2  |colQuantiles(X, rows, cols) | 15.81153| 16.73992| 18.90942| 18.04236| 21.08494|  24.15680|
|3  |colQuantiles(X[rows, cols]) | 15.65550| 17.24396| 22.14531| 18.39339| 21.62827| 162.22647|


|   |expr                        |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------------------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S            | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colQuantiles(X, rows, cols) | 1.019489| 0.9997849| 1.029512| 1.018781| 1.025501| 1.042514|
|3  |colQuantiles(X[rows, cols]) | 1.009428| 1.0298886| 1.205688| 1.038602| 1.051927| 7.001065|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S            | 15.76856| 17.26449| 18.95041| 17.99098| 20.85663|  23.61679|
|3  |rowQuantiles(X[cols, rows]) | 15.70457| 17.20061| 21.81630| 18.00572| 21.34997| 162.69102|
|2  |rowQuantiles(X, cols, rows) | 15.64870| 17.34114| 20.32680| 18.07807| 21.13951| 158.54774|


|   |expr                        |       min|      lq|     mean|   median|       uq|      max|
|:--|:---------------------------|---------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowQuantiles_X_S            | 1.0000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowQuantiles(X[cols, rows]) | 0.9959419| 0.99630| 1.151231| 1.000820| 1.023654| 6.888788|
|2  |rowQuantiles(X, cols, rows) | 0.9923987| 1.00444| 1.072631| 1.004841| 1.013563| 6.713350|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 100x1000 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,100x1000,benchmark.png)
![](figures/rowQuantiles_X_S,100x1000,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 15.50927| 16.74352| 18.36736| 17.70976| 20.56062| 23.17168|
|2  |rowQuantiles_X_S | 15.76856| 17.26449| 18.95041| 17.99098| 20.85663| 23.61679|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowQuantiles_X_S | 1.016718| 1.031115| 1.031744| 1.015879| 1.014397| 1.019209|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786625 95.5    3205452 171.2  3205452 171.2
Vcells 3347522 25.6    5986528  45.7 55745682 425.4
> probs <- seq(from = 0, to = 1, by = 0.25)
> colStats <- microbenchmark(colQuantiles_X_S = colQuantiles(X_S, probs = probs, na.rm = FALSE), `colQuantiles(X, rows, cols)` = colQuantiles(X, 
+     rows = rows, cols = cols, probs = probs, na.rm = FALSE), `colQuantiles(X[rows, cols])` = colQuantiles(X[rows, 
+     cols], probs = probs, na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1786613 95.5    3205452 171.2  3205452 171.2
Vcells 3447595 26.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowQuantiles_X_S = rowQuantiles(X_S, probs = probs, na.rm = FALSE), `rowQuantiles(X, cols, rows)` = rowQuantiles(X, 
+     rows = cols, cols = rows, probs = probs, na.rm = FALSE), `rowQuantiles(X[cols, rows])` = rowQuantiles(X[cols, 
+     rows], probs = probs, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colQuantiles_X_S            | 5.043837| 5.275786| 7.543818| 5.341182| 8.212056| 143.575236|
|3  |colQuantiles(X[rows, cols]) | 5.262063| 5.561027| 6.667807| 5.637975| 8.580720|   9.836928|
|2  |colQuantiles(X, rows, cols) | 5.359722| 5.552037| 6.682636| 5.712492| 8.620624|   9.437569|


|   |expr                        |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|3  |colQuantiles(X[rows, cols]) | 1.043266| 1.054066| 0.8838770| 1.055567| 1.044893| 0.0685141|
|2  |colQuantiles(X, rows, cols) | 1.062628| 1.052362| 0.8858426| 1.069518| 1.049752| 0.0657326|
_Table: Benchmarking of rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                        |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowQuantiles_X_S            | 5.070339| 5.308317| 6.283433| 5.374981| 8.306217|   9.249366|
|2  |rowQuantiles(X, cols, rows) | 5.525391| 5.619215| 6.729993| 5.780415| 8.697873|   9.900961|
|3  |rowQuantiles(X[cols, rows]) | 5.509900| 5.628918| 9.528858| 5.806164| 8.664542| 145.872035|


|   |expr                        |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowQuantiles_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowQuantiles(X, cols, rows) | 1.089748| 1.058568| 1.071069| 1.075430| 1.047152|  1.070447|
|3  |rowQuantiles(X[cols, rows]) | 1.086693| 1.060396| 1.516505| 1.080221| 1.043139| 15.771031|
_Figure: Benchmarking of colQuantiles_X_S(), colQuantiles(X, rows, cols)() and colQuantiles(X[rows, cols])() on 1000x100 data  as well as rowQuantiles_X_S(), rowQuantiles(X, cols, rows)() and rowQuantiles(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colQuantiles_X_S,1000x100,benchmark.png)
![](figures/rowQuantiles_X_S,1000x100,benchmark.png)
_Table: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colQuantiles_X_S | 5.043837| 5.275786| 7.543818| 5.341182| 8.212056| 143.575236|
|2  |rowQuantiles_X_S | 5.070339| 5.308317| 6.283433| 5.374981| 8.306217|   9.249366|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colQuantiles_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowQuantiles_X_S | 1.005254| 1.006166| 0.8329248| 1.006328| 1.011466| 0.0644217|
_Figure: Benchmarking of colQuantiles_X_S() and rowQuantiles_X_S() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colQuantiles_X_S_vs_rowQuantiles_X_S,1000x100,benchmark.png)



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
Total processing time was 33.44 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowQuantiles_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:17:38 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



