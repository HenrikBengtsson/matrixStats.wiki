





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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567882 83.8    2637877 140.9  2637877 140.9
Vcells 2764075 21.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566586 83.7    2637877 140.9  2637877 140.9
Vcells 2761652 21.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.001282| 0.0014395| 0.0017819| 0.0015805| 0.0016710| 0.017308|
|2  |colCumprods(X, rows, cols) | 0.001519| 0.0017305| 0.0018732| 0.0018160| 0.0019445| 0.004429|
|3  |colCumprods(X[rows, cols]) | 0.002096| 0.0023435| 0.0025443| 0.0024525| 0.0025350| 0.009781|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.184867| 1.202154| 1.051242| 1.149004| 1.163674| 0.2558932|
|3  |colCumprods(X[rows, cols]) | 1.634945| 1.627996| 1.427851| 1.551724| 1.517056| 0.5651144|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.001342| 0.0014995| 0.0017275| 0.0015730| 0.001719| 0.013301|
|2  |rowCumprods(X, cols, rows) | 0.001585| 0.0017800| 0.0019294| 0.0018635| 0.002015| 0.003647|
|3  |rowCumprods(X[cols, rows]) | 0.002091| 0.0023915| 0.0025754| 0.0025010| 0.002675| 0.007064|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X, cols, rows) | 1.181073| 1.187062| 1.116843| 1.184679| 1.172193| 0.2741899|
|3  |rowCumprods(X[cols, rows]) | 1.558122| 1.594865| 1.490793| 1.589956| 1.556137| 0.5310879|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCumprods_X_S | 1.342| 1.4995| 1.72753| 1.5730| 1.719| 13.301|
|1  |colCumprods_X_S | 1.282| 1.4395| 1.78193| 1.5805| 1.671| 17.308|


|   |expr            |       min|        lq|    mean|   median|        uq|      max|
|:--|:---------------|---------:|---------:|-------:|--------:|---------:|--------:|
|2  |rowCumprods_X_S | 1.0000000| 1.0000000| 1.00000| 1.000000| 1.0000000| 1.000000|
|1  |colCumprods_X_S | 0.9552906| 0.9599867| 1.03149| 1.004768| 0.9720768| 1.301255|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1565134 83.6    2637877 140.9  2637877 140.9
Vcells 2430343 18.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1565128 83.6    2637877 140.9  2637877 140.9
Vcells 2435426 18.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.012395| 0.0131570| 0.0149138| 0.0140860| 0.0160140| 0.031408|
|2  |colCumprods(X, rows, cols) | 0.015118| 0.0159130| 0.0176948| 0.0170310| 0.0188895| 0.028587|
|3  |colCumprods(X[rows, cols]) | 0.027349| 0.0291605| 0.0315897| 0.0308565| 0.0341425| 0.038487|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.219685| 1.209470| 1.186470| 1.209073| 1.179562| 0.9101821|
|3  |colCumprods(X[rows, cols]) | 2.206454| 2.216349| 2.118145| 2.190579| 2.132041| 1.2253884|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.014917| 0.0154660| 0.0162504| 0.0160595| 0.0167615| 0.019639|
|2  |rowCumprods(X, cols, rows) | 0.017691| 0.0184615| 0.0197970| 0.0191650| 0.0200985| 0.038154|
|3  |rowCumprods(X[cols, rows]) | 0.029928| 0.0306120| 0.0323095| 0.0319195| 0.0332880| 0.045297|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.185962| 1.193683| 1.218246| 1.193375| 1.199087| 1.942767|
|3  |rowCumprods(X[cols, rows]) | 2.006302| 1.979310| 1.988221| 1.987577| 1.985980| 2.306482|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|------:|
|1  |colCumprods_X_S | 12.395| 13.157| 14.91383| 14.0860| 16.0140| 31.408|
|2  |rowCumprods_X_S | 14.917| 15.466| 16.25044| 16.0595| 16.7615| 19.639|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.203469| 1.175496| 1.089622| 1.140104| 1.046678| 0.6252866|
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
Ncells 1566529 83.7    2637877 140.9  2637877 140.9
Vcells 2434778 18.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566523 83.7    2637877 140.9  2637877 140.9
Vcells 2439861 18.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.012330| 0.0125455| 0.0129860| 0.0130340| 0.0132845| 0.015055|
|2  |colCumprods(X, rows, cols) | 0.015604| 0.0157880| 0.0163403| 0.0162615| 0.0167120| 0.019902|
|3  |colCumprods(X[rows, cols]) | 0.027892| 0.0284110| 0.0296780| 0.0294430| 0.0298705| 0.046511|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.265531| 1.258459| 1.258301| 1.247622| 1.258007| 1.321953|
|3  |colCumprods(X[rows, cols]) | 2.262125| 2.264637| 2.285383| 2.258938| 2.248523| 3.089405|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.015872| 0.0161735| 0.0204739| 0.016503| 0.028061| 0.033036|
|2  |rowCumprods(X, cols, rows) | 0.020565| 0.0209945| 0.0273996| 0.021590| 0.039667| 0.044300|
|3  |rowCumprods(X[cols, rows]) | 0.030989| 0.0316225| 0.0419760| 0.032486| 0.058616| 0.072204|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.295678| 1.298080| 1.338270| 1.308247| 1.413599| 1.340961|
|3  |rowCumprods(X[cols, rows]) | 1.952432| 1.955205| 2.050219| 1.968491| 2.088878| 2.185616|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean| median|      uq|    max|
|:--|:---------------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCumprods_X_S | 12.330| 12.5455| 12.98603| 13.034| 13.2845| 15.055|
|2  |rowCumprods_X_S | 15.872| 16.1735| 20.47390| 16.503| 28.0610| 33.036|


