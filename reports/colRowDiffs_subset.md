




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3142447 167.9    4823098 257.6  4823098 257.6
Vcells 5938242  45.4   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141011 167.8    4823098 257.6  4823098 257.6
Vcells 5934254  45.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.001089| 0.0013515| 0.0023544| 0.0013925| 0.0015175| 0.093010|
|2  |colDiffs(X, rows, cols) | 0.001325| 0.0015480| 0.0016889| 0.0016275| 0.0017545| 0.003073|
|3  |colDiffs(X[rows, cols]) | 0.001573| 0.0020715| 0.0022632| 0.0021660| 0.0023115| 0.008166|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.216713| 1.145394| 0.7173366| 1.168761| 1.156178| 0.0330395|
|3  |colDiffs(X[rows, cols]) | 1.444444| 1.532741| 0.9612681| 1.555476| 1.523229| 0.0877970|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.001095| 0.0013290| 0.0014415| 0.0014035| 0.0014905| 0.003039|
|2  |rowDiffs(X, cols, rows) | 0.001311| 0.0015795| 0.0026400| 0.0016475| 0.0017525| 0.095205|
|3  |rowDiffs(X[cols, rows]) | 0.001613| 0.0020535| 0.0022214| 0.0021645| 0.0022960| 0.005727|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X, cols, rows) | 1.197260| 1.188488| 1.831407| 1.173851| 1.175780| 31.327739|
|3  |rowDiffs(X[cols, rows]) | 1.473059| 1.545147| 1.541033| 1.542216| 1.540423|  1.884502|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 1.089| 1.3515| 2.35439| 1.3925| 1.5175| 93.010|
|2  |rowDiffs_X_S | 1.095| 1.3290| 1.44152| 1.4035| 1.4905|  3.039|


