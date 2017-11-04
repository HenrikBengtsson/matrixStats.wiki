





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks on subsetted computation

This report benchmark the performance of colRanges() and rowRanges() on subsetted computation.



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
Ncells 1792571 95.8    3205452 171.2  3205452 171.2
Vcells 3564181 27.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791269 95.7    3205452 171.2  3205452 171.2
Vcells 3561676 27.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.001345| 0.0014270| 0.0016437| 0.0014860| 0.0015920| 0.012089|
|2  |colRanges(X, rows, cols) | 0.001658| 0.0017445| 0.0018597| 0.0018175| 0.0019145| 0.003532|
|3  |colRanges(X[rows, cols]) | 0.002173| 0.0023030| 0.0024590| 0.0024110| 0.0025135| 0.005393|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X, rows, cols) | 1.232714| 1.222495| 1.131404| 1.223082| 1.202575| 0.2921664|
|3  |colRanges(X[rows, cols]) | 1.615613| 1.613875| 1.495976| 1.622476| 1.578832| 0.4461080|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.001405| 0.0014980| 0.0017560| 0.001565| 0.0017155| 0.013107|
|2  |rowRanges(X, cols, rows) | 0.001580| 0.0017205| 0.0019767| 0.001791| 0.0019235| 0.005683|
|3  |rowRanges(X[cols, rows]) | 0.002187| 0.0023545| 0.0025688| 0.002435| 0.0025370| 0.007527|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X, cols, rows) | 1.124555| 1.148531| 1.125657| 1.144409| 1.121247| 0.4335851|
|3  |rowRanges(X[cols, rows]) | 1.556584| 1.571762| 1.462840| 1.555910| 1.478869| 0.5742733|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+10x10 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x10,benchmark.png)
![](figures/rowRanges_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|    lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|-----:|-------:|------:|------:|------:|
|1  |colRanges_X_S | 1.345| 1.427| 1.64371|  1.486| 1.5920| 12.089|
|2  |rowRanges_X_S | 1.405| 1.498| 1.75605|  1.565| 1.7155| 13.107|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.04461| 1.049755| 1.068345| 1.053163| 1.077575| 1.084209|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1789817 95.6    3205452 171.2  3205452 171.2
Vcells 3230453 24.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1789811 95.6    3205452 171.2  3205452 171.2
Vcells 3235536 24.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.010507| 0.0109925| 0.0117711| 0.0114315| 0.0118255| 0.033787|
|2  |colRanges(X, rows, cols) | 0.013504| 0.0141930| 0.0153044| 0.0146560| 0.0153210| 0.040644|
|3  |colRanges(X[rows, cols]) | 0.025767| 0.0266345| 0.0279673| 0.0276365| 0.0285050| 0.041131|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.285238| 1.291153| 1.300170| 1.282072| 1.295590| 1.202948|
|3  |colRanges(X[rows, cols]) | 2.452365| 2.422970| 2.375939| 2.417574| 2.410469| 1.217362|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |rowRanges(X, cols, rows) | 0.013701| 0.0143865| 0.0153376| 0.0147515| 0.0153905| 0.036424|
|1  |rowRanges_X_S            | 0.014571| 0.0150810| 0.0157307| 0.0155050| 0.0159855| 0.027999|
|3  |rowRanges(X[cols, rows]) | 0.029786| 0.0303905| 0.0317434| 0.0315370| 0.0319180| 0.046466|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowRanges(X, cols, rows) | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowRanges_X_S            | 1.063499| 1.048274| 1.025626| 1.051080| 1.038660| 0.7686965|
|3  |rowRanges(X[cols, rows]) | 2.174002| 2.112432| 2.069642| 2.137884| 2.073877| 1.2756973|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+100x100 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x100,benchmark.png)
![](figures/rowRanges_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 10.507| 10.9925| 11.77106| 11.4315| 11.8255| 33.787|
|2  |rowRanges_X_S | 14.571| 15.0810| 15.73068| 15.5050| 15.9855| 27.999|


|   |expr          |     min|       lq|     mean|  median|       uq|       max|
|:--|:-------------|-------:|--------:|--------:|-------:|--------:|---------:|
|1  |colRanges_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.38679| 1.371935| 1.336386| 1.35634| 1.351782| 0.8286915|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791218 95.7    3205452 171.2  3205452 171.2
Vcells 3234892 24.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791206 95.7    3205452 171.2  3205452 171.2
Vcells 3239965 24.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.007470| 0.0076835| 0.0080600| 0.0080125| 0.0082125| 0.011647|
|2  |colRanges(X, rows, cols) | 0.010586| 0.0109285| 0.0115929| 0.0113210| 0.0118245| 0.021379|
|3  |colRanges(X[rows, cols]) | 0.024050| 0.0247740| 0.0264670| 0.0255085| 0.0263930| 0.072592|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.417135| 1.422334| 1.438334| 1.412917| 1.439817| 1.835580|
|3  |colRanges(X[rows, cols]) | 3.219545| 3.224312| 3.283765| 3.183588| 3.213760| 6.232678|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.012805| 0.012999| 0.0133406| 0.0131775| 0.0135485| 0.017996|
|2  |rowRanges(X, cols, rows) | 0.012788| 0.013078| 0.0139205| 0.0132770| 0.0137055| 0.033782|
|3  |rowRanges(X[cols, rows]) | 0.027865| 0.028492| 0.0293476| 0.0289445| 0.0297410| 0.038396|


|   |expr                     |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 0.9986724| 1.006077| 1.043475| 1.007551| 1.011588| 1.877195|
|3  |rowRanges(X[cols, rows]) | 2.1761031| 2.191861| 2.199881| 2.196509| 2.195151| 2.133585|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+1000x10 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x10,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S |  7.470|  7.6835|  8.05997|  8.0125|  8.2125| 11.647|
|2  |rowRanges_X_S | 12.805| 12.9990| 13.34055| 13.1775| 13.5485| 17.996|


|   |expr          |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.71419| 1.691807| 1.655161| 1.644618| 1.649741| 1.545119|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791323 95.7    3205452 171.2  3205452 171.2
Vcells 3235674 24.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791317 95.7    3205452 171.2  3205452 171.2
Vcells 3240757 24.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S            | 0.027837| 0.0305705| 0.0321952| 0.0320560| 0.033027| 0.047981|
|2  |colRanges(X, rows, cols) | 0.027778| 0.0320065| 0.0343423| 0.0338700| 0.035613| 0.066000|
|3  |colRanges(X[rows, cols]) | 0.044040| 0.0465095| 0.0481045| 0.0478685| 0.049013| 0.064349|


|   |expr                     |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 0.9978805| 1.046973| 1.066690| 1.056588| 1.078300| 1.375544|
|3  |colRanges(X[rows, cols]) | 1.5820670| 1.521385| 1.494151| 1.493277| 1.484028| 1.341135|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.026254| 0.0286615| 0.0307448| 0.0304570| 0.0316190| 0.047747|
|2  |rowRanges(X, cols, rows) | 0.026550| 0.0320375| 0.0346476| 0.0346105| 0.0357765| 0.066037|
|3  |rowRanges(X[cols, rows]) | 0.042838| 0.0458020| 0.0479135| 0.0474360| 0.0490210| 0.067234|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 1.011275| 1.117789| 1.126944| 1.136373| 1.131487| 1.383061|
|3  |rowRanges(X[cols, rows]) | 1.631675| 1.598032| 1.558427| 1.557475| 1.550365| 1.408130|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+10x1000 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,10x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|     uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|------:|------:|
|2  |rowRanges_X_S | 26.254| 28.6615| 30.74477| 30.457| 31.619| 47.747|
|1  |colRanges_X_S | 27.837| 30.5705| 32.19518| 32.056| 33.027| 47.981|


|   |expr          |      min|       lq|     mean| median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|------:|-------:|--------:|
|2  |rowRanges_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.00000| 1.000000|
|1  |colRanges_X_S | 1.060296| 1.066605| 1.047176| 1.0525| 1.04453| 1.004901|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791432 95.7    3205452 171.2  3205452 171.2
Vcells 3258282 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791426 95.7    3205452 171.2  3205452 171.2
Vcells 3308365 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S            | 0.093572| 0.1037130| 0.1120548| 0.1132350| 0.117678| 0.168592|
|2  |colRanges(X, rows, cols) | 0.125953| 0.1389445| 0.1518524| 0.1533820| 0.159019| 0.243617|
|3  |colRanges(X[rows, cols]) | 0.249458| 0.2638140| 0.3150847| 0.2922705| 0.318169| 2.529596|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanges(X, rows, cols) | 1.346054| 1.339702| 1.355162| 1.354546| 1.351306|  1.445009|
|3  |colRanges(X[rows, cols]) | 2.665947| 2.543693| 2.811881| 2.581097| 2.703725| 15.004247|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.122245| 0.127232| 0.1364674| 0.134721| 0.1436885| 0.166709|
|2  |rowRanges(X, cols, rows) | 0.133749| 0.139460| 0.1736378| 0.154113| 0.1602640| 2.426580|
|3  |rowRanges(X[cols, rows]) | 0.257681| 0.284659| 0.3068695| 0.300898| 0.3219575| 0.384703|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowRanges(X, cols, rows) | 1.094106| 1.096108| 1.272376| 1.143942| 1.115357| 14.555783|
|3  |rowRanges(X[cols, rows]) | 2.107906| 2.237322| 2.248664| 2.233490| 2.240663|  2.307632|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+100x1000 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,100x1000,benchmark.png)
![](figures/rowRanges_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|      lq|     mean|  median|       uq|     max|
|:--|:-------------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colRanges_X_S |  93.572| 103.713| 112.0548| 113.235| 117.6780| 168.592|
|2  |rowRanges_X_S | 122.245| 127.232| 136.4674| 134.721| 143.6885| 166.709|


|   |expr          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.306427| 1.22677| 1.217863| 1.189747| 1.221031| 0.988831|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791539 95.7    3205452 171.2  3205452 171.2
Vcells 3258992 24.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791533 95.7    3205452 171.2  3205452 171.2
Vcells 3309075 25.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.055303| 0.0611540| 0.0619122| 0.0615755| 0.0637565| 0.073435|
|2  |colRanges(X, rows, cols) | 0.075055| 0.0851175| 0.0864710| 0.0859980| 0.0888875| 0.142540|
|3  |colRanges(X[rows, cols]) | 0.200623| 0.2177460| 0.2224242| 0.2221785| 0.2300225| 0.245144|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.357160| 1.391855| 1.396672| 1.396627| 1.394172| 1.941036|
|3  |colRanges(X[rows, cols]) | 3.627705| 3.560618| 3.592578| 3.608229| 3.607828| 3.338245|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.087646| 0.0953135| 0.1062535| 0.1046140| 0.1083335| 0.215121|
|2  |rowRanges(X, cols, rows) | 0.096748| 0.1039545| 0.1171344| 0.1152100| 0.1198500| 0.247764|
|3  |rowRanges(X[cols, rows]) | 0.238738| 0.2576690| 0.2880392| 0.2817545| 0.2917015| 0.563289|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 1.103850| 1.090659| 1.102405| 1.101287| 1.106306| 1.151742|
|3  |rowRanges(X[cols, rows]) | 2.723889| 2.703384| 2.710868| 2.693277| 2.692625| 2.618475|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on integer+1000x100 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,integer,1000x100,benchmark.png)
![](figures/rowRanges_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|      mean|   median|       uq|     max|
|:--|:-------------|------:|-------:|---------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 55.303| 61.1540|  61.91215|  61.5755|  63.7565|  73.435|
|2  |rowRanges_X_S | 87.646| 95.3135| 106.25350| 104.6140| 108.3335| 215.121|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.584833| 1.558582| 1.716198| 1.698955| 1.699176| 2.929407|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,integer,1000x100,benchmark.png)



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
Ncells 1791656 95.7    3205452 171.2  3205452 171.2
Vcells 3350033 25.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791641 95.7    3205452 171.2  3205452 171.2
Vcells 3350201 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.001321| 0.0014285| 0.0017226| 0.0015060| 0.0016105| 0.018751|
|2  |colRanges(X, rows, cols) | 0.001594| 0.0017040| 0.0018261| 0.0017740| 0.0018660| 0.003544|
|3  |colRanges(X[rows, cols]) | 0.002173| 0.0023480| 0.0025420| 0.0024605| 0.0025680| 0.007651|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X, rows, cols) | 1.206662| 1.192860| 1.060102| 1.177955| 1.158646| 0.1890033|
|3  |colRanges(X[rows, cols]) | 1.644966| 1.643682| 1.475687| 1.633798| 1.594536| 0.4080316|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.001409| 0.0015395| 0.0017577| 0.0016345| 0.0017275| 0.011836|
|2  |rowRanges(X, cols, rows) | 0.001666| 0.0018200| 0.0019725| 0.0018905| 0.0019800| 0.006043|
|3  |rowRanges(X[cols, rows]) | 0.002288| 0.0024700| 0.0026501| 0.0025640| 0.0026995| 0.006488|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges(X, cols, rows) | 1.182399| 1.182202| 1.122192| 1.156623| 1.146165| 0.5105610|
|3  |rowRanges(X[cols, rows]) | 1.623847| 1.604417| 1.507706| 1.568675| 1.562663| 0.5481582|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+10x10 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x10,benchmark.png)
![](figures/rowRanges_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |   min|     lq|    mean| median|     uq|    max|
|:--|:-------------|-----:|------:|-------:|------:|------:|------:|
|1  |colRanges_X_S | 1.321| 1.4285| 1.72256| 1.5060| 1.6105| 18.751|
|2  |rowRanges_X_S | 1.409| 1.5395| 1.75773| 1.6345| 1.7275| 11.836|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.066616| 1.077704| 1.020417| 1.085325| 1.072648| 0.6312197|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791755 95.7    3205452 171.2  3205452 171.2
Vcells 3355923 25.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791749 95.7    3205452 171.2  3205452 171.2
Vcells 3366006 25.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colRanges_X_S            | 0.011574| 0.0120670| 0.0130210| 0.0124085| 0.013164| 0.031178|
|2  |colRanges(X, rows, cols) | 0.015200| 0.0162385| 0.0170910| 0.0166490| 0.017302| 0.038691|
|3  |colRanges(X[rows, cols]) | 0.027180| 0.0282540| 0.0291586| 0.0288075| 0.029731| 0.041413|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.313288| 1.345695| 1.312579| 1.341741| 1.314342| 1.240971|
|3  |colRanges(X[rows, cols]) | 2.348367| 2.341427| 2.239364| 2.321594| 2.258508| 1.328276|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.015116| 0.0155910| 0.0166243| 0.0160045| 0.0168455| 0.029493|
|2  |rowRanges(X, cols, rows) | 0.016723| 0.0183365| 0.0193921| 0.0186425| 0.0197060| 0.055269|
|3  |rowRanges(X[cols, rows]) | 0.030784| 0.0315770| 0.0327499| 0.0320415| 0.0334920| 0.043966|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 1.106311| 1.176095| 1.166496| 1.164829| 1.169808| 1.873970|
|3  |rowRanges(X[cols, rows]) | 2.036518| 2.025335| 1.970007| 2.002031| 1.988187| 1.490727|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+100x100 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x100,benchmark.png)
![](figures/rowRanges_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 11.574| 12.067| 13.02095| 12.4085| 13.1640| 31.178|
|2  |rowRanges_X_S | 15.116| 15.591| 16.62426| 16.0045| 16.8455| 29.493|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.306031| 1.292036| 1.276732| 1.289801| 1.279664| 0.9459555|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791860 95.7    3205452 171.2  3205452 171.2
Vcells 3357267 25.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791854 95.7    3205452 171.2  3205452 171.2
Vcells 3367350 25.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colRanges_X_S            | 0.009501| 0.0097735| 0.0100220| 0.009965| 0.0101385| 0.012720|
|2  |colRanges(X, rows, cols) | 0.013424| 0.0137575| 0.0141920| 0.013903| 0.0142500| 0.027264|
|3  |colRanges(X[rows, cols]) | 0.026175| 0.0265815| 0.0276046| 0.027292| 0.0276280| 0.049366|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.412904| 1.407633| 1.416081| 1.395183| 1.405533| 2.143396|
|3  |colRanges(X[rows, cols]) | 2.754973| 2.719752| 2.754399| 2.738786| 2.725058| 3.880975|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.012669| 0.0128815| 0.0133392| 0.0131220| 0.0133685| 0.026214|
|2  |rowRanges(X, cols, rows) | 0.016181| 0.0166745| 0.0174520| 0.0170335| 0.0174415| 0.054175|
|3  |rowRanges(X[cols, rows]) | 0.029195| 0.0298345| 0.0309727| 0.0304200| 0.0309710| 0.044505|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 1.277212| 1.294453| 1.308326| 1.298087| 1.304671| 2.066644|
|3  |rowRanges(X[cols, rows]) | 2.304444| 2.316073| 2.321936| 2.318244| 2.316715| 1.697757|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+1000x10 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x10,benchmark.png)
![](figures/rowRanges_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean| median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colRanges_X_S |  9.501|  9.7735| 10.02202|  9.965| 10.1385| 12.720|
|2  |rowRanges_X_S | 12.669| 12.8815| 13.33917| 13.122| 13.3685| 26.214|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.333439| 1.318003| 1.330986| 1.316809| 1.318588| 2.060849|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791971 95.8    3205452 171.2  3205452 171.2
Vcells 3357342 25.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1791965 95.8    3205452 171.2  3205452 171.2
Vcells 3367425 25.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.023392| 0.0262555| 0.0290283| 0.0284835| 0.0308975| 0.049153|
|2  |colRanges(X, rows, cols) | 0.034274| 0.0406240| 0.0432688| 0.0428355| 0.0447455| 0.091805|
|3  |colRanges(X[rows, cols]) | 0.040020| 0.0438870| 0.0476148| 0.0465595| 0.0494505| 0.074723|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colRanges(X, rows, cols) | 1.465202| 1.547257| 1.490571| 1.503871| 1.448192| 1.867740|
|3  |colRanges(X[rows, cols]) | 1.710841| 1.671536| 1.640288| 1.634613| 1.600469| 1.520212|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.026365| 0.0282695| 0.0295425| 0.0295595| 0.0303535| 0.034965|
|2  |rowRanges(X, cols, rows) | 0.034574| 0.0388460| 0.0402038| 0.0399540| 0.0411360| 0.063977|
|3  |rowRanges(X[cols, rows]) | 0.043652| 0.0456730| 0.0473147| 0.0471560| 0.0483010| 0.057706|


|   |expr                     |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges(X, cols, rows) | 1.31136| 1.374131| 1.360880| 1.351647| 1.355231| 1.829744|
|3  |rowRanges(X[cols, rows]) | 1.65568| 1.615628| 1.601578| 1.595291| 1.591283| 1.650393|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+10x1000 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,10x1000,benchmark.png)
![](figures/rowRanges_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colRanges_X_S | 23.392| 26.2555| 29.02832| 28.4835| 30.8975| 49.153|
|2  |rowRanges_X_S | 26.365| 28.2695| 29.54252| 29.5595| 30.3535| 34.965|


|   |expr          |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowRanges_X_S | 1.127095| 1.076708| 1.017714| 1.037776| 0.9823934| 0.7113503|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792080 95.8    3205452 171.2  3205452 171.2
Vcells 3402740 26.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792074 95.8    3205452 171.2  3205452 171.2
Vcells 3502823 26.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.116057| 0.1306755| 0.1386999| 0.1403015| 0.1422580| 0.302152|
|2  |colRanges(X, rows, cols) | 0.150941| 0.1676485| 0.1803555| 0.1849160| 0.1890065| 0.286077|
|3  |colRanges(X[rows, cols]) | 0.267169| 0.2955360| 0.3588076| 0.3210480| 0.3317150| 2.703065|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colRanges(X, rows, cols) | 1.300576| 1.282938| 1.300329| 1.317990| 1.328618| 0.9467983|
|3  |colRanges(X[rows, cols]) | 2.302050| 2.261602| 2.586935| 2.288272| 2.331784| 8.9460437|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowRanges_X_S            | 0.128605| 0.144390| 0.1503204| 0.1492180| 0.1545145| 0.199481|
|2  |rowRanges(X, cols, rows) | 0.164900| 0.186868| 0.1927305| 0.1892810| 0.1967190| 0.259060|
|3  |rowRanges(X[cols, rows]) | 0.291605| 0.325157| 0.3892287| 0.3353025| 0.3479730| 2.721898|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowRanges(X, cols, rows) | 1.282221| 1.294189| 1.282131| 1.268486| 1.273143|  1.29867|
|3  |rowRanges(X[cols, rows]) | 2.267447| 2.251936| 2.589326| 2.247065| 2.252041| 13.64490|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+100x1000 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,100x1000,benchmark.png)
![](figures/rowRanges_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colRanges_X_S | 116.057| 130.6755| 138.6999| 140.3015| 142.2580| 302.152|
|2  |rowRanges_X_S | 128.605| 144.3900| 150.3204| 149.2180| 154.5145| 199.481|


|   |expr          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowRanges_X_S | 1.108119| 1.104951| 1.083782| 1.063552| 1.086157| 0.6602008|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792187 95.8    3205452 171.2  3205452 171.2
Vcells 3402811 26.0    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colRanges_X_S = colRanges(X_S, na.rm = FALSE), `colRanges(X, rows, cols)` = colRanges(X, 
+     rows = rows, cols = cols, na.rm = FALSE), `colRanges(X[rows, cols])` = colRanges(X[rows, cols], 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1792181 95.8    3205452 171.2  3205452 171.2
Vcells 3502894 26.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowRanges_X_S = rowRanges(X_S, na.rm = FALSE), `rowRanges(X, cols, rows)` = rowRanges(X, 
+     rows = cols, cols = rows, na.rm = FALSE), `rowRanges(X[cols, rows])` = rowRanges(X[cols, rows], 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colRanges_X_S            | 0.076785| 0.0844875| 0.0865941| 0.0857580| 0.0882695| 0.106698|
|2  |colRanges(X, rows, cols) | 0.106637| 0.1176745| 0.1209708| 0.1182275| 0.1226265| 0.231832|
|3  |colRanges(X[rows, cols]) | 0.238814| 0.2600230| 0.2899442| 0.2628240| 0.2708500| 2.635922|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colRanges_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colRanges(X, rows, cols) | 1.388774| 1.392804| 1.396986| 1.378618| 1.389228|  2.172787|
|3  |colRanges(X[rows, cols]) | 3.110165| 3.077650| 3.348312| 3.064717| 3.068444| 24.704512|
_Table: Benchmarking of rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowRanges_X_S            | 0.095366| 0.1086525| 0.1153290| 0.1101100| 0.1136335|   0.22115|
|2  |rowRanges(X, cols, rows) | 0.124390| 0.1424280| 0.1486441| 0.1465550| 0.1522400|   0.24589|
|3  |rowRanges(X[cols, rows]) | 0.250098| 0.2794590| 1.7552005| 0.2925695| 0.3039445| 143.14776|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowRanges_X_S            | 1.000000| 1.000000|  1.00000| 1.000000| 1.000000|   1.00000|
|2  |rowRanges(X, cols, rows) | 1.304343| 1.310858|  1.28887| 1.330987| 1.339746|   1.11187|
|3  |rowRanges(X[cols, rows]) | 2.622507| 2.572044| 15.21908| 2.657066| 2.674779| 647.28807|
_Figure: Benchmarking of colRanges_X_S(), colRanges(X, rows, cols)() and colRanges(X[rows, cols])() on double+1000x100 data  as well as rowRanges_X_S(), rowRanges(X, cols, rows)() and rowRanges(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges_X_S,double,1000x100,benchmark.png)
![](figures/rowRanges_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |    min|       lq|      mean|  median|       uq|     max|
|:--|:-------------|------:|--------:|---------:|-------:|--------:|-------:|
|1  |colRanges_X_S | 76.785|  84.4875|  86.59414|  85.758|  88.2695| 106.698|
|2  |rowRanges_X_S | 95.366| 108.6525| 115.32896| 110.110| 113.6335| 221.150|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colRanges_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowRanges_X_S | 1.241987| 1.286019| 1.331833| 1.283962| 1.287347| 2.072672|
_Figure: Benchmarking of colRanges_X_S() and rowRanges_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_X_S_vs_rowRanges_X_S,double,1000x100,benchmark.png)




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
Total processing time was 14.76 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRowRanges_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:18:13 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