|   |expr            |      min|       lq|    mean|  median|       uq|      max|
|:--|:---------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.287267| 1.289187| 1.57661| 1.26615| 2.112311| 2.194354|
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
Ncells 1566640 83.7    2637877 140.9  2637877 140.9
Vcells 2435568 18.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566634 83.7    2637877 140.9  2637877 140.9
Vcells 2440651 18.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.013562| 0.0140750| 0.0148293| 0.0147145| 0.0153045| 0.019572|
|2  |colCumprods(X, rows, cols) | 0.018676| 0.0190860| 0.0203011| 0.0196725| 0.0207715| 0.041954|
|3  |colCumprods(X[rows, cols]) | 0.028571| 0.0291395| 0.0307009| 0.0303270| 0.0319795| 0.042510|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.377083| 1.356021| 1.368985| 1.336947| 1.357215| 2.143572|
|3  |colCumprods(X[rows, cols]) | 2.106695| 2.070302| 2.070284| 2.061028| 2.089549| 2.171980|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.013641| 0.014072| 0.0149880| 0.014451| 0.015360| 0.027364|
|2  |rowCumprods(X, cols, rows) | 0.016817| 0.017328| 0.0182804| 0.017873| 0.018747| 0.039260|
|3  |rowCumprods(X[cols, rows]) | 0.029329| 0.029962| 0.0313930| 0.030444| 0.032445| 0.045773|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.232827| 1.231381| 1.219674| 1.236800| 1.220508| 1.434732|
|3  |rowCumprods(X[cols, rows]) | 2.150062| 2.129193| 2.094552| 2.106705| 2.112305| 1.672745|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCumprods_X_S | 13.641| 14.072| 14.98795| 14.4510| 15.3600| 27.364|
|1  |colCumprods_X_S | 13.562| 14.075| 14.82932| 14.7145| 15.3045| 19.572|