|   |expr         |     min|        lq|     mean|   median|        uq|       max|
|:--|:------------|-------:|---------:|--------:|--------:|---------:|---------:|
|1  |colDiffs_X_S | 1.00000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs_X_S | 1.00551| 0.9833518| 0.612269| 1.007899| 0.9822076| 0.0326739|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3139682 167.7    4823098 257.6  4823098 257.6
Vcells 5603165  42.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3139676 167.7    4823098 257.6  4823098 257.6
Vcells 5608248  42.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.005160| 0.0054730| 0.0058436| 0.0056810| 0.0058630| 0.012441|
|2  |colDiffs(X, rows, cols) | 0.008630| 0.0089355| 0.0093604| 0.0090775| 0.0093315| 0.015117|
|3  |colDiffs(X[rows, cols]) | 0.012781| 0.0131410| 0.0143446| 0.0133760| 0.0136490| 0.054577|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.672481| 1.632651| 1.601807| 1.597870| 1.591591| 1.215095|
|3  |colDiffs(X[rows, cols]) | 2.476938| 2.401060| 2.454736| 2.354515| 2.327989| 4.386866|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.005136| 0.0054445| 0.0057142| 0.0055655| 0.0058260| 0.009119|
|2  |rowDiffs(X, cols, rows) | 0.008072| 0.0084355| 0.0087847| 0.0086045| 0.0088230| 0.014074|
|3  |rowDiffs(X[cols, rows]) | 0.012730| 0.0130490| 0.0139156| 0.0132485| 0.0134735| 0.055953|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.571651| 1.549362| 1.537342| 1.546043| 1.514418| 1.543371|
|3  |rowDiffs(X[cols, rows]) | 2.478583| 2.396731| 2.435249| 2.380469| 2.312650| 6.135870|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|    uq|    max|
|:--|:------------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowDiffs_X_S | 5.136| 5.4445| 5.71422| 5.5655| 5.826|  9.119|
|1  |colDiffs_X_S | 5.160| 5.4730| 5.84363| 5.6810| 5.863| 12.441|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.004673| 1.005235| 1.022647| 1.020753| 1.006351| 1.364294|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140435 167.8    4823098 257.6  4823098 257.6
Vcells 5607245  42.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140429 167.8    4823098 257.6  4823098 257.6
Vcells 5612328  42.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.005179| 0.005448| 0.0057959| 0.0055640| 0.0056705| 0.010219|
|2  |colDiffs(X, rows, cols) | 0.008971| 0.009249| 0.0097992| 0.0093830| 0.0095435| 0.039367|
|3  |colDiffs(X[rows, cols]) | 0.012504| 0.012827| 0.0132287| 0.0129955| 0.0132610| 0.018247|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.732188| 1.697687| 1.690712| 1.686377| 1.683009| 3.852334|
|3  |colDiffs(X[rows, cols]) | 2.414366| 2.354442| 2.282405| 2.335640| 2.338595| 1.785595|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.005472| 0.0058065| 0.0063081| 0.0059250| 0.0060485| 0.035991|
|2  |rowDiffs(X, cols, rows) | 0.009503| 0.0099085| 0.0103593| 0.0100135| 0.0102475| 0.024092|
|3  |rowDiffs(X[cols, rows]) | 0.013838| 0.0141970| 0.0147313| 0.0144210| 0.0147425| 0.020815|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 1.736659| 1.706450| 1.642205| 1.690042| 1.694222| 0.6693896|
|3  |rowDiffs(X[cols, rows]) | 2.528874| 2.445019| 2.335284| 2.433924| 2.437381| 0.5783390|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 5.179| 5.4480| 5.79593|  5.564| 5.6705| 10.219|
|2  |rowDiffs_X_S | 5.472| 5.8065| 6.30814|  5.925| 6.0485| 35.991|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.056575| 1.065804| 1.088374| 1.064881| 1.066661| 3.521969|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140641 167.8    4823098 257.6  4823098 257.6
Vcells 5608061  42.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140635 167.8    4823098 257.6  4823098 257.6
Vcells 5613144  42.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.004879| 0.0052305| 0.0059311| 0.0053680| 0.0055985| 0.040562|
|2  |colDiffs(X, rows, cols) | 0.008564| 0.0089180| 0.0094419| 0.0090875| 0.0093395| 0.022274|
|3  |colDiffs(X[rows, cols]) | 0.013438| 0.0138885| 0.0143995| 0.0141140| 0.0143865| 0.020846|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.755278| 1.705000| 1.591917| 1.692902| 1.668215| 0.5491347|
|3  |colDiffs(X[rows, cols]) | 2.754253| 2.655291| 2.427786| 2.629285| 2.569706| 0.5139293|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowDiffs_X_S            | 0.004715| 0.0049815| 0.0057290| 0.0051590| 0.005346| 0.034869|
|2  |rowDiffs(X, cols, rows) | 0.007586| 0.0079130| 0.0082491| 0.0081250| 0.008300| 0.011777|
|3  |rowDiffs(X[cols, rows]) | 0.011812| 0.0123665| 0.0129479| 0.0125755| 0.012789| 0.025235|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 1.608908| 1.588477| 1.439890| 1.574918| 1.552563| 0.3377499|
|3  |rowDiffs(X[cols, rows]) | 2.505196| 2.482485| 2.260075| 2.437585| 2.392256| 0.7237087|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 4.715| 4.9815| 5.72896|  5.159| 5.3460| 34.869|
|1  |colDiffs_X_S | 4.879| 5.2305| 5.93114|  5.368| 5.5985| 40.562|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.034783| 1.049985| 1.035291| 1.040512| 1.047232| 1.163268|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140840 167.8    4823098 257.6  4823098 257.6
Vcells 5630711  43.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3140834 167.8    4823098 257.6  4823098 257.6
Vcells 5680794  43.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.040161| 0.0405585| 0.0416192| 0.0412440| 0.0421990| 0.050467|
|2  |colDiffs(X, rows, cols) | 0.074655| 0.0750995| 0.0771083| 0.0768070| 0.0788350| 0.091437|
|3  |colDiffs(X[rows, cols]) | 0.110403| 0.1115660| 0.1156942| 0.1139765| 0.1170285| 0.189416|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.858893| 1.851634| 1.852710| 1.862259| 1.868172| 1.811818|
|3  |colDiffs(X[rows, cols]) | 2.749010| 2.750743| 2.779827| 2.763469| 2.773253| 3.753264|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.040319| 0.0415510| 0.0446961| 0.0425655| 0.0436765| 0.101510|
|2  |rowDiffs(X, cols, rows) | 0.069210| 0.0711550| 0.0774193| 0.0733060| 0.0752480| 0.173100|
|3  |rowDiffs(X[cols, rows]) | 0.102976| 0.1063005| 0.1119055| 0.1088560| 0.1112855| 0.165501|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.716560| 1.712474| 1.732126| 1.722193| 1.722849| 1.705251|
|3  |rowDiffs(X[cols, rows]) | 2.554032| 2.558314| 2.503695| 2.557376| 2.547949| 1.630391|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,integer,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|      uq|     max|
|:--|:------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colDiffs_X_S | 40.161| 40.5585| 41.61922| 41.2440| 42.1990|  50.467|
|2  |rowDiffs_X_S | 40.319| 41.5510| 44.69613| 42.5655| 43.6765| 101.510|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 1.003934| 1.024471| 1.07393| 1.032041| 1.035013| 2.011413|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141052 167.8    4823098 257.6  4823098 257.6
Vcells 5631415  43.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141046 167.8    4823098 257.6  4823098 257.6
Vcells 5681498  43.4   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.041098| 0.0425740| 0.0494444| 0.0444490| 0.0477520| 0.121280|
|2  |colDiffs(X, rows, cols) | 0.074241| 0.0778585| 0.0847249| 0.0800015| 0.0810715| 0.161189|
|3  |colDiffs(X[rows, cols]) | 0.104751| 0.1072190| 0.1215424| 0.1129515| 0.1182780| 0.253381|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.806438| 1.828780| 1.713540| 1.799849| 1.697761| 1.329065|
|3  |colDiffs(X[rows, cols]) | 2.548810| 2.518415| 2.458164| 2.541148| 2.476922| 2.089223|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.040706| 0.0418025| 0.0439108| 0.0436095| 0.0444540| 0.058647|
|2  |rowDiffs(X, cols, rows) | 0.072051| 0.0727835| 0.0764226| 0.0761870| 0.0783145| 0.108457|
|3  |rowDiffs(X[cols, rows]) | 0.111445| 0.1132220| 0.1184833| 0.1173025| 0.1208480| 0.221267|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.770034| 1.741128| 1.740404| 1.747028| 1.761697| 1.849319|
|3  |rowDiffs(X[cols, rows]) | 2.737803| 2.708498| 2.698271| 2.689838| 2.718495| 3.772861|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on integer+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,integer,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,integer,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean|  median|     uq|     max|
|:--|:------------|------:|-------:|--------:|-------:|------:|-------:|
|2  |rowDiffs_X_S | 40.706| 41.8025| 43.91082| 43.6095| 44.454|  58.647|
|1  |colDiffs_X_S | 41.098| 42.5740| 49.44437| 44.4490| 47.752| 121.280|


