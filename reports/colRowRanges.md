





[matrixStats]: Benchmark report

---------------------------------------



# colRanges() and rowRanges() benchmarks

This report benchmark the performance of colRanges() and rowRanges() against alternative methods.

## Alternative methods

* apply() + range()



## Data type "integer"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772035 41.3    1442291 77.1  1442291  77.1
Vcells 984317  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770532 41.2    1442291 77.1  1442291  77.1
Vcells 980090  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|       uq|      max|
|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|colRanges   | 0.008358| 0.0093600| 0.0117062| 0.0102845| 0.010883| 0.165903|
|apply+range | 0.168711| 0.1713035| 0.1769093| 0.1737085| 0.177658| 0.302351|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+range | 20.18557| 18.30166| 15.11249| 16.89032| 16.32436| 1.822456|
_Table: Benchmarking of rowRanges() and apply+range() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max|
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowRanges   | 0.008866| 0.0096515| 0.0119635| 0.010584| 0.011115| 0.155328|
|apply+range | 0.168319| 0.1721145| 0.1761622| 0.174092| 0.176363| 0.279370|


|expr        |      min|       lq|   mean|  median|       uq|      max|
|:-----------|--------:|--------:|------:|-------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.000|  1.0000|  1.00000| 1.000000|
|apply+range | 18.98477| 17.83293| 14.725| 16.4486| 15.86712| 1.798581|
_Figure: Benchmarking of colRanges() and apply+range() on integer+10x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x10,benchmark.png)
![](figures/rowRanges,integer,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|     lq|     mean|  median|     uq|     max|
|:---------|-----:|------:|--------:|-------:|------:|-------:|
|colRanges | 8.358| 9.3600| 11.70616| 10.2845| 10.883| 165.903|
|rowRanges | 8.866| 9.6515| 11.96348| 10.5840| 11.115| 155.328|


|expr      |     min|       lq|     mean|   median|       uq|       max|
|:---------|-------:|--------:|--------:|--------:|--------:|---------:|
|colRanges | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowRanges | 1.06078| 1.031143| 1.021982| 1.029122| 1.021318| 0.9362579|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770639 41.2    1442291 77.1  1442291  77.1
Vcells 981191  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770633 41.2    1442291 77.1  1442291  77.1
Vcells 986234  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|    median|       uq|      max|
|:-----------|--------:|--------:|---------:|---------:|--------:|--------:|
|colRanges   | 0.085677| 0.087059| 0.0890805| 0.0882395| 0.089206| 0.125926|
|apply+range | 1.626195| 1.666090| 1.7600463| 1.6753315| 1.696643| 9.066002|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 18.98053| 19.13749| 19.75794| 18.98619| 19.01938| 71.99468|
_Table: Benchmarking of rowRanges() and apply+range() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|     mean|   median|       uq|      max|
|:-----------|--------:|---------:|--------:|--------:|--------:|--------:|
|rowRanges   | 0.095451| 0.0969985| 0.099173| 0.097970| 0.099561| 0.134655|
|apply+range | 1.644483| 1.6708715| 1.764835| 1.682613| 1.698532| 9.080904|


|expr        |      min|       lq|     mean|   median|       uq|     max|
|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|
|apply+range | 17.22856| 17.22575| 17.79552| 17.17478| 17.06021| 67.4383|
_Figure: Benchmarking of colRanges() and apply+range() on integer+100x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x100,benchmark.png)
![](figures/rowRanges,integer,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|      lq|     mean|  median|     uq|     max|
|:---------|------:|-------:|--------:|-------:|------:|-------:|
|colRanges | 85.677| 87.0590| 89.08046| 88.2395| 89.206| 125.926|
|rowRanges | 95.451| 96.9985| 99.17296| 97.9700| 99.561| 134.655|


|expr      |     min|      lq|     mean|   median|      uq|      max|
|:---------|-------:|-------:|--------:|--------:|-------:|--------:|
|colRanges | 1.00000| 1.00000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowRanges | 1.11408| 1.11417| 1.113296| 1.110274| 1.11608| 1.069319|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770673 41.2    1442291 77.1  1442291  77.1
Vcells 981425  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770667 41.2    1442291 77.1  1442291  77.1
Vcells 986468  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|      max|
|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|colRanges   | 0.074538| 0.0755475| 0.0768462| 0.0765885| 0.0772380| 0.109782|
|apply+range | 0.764948| 0.7798875| 0.8271094| 0.7839825| 0.7898185| 4.825161|


|expr        |      min|       lq|     mean|  median|       uq|      max|
|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|apply+range | 10.26252| 10.32314| 10.76318| 10.2363| 10.22578| 43.95221|
_Table: Benchmarking of rowRanges() and apply+range() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|      max|
|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|rowRanges   | 0.098173| 0.1010490| 0.1028683| 0.101914| 0.1034230| 0.135452|
|apply+range | 0.783411| 0.8026945| 0.8532640| 0.808531| 0.8141425| 4.869464|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+range | 7.979903| 7.943617| 8.294724| 7.933464| 7.871968| 35.94974|
_Figure: Benchmarking of colRanges() and apply+range() on integer+1000x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x10,benchmark.png)
![](figures/rowRanges,integer,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |    min|       lq|     mean|   median|      uq|     max|
|:---------|------:|--------:|--------:|--------:|-------:|-------:|
|colRanges | 74.538|  75.5475|  76.8462|  76.5885|  77.238| 109.782|
|rowRanges | 98.173| 101.0490| 102.8683| 101.9140| 103.423| 135.452|


|expr      |      min|       lq|     mean|  median|       uq|      max|
|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|colRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowRanges | 1.317087| 1.337556| 1.338626| 1.33067| 1.339017| 1.233827|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770710 41.2    1442291 77.1  1442291  77.1
Vcells 982001  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770704 41.2    1442291 77.1  1442291  77.1
Vcells 987044  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|       mean|   median|        uq|       max|
|:-----------|--------:|---------:|----------:|--------:|---------:|---------:|
|colRanges   | 0.144951| 0.1467365|  0.1544238| 0.149562|  0.159699|  0.185046|
|apply+range | 9.656287| 9.8623385| 10.2175676| 9.937776| 10.062375| 13.648412|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 66.61759| 67.21122| 66.16576| 66.44586| 63.00838| 73.75686|
_Table: Benchmarking of rowRanges() and apply+range() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|       mean|   median|        uq|       max|
|:-----------|--------:|--------:|----------:|--------:|---------:|---------:|
|rowRanges   | 0.134768| 0.137106|  0.1457337| 0.142200|  0.152488|  0.175701|
|apply+range | 9.716229| 9.883130| 10.2375140| 9.964667| 10.050372| 13.789503|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 72.09596| 72.08386| 70.24808| 70.07501| 65.90927| 78.48278|
_Figure: Benchmarking of colRanges() and apply+range() on integer+10x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,10x1000,benchmark.png)
![](figures/rowRanges,integer,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|-------:|-------:|
|2  |rowRanges | 134.768| 137.1060| 145.7337| 142.200| 152.488| 175.701|
|1  |colRanges | 144.951| 146.7365| 154.4238| 149.562| 159.699| 185.046|


|   |expr      |     min|       lq|    mean|   median|       uq|      max|
|:--|:---------|-------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowRanges | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colRanges | 1.07556| 1.070241| 1.05963| 1.051772| 1.047289| 1.053187|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770748 41.2    1442291 77.1  1442291  77.1
Vcells 982385  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770742 41.2    1442291 77.1  1442291  77.1
Vcells 1032428  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|        lq|       mean|    median|        uq|        max|
|:-----------|---------:|---------:|----------:|---------:|---------:|----------:|
|colRanges   |  0.790896|  0.797092|  0.8111918|  0.806264|  0.821926|   0.850257|
|apply+range | 15.949060| 16.136305| 18.4485880| 16.209278| 16.311031| 154.123755|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|apply+range | 20.16581| 20.24397| 22.74257| 20.10418| 19.84489| 181.2673|
_Table: Benchmarking of rowRanges() and apply+range() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|         lq|       mean|    median|         uq|      max|
|:-----------|---------:|----------:|----------:|---------:|----------:|--------:|
|rowRanges   |  0.882142|  0.8938055|  0.9089226|  0.905721|  0.9220685|  0.96181|
|apply+range | 16.052918| 16.2079890| 17.3056775| 16.411191| 16.5813010| 23.89877|


|expr        |      min|       lq|     mean|   median|       uq|     max|
|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|
|apply+range | 18.19766| 18.13369| 19.03977| 18.11948| 17.98272| 24.8477|
_Figure: Benchmarking of colRanges() and apply+range() on integer+100x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,100x1000,benchmark.png)
![](figures/rowRanges,integer,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|  median|       uq|     max|
|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|colRanges | 790.896| 797.0920| 811.1918| 806.264| 821.9260| 850.257|
|rowRanges | 882.142| 893.8055| 908.9226| 905.721| 922.0685| 961.810|


|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.11537| 1.121333| 1.120478| 1.123355| 1.121839| 1.131199|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 770781 41.2    1442291 77.1  1442291  77.1
Vcells 982836  7.5    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770775 41.2    1442291 77.1  1442291  77.1
Vcells 1032879  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|       uq|       max|
|:-----------|--------:|--------:|---------:|--------:|--------:|---------:|
|colRanges   | 0.681346| 0.685056| 0.6982236| 0.690417| 0.700219|  1.083817|
|apply+range | 7.048923| 7.134638| 7.9644330| 7.173262| 7.295839| 19.960782|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 10.34559| 10.41468| 11.40671| 10.38975| 10.41937| 18.41711|
_Table: Benchmarking of rowRanges() and apply+range() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|       max|
|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|rowRanges   | 0.806396| 0.8184555| 0.8261004| 0.8240995| 0.8306365|  0.853334|
|apply+range | 7.184256| 7.2149275| 7.6946446| 7.2364460| 7.2931585| 10.367697|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+range | 8.909092| 8.815296| 9.314418| 8.781034| 8.780205| 12.14964|
_Figure: Benchmarking of colRanges() and apply+range() on integer+1000x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,integer,1000x100,benchmark.png)
![](figures/rowRanges,integer,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|      max|
|:---------|-------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 681.346| 685.0560| 698.2236| 690.4170| 700.2190| 1083.817|
|rowRanges | 806.396| 818.4555| 826.1004| 824.0995| 830.6365|  853.334|


|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowRanges | 1.183534| 1.194728| 1.183146| 1.193626| 1.186252| 0.7873414|
_Figure: Benchmarking of colRanges() and rowRanges() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,integer,1000x100,benchmark.png)