|   |expr            |       min|       lq|      mean|   median|        uq|       max|
|:--|:---------------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCumprods_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods_X_S | 0.9942086| 1.000213| 0.9894162| 1.018234| 0.9963867| 0.7152463|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566749 83.7    2637877 140.9  2637877 140.9
Vcells 2458173 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566743 83.7    2637877 140.9  2637877 140.9
Vcells 2508256 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.101783| 0.1090925| 0.1327959| 0.1095100| 0.1133260| 1.994357|
|2  |colCumprods(X, rows, cols) | 0.130011| 0.1391465| 0.1642927| 0.1400940| 0.1444770| 2.005887|
|3  |colCumprods(X[rows, cols]) | 0.255018| 0.2723185| 0.2801163| 0.2749365| 0.2831815| 0.364856|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.277335| 1.275491| 1.237183| 1.279280| 1.274880| 1.0057813|
|3  |colCumprods(X[rows, cols]) | 2.505507| 2.496217| 2.109375| 2.510606| 2.498822| 0.1829442|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.117188| 0.1253935| 0.1279608| 0.1258795| 0.1302295| 0.153164|
|2  |rowCumprods(X, cols, rows) | 0.143517| 0.1531080| 0.1756394| 0.1536520| 0.1591825| 2.039103|
|3  |rowCumprods(X[cols, rows]) | 0.255431| 0.2740265| 0.3026108| 0.2848450| 0.2902470| 2.120806|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |rowCumprods(X, cols, rows) | 1.224673| 1.221020| 1.372603| 1.220628| 1.222323| 13.31320|
|3  |rowCumprods(X[cols, rows]) | 2.179669| 2.185333| 2.364870| 2.262839| 2.228735| 13.84663|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 101.783| 109.0925| 132.7959| 109.5100| 113.3260| 1994.357|
|2  |rowCumprods_X_S | 117.188| 125.3935| 127.9608| 125.8795| 130.2295|  153.164|


|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.151351| 1.149424| 0.9635905| 1.149479| 1.149158| 0.0767987|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566856 83.7    2637877 140.9  2637877 140.9
Vcells 2458886 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566850 83.7    2637877 140.9  2637877 140.9
Vcells 2508969 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.107971| 0.1084505| 0.1306934| 0.1121105| 0.1126695| 1.917782|
|2  |colCumprods(X, rows, cols) | 0.134163| 0.1346730| 0.1402578| 0.1357205| 0.1395350| 0.205131|
|3  |colCumprods(X[rows, cols]) | 0.262870| 0.2664295| 0.2947444| 0.2729855| 0.2786480| 2.136664|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.242584| 1.241792| 1.073182| 1.210596| 1.238445| 0.1069626|
|3  |colCumprods(X[rows, cols]) | 2.434635| 2.456692| 2.255236| 2.434968| 2.473145| 1.1141329|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.112261| 0.1321330| 0.1333843| 0.132884| 0.1371745| 0.164171|
|2  |rowCumprods(X, cols, rows) | 0.143061| 0.1634130| 0.1646826| 0.163969| 0.1688555| 0.227149|
|3  |rowCumprods(X[cols, rows]) | 0.271207| 0.3021565| 0.3493974| 0.311293| 0.3223840| 2.146413|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowCumprods(X, cols, rows) | 1.274361| 1.236731| 1.234647| 1.233926| 1.230954|  1.383612|
|3  |rowCumprods(X[cols, rows]) | 2.415861| 2.286760| 2.619479| 2.342592| 2.350174| 13.074252|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on integer+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,integer,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 107.971| 108.4505| 130.6934| 112.1105| 112.6695| 1917.782|
|2  |rowCumprods_X_S | 112.261| 132.1330| 133.3843| 132.8840| 137.1745|  164.171|