|   |expr         |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.00963| 1.018456| 1.126018| 1.01925| 1.074189| 2.067966|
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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141276 167.8    4823098 257.6  4823098 257.6
Vcells 5722502  43.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141261 167.8    4823098 257.6  4823098 257.6
Vcells 5722670  43.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.001169| 0.0014005| 0.0017872| 0.0014875| 0.0016085| 0.028002|
|2  |colDiffs(X, rows, cols) | 0.001358| 0.0016270| 0.0017958| 0.0017170| 0.0018230| 0.005274|
|3  |colDiffs(X[rows, cols]) | 0.002049| 0.0022860| 0.0025172| 0.0023895| 0.0025765| 0.008891|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.161677| 1.161728| 1.004846| 1.154286| 1.133354| 0.1883437|
|3  |colDiffs(X[rows, cols]) | 1.752780| 1.632274| 1.408487| 1.606387| 1.601803| 0.3175130|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.001126| 0.001403| 0.0015364| 0.001461| 0.0015740| 0.003690|
|2  |rowDiffs(X, cols, rows) | 0.001433| 0.001597| 0.0020242| 0.001677| 0.0018760| 0.031331|
|3  |rowDiffs(X[cols, rows]) | 0.001776| 0.002123| 0.0022778| 0.002212| 0.0023385| 0.005896|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.272647| 1.138275| 1.317484| 1.147844| 1.191868| 8.490786|
|3  |rowDiffs(X[cols, rows]) | 1.577265| 1.513186| 1.482599| 1.514031| 1.485705| 1.597832|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x10,benchmark.png)
![](figures/rowDiffs_X_S,double,10x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowDiffs_X_S | 1.126| 1.4030| 1.53639| 1.4610| 1.5740|  3.690|
|1  |colDiffs_X_S | 1.169| 1.4005| 1.78718| 1.4875| 1.6085| 28.002|


|   |expr         |      min|        lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.038188| 0.9982181| 1.163233| 1.018138| 1.021919| 7.588618|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141475 167.8    4823098 257.6  4823098 257.6
Vcells 5728432  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141469 167.8    4823098 257.6  4823098 257.6
Vcells 5738515  43.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.004233| 0.0045875| 0.0048478| 0.0047845| 0.0050330| 0.007420|
|2  |colDiffs(X, rows, cols) | 0.007232| 0.0076535| 0.0080386| 0.0078360| 0.0080205| 0.018907|
|3  |colDiffs(X[rows, cols]) | 0.019901| 0.0202630| 0.0211348| 0.0204885| 0.0207245| 0.056936|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colDiffs(X, rows, cols) | 1.708481| 1.668338| 1.658180| 1.637789| 1.593582| 2.548113|
|3  |colDiffs(X[rows, cols]) | 4.701394| 4.417003| 4.359646| 4.282266| 4.117723| 7.673315|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.004181| 0.0047945| 0.0058120| 0.0059560| 0.0065455| 0.011269|
|2  |rowDiffs(X, cols, rows) | 0.007830| 0.0081830| 0.0085614| 0.0084305| 0.0087275| 0.012515|
|3  |rowDiffs(X[cols, rows]) | 0.011359| 0.0119780| 0.0140298| 0.0134890| 0.0141410| 0.057846|


|   |expr                    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs(X, cols, rows) | 1.872758| 1.706747| 1.473058| 1.415463| 1.333359| 1.110569|
|3  |rowDiffs(X[cols, rows]) | 2.716814| 2.498279| 2.413948| 2.264775| 2.160416| 5.133197|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x100,benchmark.png)
![](figures/rowDiffs_X_S,double,100x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 4.233| 4.5875| 4.84782| 4.7845| 5.0330|  7.420|
|2  |rowDiffs_X_S | 4.181| 4.7945| 5.81199| 5.9560| 6.5455| 11.269|


|   |expr         |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colDiffs_X_S | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowDiffs_X_S | 0.9877156| 1.045123| 1.198887| 1.244853| 1.300517| 1.518733|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141685 167.8    4823098 257.6  4823098 257.6
Vcells 5729820  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141679 167.8    4823098 257.6  4823098 257.6
Vcells 5739903  43.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.004144| 0.0049435| 0.0063065| 0.0061765| 0.0065860| 0.037195|
|2  |colDiffs(X, rows, cols) | 0.007724| 0.0081600| 0.0088750| 0.0083910| 0.0086305| 0.049507|
|3  |colDiffs(X[rows, cols]) | 0.019969| 0.0206440| 0.0219458| 0.0220365| 0.0224475| 0.030488|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.863900| 1.650652| 1.407280| 1.358536| 1.310431| 1.3310122|
|3  |colDiffs(X[rows, cols]) | 4.818774| 4.175989| 3.479893| 3.567797| 3.408366| 0.8196801|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.004339| 0.004966| 0.0062568| 0.0061975| 0.0066545| 0.037516|
|2  |rowDiffs(X, cols, rows) | 0.009702| 0.010134| 0.0109712| 0.0103865| 0.0106425| 0.042705|
|3  |rowDiffs(X[cols, rows]) | 0.013092| 0.014186| 0.0152854| 0.0156095| 0.0160165| 0.019236|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 2.235999| 2.040677| 1.753490| 1.675918| 1.599294| 1.1383143|
|3  |rowDiffs(X[cols, rows]) | 3.017285| 2.856625| 2.443024| 2.518677| 2.406868| 0.5127412|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x10 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x10,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x10,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|    max|
|:--|:------------|-----:|------:|-------:|------:|------:|------:|
|1  |colDiffs_X_S | 4.144| 4.9435| 6.30647| 6.1765| 6.5860| 37.195|
|2  |rowDiffs_X_S | 4.339| 4.9660| 6.25675| 6.1975| 6.6545| 37.516|


|   |expr         |      min|       lq|     mean| median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|------:|--------:|-------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.00000|
|2  |rowDiffs_X_S | 1.047056| 1.004551| 0.992116| 1.0034| 1.010401| 1.00863|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141891 167.8    4823098 257.6  4823098 257.6
Vcells 5729957  43.8   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3141885 167.8    4823098 257.6  4823098 257.6
Vcells 5740040  43.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |     min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|-------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.00436| 0.0048620| 0.0098125| 0.0052710| 0.0109660| 0.154366|
|2  |colDiffs(X, rows, cols) | 0.00903| 0.0098140| 0.0141567| 0.0105745| 0.0167115| 0.048230|
|3  |colDiffs(X[rows, cols]) | 0.01445| 0.0153435| 0.0223663| 0.0160130| 0.0291040| 0.057870|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 2.071101| 2.018511| 1.442720| 2.006166| 1.523938| 0.3124393|
|3  |colDiffs(X[rows, cols]) | 3.314220| 3.155800| 2.279362| 3.037943| 2.654021| 0.3748883|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.004076| 0.0055645| 0.0063285| 0.0058295| 0.0061410| 0.034768|
|2  |rowDiffs(X, cols, rows) | 0.007297| 0.0077240| 0.0081385| 0.0079870| 0.0083975| 0.012474|
|3  |rowDiffs(X[cols, rows]) | 0.011674| 0.0134170| 0.0139897| 0.0137915| 0.0142150| 0.030318|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs(X, cols, rows) | 1.790236| 1.388085| 1.286013| 1.370100| 1.367448| 0.3587782|
|3  |rowDiffs(X[cols, rows]) | 2.864082| 2.411178| 2.210592| 2.365812| 2.314770| 0.8720087|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+10x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,10x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,10x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |   min|     lq|    mean| median|     uq|     max|
|:--|:------------|-----:|------:|-------:|------:|------:|-------:|
|1  |colDiffs_X_S | 4.360| 4.8620| 9.81253| 5.2710| 10.966| 154.366|
|2  |rowDiffs_X_S | 4.076| 5.5645| 6.32848| 5.8295|  6.141|  34.768|


|   |expr         |       min|       lq|      mean|   median|        uq|       max|
|:--|:------------|---------:|--------:|---------:|--------:|---------:|---------:|
|1  |colDiffs_X_S | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowDiffs_X_S | 0.9348624| 1.144488| 0.6449387| 1.105957| 0.5600036| 0.2252309|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3142090 167.9    4823098 257.6  4823098 257.6
Vcells 5775378  44.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3142084 167.9    4823098 257.6  4823098 257.6
Vcells 5875461  44.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.034327| 0.0374695| 0.0515222| 0.0443170| 0.0492065| 0.243702|
|2  |colDiffs(X, rows, cols) | 0.064155| 0.0691875| 0.1721703| 0.0765475| 0.0970870| 8.740132|
|3  |colDiffs(X[rows, cols]) | 0.186872| 0.2035645| 0.2471832| 0.2232270| 0.2722340| 0.660390|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colDiffs(X, rows, cols) | 1.868937| 1.846502| 3.341668| 1.727272| 1.973052| 35.864014|
|3  |colDiffs(X[rows, cols]) | 5.443878| 5.432805| 4.797602| 5.037051| 5.532481|  2.709826|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.033647| 0.0386360| 0.0448786| 0.0413240| 0.0470435| 0.129371|
|2  |rowDiffs(X, cols, rows) | 0.066475| 0.0687990| 0.0794981| 0.0728610| 0.0867320| 0.172794|
|3  |rowDiffs(X[cols, rows]) | 0.108338| 0.1154355| 0.1863726| 0.1309915| 0.1372405| 5.655907|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X, cols, rows) | 1.975659| 1.780697| 1.771402| 1.763164| 1.843655|  1.335647|
|3  |rowDiffs(X[cols, rows]) | 3.219841| 2.987770| 4.152813| 3.169865| 2.917311| 43.718507|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+100x1000 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,100x1000,benchmark.png)
![](figures/rowDiffs_X_S,double,100x1000,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|      lq|     mean| median|      uq|     max|
|:--|:------------|------:|-------:|--------:|------:|-------:|-------:|
|2  |rowDiffs_X_S | 33.647| 38.6360| 44.87863| 41.324| 47.0435| 129.371|
|1  |colDiffs_X_S | 34.327| 37.4695| 51.52225| 44.317| 49.2065| 243.702|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowDiffs_X_S | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colDiffs_X_S | 1.02021| 0.969808| 1.148035| 1.072428| 1.045979| 1.883745|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> rows <- sample.int(nrow(X), size = nrow(X) * 0.7)
> cols <- sample.int(ncol(X), size = ncol(X) * 0.7)
> X_S <- X[rows, cols]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3142302 167.9    4823098 257.6  4823098 257.6
Vcells 5775521  44.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colDiffs_X_S = colDiffs(X_S), `colDiffs(X, rows, cols)` = colDiffs(X, 
+     rows = rows, cols = cols), `colDiffs(X[rows, cols])` = colDiffs(X[rows, cols]), unit = "ms")
> X <- t(X)
> X_S <- t(X_S)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3142296 167.9    4823098 257.6  4823098 257.6
Vcells 5875604  44.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowDiffs_X_S = rowDiffs(X_S), `rowDiffs(X, cols, rows)` = rowDiffs(X, 
+     rows = cols, cols = rows), `rowDiffs(X[cols, rows])` = rowDiffs(X[cols, rows]), unit = "ms")
```

_Table: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colDiffs_X_S            | 0.033065| 0.0349360| 0.0829895| 0.0364620| 0.0392030| 4.442130|
|2  |colDiffs(X, rows, cols) | 0.061277| 0.0621285| 0.0670099| 0.0626120| 0.0712150| 0.117975|
|3  |colDiffs(X[rows, cols]) | 0.105328| 0.1097825| 0.1192377| 0.1156295| 0.1244695| 0.227152|


|   |expr                    |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |colDiffs(X, rows, cols) | 1.853228| 1.778352| 0.8074501| 1.717185| 1.816570| 0.0265582|
|3  |colDiffs(X[rows, cols]) | 3.185483| 3.142389| 1.4367806| 3.171233| 3.174999| 0.0511358|
_Table: Benchmarking of rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowDiffs_X_S            | 0.034817| 0.0383340| 0.0444580| 0.0404130| 0.0460955| 0.088436|
|2  |rowDiffs(X, cols, rows) | 0.073098| 0.0784725| 0.0855983| 0.0823725| 0.0918605| 0.128836|
|3  |rowDiffs(X[cols, rows]) | 0.116145| 0.1257195| 0.2008930| 0.1360120| 0.1449645| 6.165018|


|   |expr                    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowDiffs_X_S            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowDiffs(X, cols, rows) | 2.099492| 2.047073| 1.925373| 2.038267| 1.992830|  1.456827|
|3  |rowDiffs(X[cols, rows]) | 3.335870| 3.279582| 4.518711| 3.365551| 3.144873| 69.711633|
_Figure: Benchmarking of colDiffs_X_S(), colDiffs(X, rows, cols)() and colDiffs(X[rows, cols])() on double+1000x100 data  as well as rowDiffs_X_S(), rowDiffs(X, cols, rows)() and rowDiffs(X[cols, rows])() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colDiffs_X_S,double,1000x100,benchmark.png)
![](figures/rowDiffs_X_S,double,1000x100,benchmark.png)
_Table: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |    min|     lq|     mean| median|      uq|      max|
|:--|:------------|------:|------:|--------:|------:|-------:|--------:|
|1  |colDiffs_X_S | 33.065| 34.936| 82.98951| 36.462| 39.2030| 4442.130|
|2  |rowDiffs_X_S | 34.817| 38.334| 44.45804| 40.413| 46.0955|   88.436|


|   |expr         |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colDiffs_X_S | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowDiffs_X_S | 1.052987| 1.097264| 0.5357067| 1.108359| 1.175816| 0.0199085|
_Figure: Benchmarking of colDiffs_X_S() and rowDiffs_X_S() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colDiffs_X_S_vs_rowDiffs_X_S,double,1000x100,benchmark.png)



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
Total processing time was 24.26 secs.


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
Copyright Dongcan Jiang. Last updated on 2019-09-10 15:03:07 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



