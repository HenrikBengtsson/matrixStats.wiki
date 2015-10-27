





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks

This report benchmark the performance of colCumsums() and rowCumsums() against alternative methods.

## Alternative methods

* apply() + cumsum()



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
Ncells 613941 32.8    1168576 62.5  1168576  62.5
Vcells 825770  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612432 32.8    1168576 62.5  1168576  62.5
Vcells 821619  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCumsums   | 0.007679| 0.0082915| 0.0107789| 0.0088450| 0.0094050| 0.150428|
|apply+cumsum | 0.110976| 0.1137655| 0.1171109| 0.1150905| 0.1166345| 0.227645|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 14.45188| 13.72074| 10.86483| 13.01193| 12.40133| 1.513315|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max|
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|rowCumsums   | 0.008051| 0.0089030| 0.0110819| 0.0097070| 0.010323| 0.139527|
|apply+cumsum | 0.111250| 0.1139395| 0.1169953| 0.1150555| 0.116654| 0.222682|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000| 1.000000|
|apply+cumsum | 13.81816| 12.79788| 10.55731| 11.85284| 11.3004| 1.595978|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x10,benchmark.png)
![](figures/rowCumsums,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|     lq|     mean| median|     uq|     max|
|:----------|-----:|------:|--------:|------:|------:|-------:|
|colCumsums | 7.679| 8.2915| 10.77890|  8.845|  9.405| 150.428|
|rowCumsums | 8.051| 8.9030| 11.08192|  9.707| 10.323| 139.527|


|expr       |      min|      lq|     mean|   median|       uq|       max|
|:----------|--------:|-------:|--------:|--------:|--------:|---------:|
|colCumsums | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowCumsums | 1.048444| 1.07375| 1.028112| 1.097456| 1.097608| 0.9275334|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612527 32.8    1168576 62.5  1168576  62.5
Vcells 822702  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612521 32.8    1168576 62.5  1168576  62.5
Vcells 827745  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max|
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCumsums   | 0.134877| 0.1377195| 0.1404047| 0.1384835| 0.140451| 0.174048|
|apply+cumsum | 1.310387| 1.3291855| 1.3936560| 1.3360830| 1.347970| 6.751194|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|apply+cumsum | 9.715422| 9.651397| 9.925994| 9.647958| 9.59744| 38.78927|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|        lq|      mean|   median|        uq|      max|
|:------------|-------:|---------:|---------:|--------:|---------:|--------:|
|rowCumsums   | 0.18532| 0.1880145| 0.1913199| 0.189915| 0.1920705| 0.222886|
|apply+cumsum | 1.32081| 1.3375035| 1.4028600| 1.345850| 1.3577975| 6.705992|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumsum | 7.127185| 7.113832| 7.332534| 7.086591| 7.069266| 30.08709|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x100,benchmark.png)
![](figures/rowCumsums,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|       uq|     max|
|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|colCumsums | 134.877| 137.7195| 140.4047| 138.4835| 140.4510| 174.048|
|rowCumsums | 185.320| 188.0145| 191.3199| 189.9150| 192.0705| 222.886|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumsums | 1.373993| 1.365199| 1.362632| 1.371391| 1.367527| 1.280601|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612561 32.8    1168576 62.5  1168576  62.5
Vcells 822934  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612555 32.8    1168576 62.5  1168576  62.5
Vcells 827977  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|colCumsums   | 0.134408| 0.136343| 0.1387916| 0.1371435| 0.1383995| 0.169420|
|apply+cumsum | 0.973996| 0.994040| 1.0423720| 1.0017020| 1.0185720| 4.557798|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCumsums   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumsum | 7.246563| 7.29073| 7.510341| 7.304043| 7.359651| 26.90236|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max|
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|rowCumsums   | 0.190880| 0.193912| 0.1966903| 0.195404| 0.1979555| 0.226949|
|apply+cumsum | 1.004432| 1.018978| 1.0675887| 1.026002| 1.0419500| 4.651480|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumsum | 5.262112| 5.254845| 5.427764| 5.250673| 5.263557| 20.49571|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x10,benchmark.png)
![](figures/rowCumsums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|      lq|     mean|   median|       uq|     max|
|:----------|-------:|-------:|--------:|--------:|--------:|-------:|
|colCumsums | 134.408| 136.343| 138.7916| 137.1435| 138.3995| 169.420|
|rowCumsums | 190.880| 193.912| 196.6903| 195.4040| 197.9555| 226.949|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumsums | 1.420154| 1.422237| 1.417163| 1.424814| 1.430319| 1.339564|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612598 32.8    1168576 62.5  1168576  62.5
Vcells 823508  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612592 32.8    1168576 62.5  1168576  62.5
Vcells 828551  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max|
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCumsums   | 0.137335| 0.1391165| 0.1454329| 0.1422195| 0.149931| 0.178381|
|apply+cumsum | 4.127209| 4.2158115| 4.3774290| 4.2779430| 4.391619| 7.765612|


|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 30.05213| 30.30418| 30.0993| 30.07986| 29.29093| 43.53385|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCumsums   | 0.177253| 0.181049| 0.2178478| 0.1835945| 0.1883335| 3.433721|
|apply+cumsum | 4.136520| 4.219905| 4.3325924| 4.2710805| 4.3637325| 7.504366|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 23.33681| 23.30808| 19.88816| 23.26366| 23.17024| 2.185491|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x1000,benchmark.png)
![](figures/rowCumsums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|       uq|      max|
|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 137.335| 139.1165| 145.4329| 142.2195| 149.9310|  178.381|
|rowCumsums | 177.253| 181.0490| 217.8478| 183.5945| 188.3335| 3433.721|


|expr       |      min|      lq|     mean|   median|       uq|      max|
|:----------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowCumsums | 1.290661| 1.30142| 1.497927| 1.290923| 1.256134| 19.24937|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612636 32.8    1168576 62.5  1168576  62.5
Vcells 823894  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612630 32.8    1168576 62.5  1168576  62.5
Vcells 873937  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|     mean|    median|        uq|        max|
|:------------|---------:|---------:|--------:|---------:|---------:|----------:|
|colCumsums   |  1.307578|  1.318682|  1.53268|  1.330862|  1.348342|   6.526308|
|apply+cumsum | 12.628049| 12.756329| 14.94657| 12.833904| 12.987156| 121.586946|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumsum | 9.657587| 9.673545| 9.751916| 9.643302| 9.631941| 18.63028|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|       max|
|:------------|---------:|---------:|---------:|---------:|---------:|---------:|
|rowCumsums   |  1.795987|  1.815227|  1.926937|  1.825525|  1.838233|  6.974074|
|apply+cumsum | 12.712593| 12.905126| 14.273579| 13.003989| 15.565073| 18.899164|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|apply+cumsum | 7.078332| 7.109371| 7.407391| 7.123424| 8.46741| 2.709917|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x1000,benchmark.png)
![](figures/rowCumsums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.307578| 1.318682| 1.532680| 1.330862| 1.348342| 6.526308|
|rowCumsums | 1.795987| 1.815227| 1.926937| 1.825525| 1.838233| 6.974074|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumsums | 1.373522| 1.376547| 1.257234| 1.371686| 1.363328| 1.068609|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612669 32.8    1168576 62.5  1168576  62.5
Vcells 824348  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612663 32.8    1168576 62.5  1168576  62.5
Vcells 874391  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|       max|
|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|colCumsums   | 1.287566| 1.304362|  1.474934| 1.311173| 1.327270|  4.763318|
|apply+cumsum | 9.215229| 9.360121| 10.121825| 9.406228| 9.532032| 13.047874|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+cumsum | 7.157093| 7.176015| 6.862561| 7.173901| 7.181685| 2.739241|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|       max|
|:------------|--------:|--------:|---------:|--------:|--------:|---------:|
|rowCumsums   | 1.571955| 1.583948|  2.753485| 1.592245| 1.601533| 107.18887|
|apply+cumsum | 9.251615| 9.391625| 10.161797| 9.466484| 9.605168|  13.06186|


|expr         |     min|       lq|     mean|   median|       uq|       max|
|:------------|-------:|--------:|--------:|--------:|--------:|---------:|
|rowCumsums   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|apply+cumsum | 5.88542| 5.929251| 3.690523| 5.945371| 5.997484| 0.1218584|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x100,benchmark.png)
![](figures/rowCumsums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|        max|
|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|colCumsums | 1.287566| 1.304362| 1.474934| 1.311173| 1.327270|   4.763318|
|rowCumsums | 1.571955| 1.583948| 2.753485| 1.592245| 1.601533| 107.188866|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowCumsums | 1.220873| 1.214347| 1.866853| 1.214366| 1.206637| 22.50298|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x100,benchmark.png)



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
Ncells 612714 32.8    1168576 62.5  1168576  62.5
Vcells 939956  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612699 32.8    1168576 62.5  1168576  62.5
Vcells 940084  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|    median|        uq|      max|
|:------------|--------:|--------:|--------:|---------:|---------:|--------:|
|colCumsums   | 0.007201| 0.007837| 0.008764| 0.0086365| 0.0091185| 0.035151|
|apply+cumsum | 0.111196| 0.114241| 0.117275| 0.1151995| 0.1168675| 0.214264|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 15.44174| 14.57713| 13.38144| 13.33868| 12.81653| 6.095531|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCumsums   | 0.006817| 0.0078005| 0.0088615| 0.0083715| 0.0091120| 0.037646|
|apply+cumsum | 0.111615| 0.1142765| 0.1179486| 0.1156535| 0.1176905| 0.216807|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 16.37304| 14.64989| 13.31023| 13.81515| 12.91599| 5.759098|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x10,benchmark.png)
![](figures/rowCumsums,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|   mean| median|     uq|    max|
|:--|:----------|-----:|------:|------:|------:|------:|------:|
|2  |rowCumsums | 6.817| 7.8005| 8.8615| 8.3715| 9.1120| 37.646|
|1  |colCumsums | 7.201| 7.8370| 8.7640| 8.6365| 9.1185| 35.151|


|   |expr       |     min|       lq|      mean|   median|       uq|       max|
|:--|:----------|-------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.05633| 1.004679| 0.9889973| 1.031655| 1.000713| 0.9337247|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612743 32.8    1168576 62.5  1168576  62.5
Vcells 940627  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612737 32.8    1168576 62.5  1168576  62.5
Vcells 950670  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max|
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|colCumsums   | 0.089471| 0.091532| 0.0955227| 0.092762| 0.0961915| 0.129489|
|apply+cumsum | 1.268889| 1.292061| 1.4503126| 1.301448| 1.3132240| 6.163551|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 14.18213| 14.11594| 15.18291| 14.02997| 13.65218| 47.59903|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max|
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|rowCumsums   | 0.072619| 0.0759225| 0.0959827| 0.084274| 0.112181| 0.146328|
|apply+cumsum | 1.280573| 1.3011800| 1.4559966| 1.307921| 1.315044| 6.205017|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 17.63413| 17.13827| 15.16937| 15.51987| 11.72252| 42.40485|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x100,benchmark.png)
![](figures/rowCumsums,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|       uq|     max|
|:--|:----------|------:|-------:|--------:|------:|--------:|-------:|
|2  |rowCumsums | 72.619| 75.9225| 95.98267| 84.274| 112.1810| 146.328|
|1  |colCumsums | 89.471| 91.5320| 95.52272| 92.762|  96.1915| 129.489|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.232061| 1.205598| 0.995208| 1.100719| 0.857467| 0.8849229|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612777 32.8    1168576 62.5  1168576  62.5
Vcells 941411  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612771 32.8    1168576 62.5  1168576  62.5
Vcells 951454  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max|
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|colCumsums   | 0.088712| 0.0900800| 0.0927933| 0.091053| 0.092889| 0.126353|
|apply+cumsum | 0.927902| 0.9483335| 1.0689706| 0.961669| 0.976029| 4.397955|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 10.45971| 10.52768| 11.51991| 10.56164| 10.50748| 34.80689|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max|
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|rowCumsums   | 0.074149| 0.0761865| 0.1232998| 0.0773870| 0.096757| 3.471542|
|apply+cumsum | 0.927924| 0.9503225| 1.0380355| 0.9633085| 0.982971| 4.399774|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 12.51432| 12.47363| 8.418793| 12.44794| 10.15917| 1.267383|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x10,benchmark.png)
![](figures/rowCumsums,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|      mean| median|     uq|      max|
|:--|:----------|------:|-------:|---------:|------:|------:|--------:|
|2  |rowCumsums | 74.149| 76.1865| 123.29980| 77.387| 96.757| 3471.542|
|1  |colCumsums | 88.712| 90.0800|  92.79334| 91.053| 92.889|  126.353|


|   |expr       |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumsums | 1.196402| 1.182362| 0.7525831| 1.176593| 0.9600236| 0.0363968|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612814 32.8    1168576 62.5  1168576  62.5
Vcells 941436  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612808 32.8    1168576 62.5  1168576  62.5
Vcells 951479  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCumsums   | 0.083725| 0.0900735| 0.0976413| 0.0964845| 0.1031295| 0.131618|
|apply+cumsum | 4.109695| 4.1837995| 4.3716799| 4.2229965| 4.3036005| 7.671190|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 49.08564| 46.44873| 44.77285| 43.76865| 41.73006| 58.28375|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max|
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|rowCumsums   | 0.071067| 0.075235| 0.0892352| 0.082316| 0.103664| 0.130495|
|apply+cumsum | 4.100551| 4.180909| 4.3786991| 4.218241| 4.324424| 7.576001|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 57.69979| 55.57133| 49.06921| 51.24448| 41.71577| 58.05587|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x1000,benchmark.png)
![](figures/rowCumsums,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|       uq|     max|
|:--|:----------|------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowCumsums | 71.067| 75.2350| 89.23516| 82.3160| 103.6640| 130.495|
|1  |colCumsums | 83.725| 90.0735| 97.64131| 96.4845| 103.1295| 131.618|


|   |expr       |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colCumsums | 1.178114| 1.197229| 1.094202| 1.172123| 0.9948439| 1.008606|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612852 32.8    1168576 62.5  1168576  62.5
Vcells 942366  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612846 32.8    1168576 62.5  1168576  62.5
Vcells 1042409  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|     median|       uq|        max|
|:------------|---------:|---------:|---------:|----------:|--------:|----------:|
|colCumsums   |  0.847571|  0.902432|  1.282818|  0.9339835|  0.98482|   5.212063|
|apply+cumsum | 12.348365| 12.558929| 16.694470| 14.4921930| 16.72087| 119.823222|


|expr         |      min|       lq|    mean|   median|       uq|     max|
|:------------|--------:|--------:|-------:|--------:|--------:|-------:|
|colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.0000|
|apply+cumsum | 14.56912| 13.91676| 13.0139| 15.51654| 16.97861| 22.9896|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max|
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|
|rowCumsums   |  0.766855|  1.048062|  1.344995|  1.104926|  1.234015|   5.423747|
|apply+cumsum | 13.054792| 13.835394| 18.003885| 16.789258| 17.961016| 123.511911|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 17.02381| 13.20092| 13.38584| 15.19491| 14.55494| 22.77243|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x1000,benchmark.png)
![](figures/rowCumsums,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|    median|       uq|      max|
|:----------|-------:|--------:|--------:|---------:|--------:|--------:|
|colCumsums | 847.571|  902.432| 1282.818|  933.9835|  984.820| 5212.063|
|rowCumsums | 766.855| 1048.062| 1344.995| 1104.9265| 1234.015| 5423.747|


|expr       |       min|       lq|     mean|   median|       uq|      max|
|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|colCumsums | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumsums | 0.9047679| 1.161376| 1.048469| 1.183026| 1.253036| 1.040614|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612885 32.8    1168576 62.5  1168576  62.5
Vcells 942387  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumsums = colCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 2, FUN = cumsum), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612879 32.8    1168576 62.5  1168576  62.5
Vcells 1042430  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), 
+     `apply+cumsum` = apply(X, MARGIN = 1, FUN = cumsum), unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|       max|
|:------------|--------:|--------:|---------:|--------:|---------:|---------:|
|colCumsums   | 0.835081| 0.862250|  1.194754| 0.896852|  0.945558|   4.29871|
|apply+cumsum | 8.915769| 9.027268| 12.604059| 9.306551| 12.298241| 115.01189|