|   |expr            |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colCumprods_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods_X_S | 1.039733| 1.218371| 1.02059| 1.185295| 1.217494| 0.0856046|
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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566973 83.7    2637877 140.9  2637877 140.9
Vcells 2549935 19.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1566958 83.7    2637877 140.9  2637877 140.9
Vcells 2550103 19.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|      mean|    median|       uq|      max|
|:--|:--------------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumprods_X_S            | 0.001151| 0.001332| 0.0015572| 0.0014650| 0.001568| 0.010213|
|2  |colCumprods(X, rows, cols) | 0.001508| 0.001688| 0.0019863| 0.0017880| 0.001889| 0.015058|
|3  |colCumprods(X[rows, cols]) | 0.002027| 0.002262| 0.0024730| 0.0023935| 0.002510| 0.005923|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.310165| 1.267267| 1.275556| 1.220478| 1.204719| 1.4743954|
|3  |colCumprods(X[rows, cols]) | 1.761077| 1.698198| 1.588114| 1.633788| 1.600765| 0.5799471|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.001235| 0.0014270| 0.0017799| 0.0015515| 0.0016740| 0.018501|
|2  |rowCumprods(X, cols, rows) | 0.001459| 0.0017085| 0.0018541| 0.0018020| 0.0018945| 0.003570|
|3  |rowCumprods(X[cols, rows]) | 0.002077| 0.0023230| 0.0025410| 0.0024830| 0.0025960| 0.008736|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods(X, cols, rows) | 1.181377| 1.197267| 1.041653| 1.161457| 1.131720| 0.1929625|
|3  |rowCumprods(X[cols, rows]) | 1.681781| 1.627891| 1.427556| 1.600387| 1.550777| 0.4721907|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x10,benchmark.png)
![](figures/rowCumprods_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|    lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|-----:|-------:|------:|-----:|------:|
|1  |colCumprods_X_S | 1.151| 1.332| 1.55718| 1.4650| 1.568| 10.213|
|2  |rowCumprods_X_S | 1.235| 1.427| 1.77993| 1.5515| 1.674| 18.501|


|   |expr            |     min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods_X_S | 1.07298| 1.071321| 1.143047| 1.059044| 1.067602| 1.811515|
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
Ncells 1567072 83.7    2637877 140.9  2637877 140.9
Vcells 2555831 19.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567066 83.7    2637877 140.9  2637877 140.9
Vcells 2565914 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.006593| 0.0071375| 0.0082540| 0.0073645| 0.0078325| 0.024456|
|2  |colCumprods(X, rows, cols) | 0.009381| 0.0100520| 0.0115874| 0.0103260| 0.0110670| 0.023156|
|3  |colCumprods(X[rows, cols]) | 0.021922| 0.0224990| 0.0247242| 0.0233590| 0.0249355| 0.039735|


|   |expr                       |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colCumprods(X, rows, cols) | 1.422873| 1.408336| 1.403843| 1.402132| 1.412959| 0.9468433|
|3  |colCumprods(X[rows, cols]) | 3.325042| 3.152224| 2.995404| 3.171838| 3.183594| 1.6247547|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|   median|       uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 0.005958| 0.0063520| 0.0068859| 0.006638| 0.006846| 0.014278|
|2  |rowCumprods(X, cols, rows) | 0.008187| 0.0088045| 0.0095215| 0.009202| 0.009538| 0.027118|
|3  |rowCumprods(X[cols, rows]) | 0.021209| 0.0218640| 0.0228629| 0.022570| 0.023126| 0.035606|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.374119| 1.386099| 1.382752| 1.386261| 1.393222| 1.899286|
|3  |rowCumprods(X[cols, rows]) | 3.559752| 3.442066| 3.320248| 3.400120| 3.378031| 2.493767|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x100,benchmark.png)
![](figures/rowCumprods_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|     uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowCumprods_X_S | 5.958| 6.3520| 6.88589| 6.6380| 6.8460| 14.278|
|1  |colCumprods_X_S | 6.593| 7.1375| 8.25405| 7.3645| 7.8325| 24.456|


|   |expr            |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.106579| 1.123662| 1.19869| 1.109446| 1.144099| 1.712845|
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
Ncells 1567177 83.7    2637877 140.9  2637877 140.9
Vcells 2557180 19.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567171 83.7    2637877 140.9  2637877 140.9
Vcells 2567263 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.010431| 0.0108455| 0.0115205| 0.0112330| 0.0116660| 0.017505|
|2  |colCumprods(X, rows, cols) | 0.011889| 0.0122725| 0.0129869| 0.0125075| 0.0132545| 0.026105|
|3  |colCumprods(X[rows, cols]) | 0.026932| 0.0273705| 0.0289385| 0.0283370| 0.0296820| 0.049329|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.139776| 1.131575| 1.127285| 1.113460| 1.136165| 1.491288|
|3  |colCumprods(X[rows, cols]) | 2.581919| 2.523673| 2.511918| 2.522657| 2.544317| 2.817995|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.009164| 0.0096310| 0.0100413| 0.0098995| 0.0102395| 0.013104|
|2  |rowCumprods(X, cols, rows) | 0.014134| 0.0148435| 0.0156795| 0.0152605| 0.0157830| 0.036050|
|3  |rowCumprods(X[cols, rows]) | 0.025381| 0.0266220| 0.0279714| 0.0271595| 0.0282335| 0.040433|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.542340| 1.541221| 1.561509| 1.541543| 1.541384| 2.751068|
|3  |rowCumprods(X[cols, rows]) | 2.769642| 2.764199| 2.785644| 2.743522| 2.757312| 3.085546|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x10 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x10,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCumprods_X_S |  9.164|  9.6310| 10.04127|  9.8995| 10.2395| 13.104|
|1  |colCumprods_X_S | 10.431| 10.8455| 11.52048| 11.2330| 11.6660| 17.505|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.138258| 1.126103| 1.147313| 1.134704| 1.139313| 1.335852|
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
Ncells 1567288 83.8    2637877 140.9  2637877 140.9
Vcells 2557255 19.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567282 83.8    2637877 140.9  2637877 140.9
Vcells 2567338 19.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.007484| 0.0078095| 0.0084749| 0.0081205| 0.0084960| 0.018307|
|2  |colCumprods(X, rows, cols) | 0.010849| 0.0112800| 0.0123542| 0.0117535| 0.0122255| 0.032963|
|3  |colCumprods(X[rows, cols]) | 0.023585| 0.0243285| 0.0255300| 0.0247915| 0.0256480| 0.038398|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.449626| 1.444395| 1.457733| 1.447386| 1.438971| 1.800568|
|3  |colCumprods(X[rows, cols]) | 3.151390| 3.115244| 3.012405| 3.052952| 3.018832| 2.097449|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|       lq|     mean|    median|        uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.005084| 0.005626| 0.005984| 0.0058170| 0.0061690| 0.009330|
|2  |rowCumprods(X, cols, rows) | 0.008240| 0.008732| 0.009310| 0.0089805| 0.0093615| 0.027094|
|3  |rowCumprods(X[cols, rows]) | 0.021509| 0.022190| 0.023656| 0.0230245| 0.0235335| 0.038071|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.620771| 1.552080| 1.555802| 1.543837| 1.517507| 2.903966|
|3  |rowCumprods(X[cols, rows]) | 4.230724| 3.944188| 3.953177| 3.958140| 3.814800| 4.080493|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+10x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,10x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |   min|     lq|    mean| median|    uq|    max|
|:--|:---------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowCumprods_X_S | 5.084| 5.6260| 5.98405| 5.8170| 6.169|  9.330|
|1  |colCumprods_X_S | 7.484| 7.8095| 8.47494| 8.1205| 8.496| 18.307|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods_X_S | 1.472069| 1.388109| 1.416255| 1.395995| 1.377209| 1.962165|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567397 83.8    2637877 140.9  2637877 140.9
Vcells 2602654 19.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567391 83.8    2637877 140.9  2637877 140.9
Vcells 2702737 20.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.055525| 0.0579015| 0.0828383| 0.0614105| 0.0662035| 1.939986|
|2  |colCumprods(X, rows, cols) | 0.084219| 0.0865545| 0.1154755| 0.0884930| 0.1005900| 2.032449|
|3  |colCumprods(X[rows, cols]) | 0.236537| 0.2447380| 0.3250916| 0.2511025| 0.2619420| 2.261377|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colCumprods(X, rows, cols) | 1.516776| 1.494858| 1.393987| 1.441008| 1.519406| 1.047662|
|3  |colCumprods(X[rows, cols]) | 4.260009| 4.226799| 3.924413| 4.088918| 3.956619| 1.165667|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.040713| 0.0440960| 0.0677218| 0.0459245| 0.0544665| 1.904038|
|2  |rowCumprods(X, cols, rows) | 0.069609| 0.0718100| 0.0940335| 0.0725195| 0.0741365| 1.952503|
|3  |rowCumprods(X[cols, rows]) | 0.233823| 0.2420665| 0.3242289| 0.2445405| 0.2496325| 2.154120|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.709749| 1.628492| 1.388527| 1.579103| 1.361139| 1.025454|
|3  |rowCumprods(X[cols, rows]) | 5.743202| 5.489534| 4.787662| 5.324838| 4.583230| 1.131343|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+100x1000 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,100x1000,benchmark.png)
![](figures/rowCumprods_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|      lq|     mean|  median|      uq|      max|
|:--|:---------------|------:|-------:|--------:|-------:|-------:|--------:|
|2  |rowCumprods_X_S | 40.713| 44.0960| 67.72177| 45.9245| 54.4665| 1904.038|
|1  |colCumprods_X_S | 55.525| 57.9015| 82.83828| 61.4105| 66.2035| 1939.986|


|   |expr            |      min|       lq|     mean|   median|      uq|     max|
|:--|:---------------|--------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|1  |colCumprods_X_S | 1.363815| 1.313078| 1.223215| 1.337206| 1.21549| 1.01888|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567504 83.8    2637877 140.9  2637877 140.9
Vcells 2602725 19.9    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumprods_X_S = colCumprods(X_S), `colCumprods(X, rows, cols)` = colCumprods(X, 
+     rows = rows, cols = cols), `colCumprods(X[rows, cols])` = colCumprods(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567498 83.8    2637877 140.9  2637877 140.9
Vcells 2702808 20.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumprods_X_S = rowCumprods(X_S), `rowCumprods(X, cols, rows)` = rowCumprods(X, 
+     rows = cols, cols = rows), `rowCumprods(X[cols, rows])` = rowCumprods(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods_X_S            | 0.087080| 0.0902080| 0.0944990| 0.0913640| 0.0987385| 0.118061|
|2  |colCumprods(X, rows, cols) | 0.095616| 0.0965180| 0.1256690| 0.0997305| 0.1009025| 2.386074|
|3  |colCumprods(X[rows, cols]) | 0.270371| 0.2779835| 0.3654625| 0.2836645| 0.2929950| 2.222235|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |colCumprods(X, rows, cols) | 1.098025| 1.069950| 1.329845| 1.091573| 1.021916| 20.21052|
|3  |colCumprods(X[rows, cols]) | 3.104858| 3.081584| 3.867370| 3.104773| 2.967383| 18.82277|
_Table: Benchmarking of rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                       |      min|        lq|      mean|    median|        uq|      max|
|:--|:--------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods_X_S            | 0.065048| 0.0684380| 0.0922120| 0.0720630| 0.0771435| 1.915732|
|2  |rowCumprods(X, cols, rows) | 0.095079| 0.0983955| 0.1579075| 0.0999625| 0.1023515| 1.997872|
|3  |rowCumprods(X[cols, rows]) | 0.247561| 0.2550370| 0.3011898| 0.2584130| 0.2658675| 2.165515|


|   |expr                       |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumprods(X, cols, rows) | 1.461674| 1.437732| 1.712441| 1.387154| 1.326768| 1.042877|
|3  |rowCumprods(X[cols, rows]) | 3.805820| 3.726541| 3.266277| 3.585932| 3.446402| 1.130385|
_Figure: Benchmarking of colCumprods_X_S(), colCumprods(X, rows, cols)() and colCumprods(X[rows, cols])() on double+1000x100 data  as well as rowCumprods_X_S(), rowCumprods(X, cols, rows)() and rowCumprods(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods_X_S,double,1000x100,benchmark.png)
![](figures/rowCumprods_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |    min|     lq|     mean| median|      uq|      max|
|:--|:---------------|------:|------:|--------:|------:|-------:|--------:|
|2  |rowCumprods_X_S | 65.048| 68.438| 92.21196| 72.063| 77.1435| 1915.732|
|1  |colCumprods_X_S | 87.080| 90.208| 94.49897| 91.364| 98.7385|  118.061|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumprods_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumprods_X_S | 1.338704| 1.318098| 1.024802| 1.267835| 1.279933| 0.0616271|
_Figure: Benchmarking of colCumprods_X_S() and rowCumprods_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_X_S_vs_rowCumprods_X_S,double,1000x100,benchmark.png)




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
Total processing time was 13.27 secs.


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
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:07:34 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