## Data type "double"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770826 41.2    1442291 77.1  1442291  77.1
Vcells 1098448  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770811 41.2    1442291 77.1  1442291  77.1
Vcells 1098576  8.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|        uq|      max|
|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|colRanges   | 0.009319| 0.0102825| 0.0114358| 0.011193| 0.0117585| 0.040541|
|apply+range | 0.171634| 0.1752100| 0.1800233| 0.177471| 0.1794470| 0.283573|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+range | 18.41764| 17.03963| 15.74214| 15.85553| 15.26105| 6.994721|
_Table: Benchmarking of rowRanges() and apply+range() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|      max|
|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowRanges   | 0.009387| 0.0106165| 0.0117963| 0.0116530| 0.0121285| 0.044908|
|apply+range | 0.172040| 0.1767250| 0.1841914| 0.1801095| 0.1854160| 0.286469|


|expr        |      min|       lq|    mean|   median|       uq|      max|
|:-----------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000| 1.000000|
|apply+range | 18.32747| 16.64626| 15.6143| 15.45606| 15.28763| 6.379019|
_Figure: Benchmarking of colRanges() and apply+range() on double+10x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x10,benchmark.png)
![](figures/rowRanges,double,10x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |   min|      lq|     mean| median|      uq|    max|
|:---------|-----:|-------:|--------:|------:|-------:|------:|
|colRanges | 9.319| 10.2825| 11.43576| 11.193| 11.7585| 40.541|
|rowRanges | 9.387| 10.6165| 11.79633| 11.653| 12.1285| 44.908|


|expr      |      min|       lq|    mean|   median|       uq|      max|
|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|colRanges | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.007297| 1.032482| 1.03153| 1.041097| 1.031467| 1.107718|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770855 41.2    1442291 77.1  1442291  77.1
Vcells 1099148  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770849 41.2    1442291 77.1  1442291  77.1
Vcells 1109191  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|    median|        uq|      max|
|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|colRanges   | 0.123364| 0.124782| 0.1280939| 0.1270265| 0.1285945| 0.164166|
|apply+range | 1.711419| 1.751263| 1.8904063| 1.7618245| 1.7772975| 8.087471|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 13.87292| 14.03458| 14.75797| 13.86974| 13.82094| 49.26398|
_Table: Benchmarking of rowRanges() and apply+range() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max|
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowRanges   | 0.131843| 0.1338825| 0.1382836| 0.136150| 0.140063| 0.172730|
|apply+range | 1.743799| 1.7682170| 1.9138742| 1.783143| 1.798151| 8.210752|


|expr        |      min|       lq|     mean|  median|       uq|      max|
|:-----------|--------:|--------:|--------:|-------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|apply+range | 13.22633| 13.20723| 13.84022| 13.0969| 12.83816| 47.53518|
_Figure: Benchmarking of colRanges() and apply+range() on double+100x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x100,benchmark.png)
![](figures/rowRanges,double,100x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max|
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|colRanges | 123.364| 124.7820| 128.0939| 127.0265| 128.5945| 164.166|
|rowRanges | 131.843| 133.8825| 138.2835| 136.1500| 140.0630| 172.730|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.068732| 1.072931| 1.079548| 1.071824| 1.089183| 1.052167|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770889 41.2    1442291 77.1  1442291  77.1
Vcells 1099931  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770883 41.2    1442291 77.1  1442291  77.1
Vcells 1109974  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|      max|
|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|colRanges   | 0.112231| 0.1154600| 0.1179646| 0.1173515| 0.1188955| 0.153393|
|apply+range | 0.814567| 0.8212455| 0.9050366| 0.8262715| 0.8300615| 4.653661|


|expr        |     min|       lq|     mean|   median|       uq|      max|
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+range | 7.25795| 7.112814| 7.672102| 7.040997| 6.981438| 30.33816|
_Table: Benchmarking of rowRanges() and apply+range() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max|
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowRanges   | 0.133556| 0.1379555| 0.1422794| 0.139551| 0.142425| 0.189205|
|apply+range | 0.810024| 0.8270420| 0.9200205| 0.833356| 0.844307| 5.040985|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+range | 6.065051| 5.994991| 6.466293| 5.971695| 5.928081| 26.64298|
_Figure: Benchmarking of colRanges() and apply+range() on double+1000x10 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x10,benchmark.png)
![](figures/rowRanges,double,1000x10,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |     min|       lq|     mean|   median|       uq|     max|
|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|colRanges | 112.231| 115.4600| 117.9646| 117.3515| 118.8955| 153.393|
|rowRanges | 133.556| 137.9555| 142.2794| 139.5510| 142.4250| 189.205|


|expr      |     min|       lq|    mean|   median|       uq|      max|
|:---------|-------:|--------:|-------:|--------:|--------:|--------:|
|colRanges | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.19001| 1.194834| 1.20612| 1.189171| 1.197901| 1.233466|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770926 41.2    1442291 77.1  1442291  77.1
Vcells 1099956  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770920 41.2    1442291 77.1  1442291  77.1
Vcells 1109999  8.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|         lq|       mean|    median|         uq|       max|
|:-----------|---------:|----------:|----------:|---------:|----------:|---------:|
|colRanges   |  0.187376|  0.1897245|  0.1972058|  0.193804|  0.2030025|  0.220494|
|apply+range | 10.095147| 10.3924835| 10.7709022| 10.480430| 10.6304330| 14.249194|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 53.87641| 54.77671| 54.61758| 54.07747| 52.36602| 64.62395|
_Table: Benchmarking of rowRanges() and apply+range() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|         lq|       mean|    median|        uq|       max|
|:-----------|--------:|----------:|----------:|---------:|---------:|---------:|
|rowRanges   |  0.17265|  0.1744125|  0.1850701|  0.181332|  0.192375|  0.215986|
|apply+range | 10.19028| 10.3895180| 10.7850638| 10.509426| 10.672307| 14.355448|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 59.02279| 59.56865| 58.27557| 57.95682| 55.47658| 66.46472|
_Figure: Benchmarking of colRanges() and apply+range() on double+10x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,10x1000,benchmark.png)
![](figures/rowRanges,double,10x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|2  |rowRanges | 172.650| 174.4125| 185.0701| 181.332| 192.3750| 215.986|
|1  |colRanges | 187.376| 189.7245| 197.2058| 193.804| 203.0025| 220.494|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowRanges | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colRanges | 1.085294| 1.087792| 1.065574| 1.06878| 1.055244| 1.020872|
_Figure: Benchmarking of colRanges() and rowRanges() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770964 41.2    1442291 77.1  1442291  77.1
Vcells 1100903  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770958 41.2    1442291 77.1  1442291  77.1
Vcells 1200946  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|        lq|      mean|    median|       uq|        max|
|:-----------|---------:|---------:|---------:|---------:|--------:|----------:|
|colRanges   |  1.169881|  1.174505|  1.200458|  1.178769|  1.23279|   1.253398|
|apply+range | 16.797357| 17.128334| 20.527416| 17.256920| 22.64091| 166.807646|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|apply+range | 14.35818| 14.58344| 17.09965| 14.63979| 18.36559| 133.0843|
_Table: Benchmarking of rowRanges() and apply+range() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|        lq|      mean|   median|        uq|       max|
|:-----------|---------:|---------:|---------:|--------:|---------:|---------:|
|rowRanges   |  1.245033|  1.253246|  1.287436|  1.29747|  1.317935|  1.347513|
|apply+range | 17.537265| 17.865471| 20.422065| 18.89575| 23.551243| 25.758312|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowRanges   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+range | 14.08578| 14.25536| 15.86258| 14.56354| 17.86981| 19.11545|
_Figure: Benchmarking of colRanges() and apply+range() on double+100x1000 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,100x1000,benchmark.png)
![](figures/rowRanges,double,100x1000,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.169881| 1.174505| 1.200458| 1.178769| 1.232790| 1.253398|
|rowRanges | 1.245033| 1.253246| 1.287436| 1.297470| 1.317935| 1.347513|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.064239| 1.067041| 1.072454| 1.100699| 1.069066| 1.075088|
_Figure: Benchmarking of colRanges() and rowRanges() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770997 41.2    1442291 77.1  1442291  77.1
Vcells 1100924  8.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colRanges = colRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 2, FUN = range, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  770991 41.2    1442291 77.1  1442291  77.1
Vcells 1200967  9.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowRanges = rowRanges(X, 
+     na.rm = FALSE), `apply+range` = apply(X, MARGIN = 1, FUN = range, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colRanges() and apply+range() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|        uq|        max|
|:-----------|--------:|--------:|---------:|--------:|---------:|----------:|
|colRanges   | 1.070386| 1.077646|  1.095283| 1.086813|  1.116075|   1.163012|
|apply+range | 7.539236| 7.598298| 10.290486| 7.638786| 11.377729| 156.741642|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|   1.0000|
|apply+range | 7.043474| 7.050833| 9.395279| 7.028611| 10.19442| 134.7722|
_Table: Benchmarking of rowRanges() and apply+range() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|        uq|        max|
|:-----------|--------:|--------:|---------:|--------:|---------:|----------:|
|rowRanges   | 1.172761| 1.181516|  1.200482| 1.194574|  1.220296|   1.252063|
|apply+range | 8.009946| 8.078179| 10.949672| 8.231011| 12.016923| 156.404452|


|expr        |     min|      lq|     mean|   median|       uq|      max|
|:-----------|-------:|-------:|--------:|--------:|--------:|--------:|
|rowRanges   | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|   1.0000|
|apply+range | 6.82999| 6.83713| 9.121065| 6.890332| 9.847548| 124.9174|
_Figure: Benchmarking of colRanges() and apply+range() on double+1000x100 data  as well as rowRanges() and apply+range() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colRanges,double,1000x100,benchmark.png)
![](figures/rowRanges,double,1000x100,benchmark.png)
_Table: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.070386| 1.077646| 1.095283| 1.086813| 1.116075| 1.163012|
|rowRanges | 1.172761| 1.181516| 1.200482| 1.194574| 1.220296| 1.252063|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|colRanges | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowRanges | 1.095643| 1.096386| 1.096048| 1.099153| 1.093382| 1.076569|
_Figure: Benchmarking of colRanges() and rowRanges() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colRanges_vs_rowRanges,double,1000x100,benchmark.png)




## Appendix

### Session information
```r
R version 3.2.2 Patched (2015-10-26 r69575)
Platform: x86_64-pc-linux-gnu (64-bit)

locale:
[1] C

attached base packages:
[1] methods   stats     graphics  grDevices utils     datasets  base     

other attached packages:
[1] markdown_0.7.7       microbenchmark_1.4-2 matrixStats_0.15.0  
[4] ggplot2_1.0.1        knitr_1.11           R.devices_2.13.1    
[7] R.utils_2.1.0        R.oo_1.19.0          R.methodsS3_1.7.0   

loaded via a namespace (and not attached):
 [1] Rcpp_0.12.1         magrittr_1.5        BiocGenerics_0.16.0
 [4] MASS_7.3-44         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.11.0      stringr_1.0.0       highr_0.5.1        
[10] plyr_1.8.3          tools_3.2.2         parallel_3.2.2     
[13] grid_3.2.2          Biobase_2.30.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-3     mime_0.4            labeling_0.3       
[22] stringi_1.0-1       scales_0.3.0        proto_0.3-10       
```
Total processing time was 39.18 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colRanges')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:51:20 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