|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cumsum | 10.67653| 10.46943| 10.5495| 10.37691| 13.00633| 26.75498|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCumsums   | 0.720294| 1.048868|  2.415072|  1.121005|  1.270858| 106.6954|
|apply+cumsum | 9.401645| 9.701599| 12.380638| 12.091121| 12.873876| 115.4431|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumsums   |  1.00000| 1.000000| 1.000000|  1.00000|  1.00000| 1.000000|
|apply+cumsum | 13.05251| 9.249594| 5.126405| 10.78596| 10.13006| 1.081988|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x100,benchmark.png)
![](figures/rowCumsums,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|       lq|     mean|   median|       uq|       max|
|:----------|-------:|--------:|--------:|--------:|--------:|---------:|
|colCumsums | 835.081|  862.250| 1194.754|  896.852|  945.558|   4298.71|
|rowCumsums | 720.294| 1048.868| 2415.072| 1121.005| 1270.859| 106695.39|


|expr       |       min|       lq|     mean|   median|      uq|      max|
|:----------|---------:|--------:|--------:|--------:|-------:|--------:|
|colCumsums | 1.0000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|rowCumsums | 0.8625439| 1.216431| 2.021397| 1.249933| 1.34403| 24.82033|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 34.81 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumsums')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:32:50 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



