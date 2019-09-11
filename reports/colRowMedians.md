




[matrixStats]: Benchmark report

---------------------------------------



# colMedians() and rowMedians() benchmarks

This report benchmark the performance of colMedians() and rowMedians() against alternative methods.

## Alternative methods

* apply() + median()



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
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3177030 169.7    4823098 257.6  4823098 257.6
Vcells 6231984  47.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175147 169.6    4823098 257.6  4823098 257.6
Vcells 6226422  47.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMedians   | 0.001711| 0.0024715| 0.0038425| 0.0030365| 0.004833| 0.012082|
|2  |apply+median | 0.294790| 0.3250210| 0.3620727| 0.3589215| 0.392254| 0.531834|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMedians   |   1.0000|   1.0000|  1.00000|   1.0000|  1.0000|  1.00000|
|2  |apply+median | 172.2911| 131.5076| 94.22841| 118.2024| 81.1616| 44.01871|
_Table: Benchmarking of rowMedians() and apply+median() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians   | 0.001782| 0.0021550| 0.0033730| 0.0035515| 0.0039675| 0.013235|
|2  |apply+median | 0.299695| 0.3044265| 0.3217697| 0.3138340| 0.3174465| 0.678090|


|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   |   1.000|   1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 168.179| 141.2652| 95.39627| 88.36661| 80.01172| 51.23461|
_Figure: Benchmarking of colMedians() and apply+median() on integer+10x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x10,benchmark.png)
![](figures/rowMedians,integer,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|    max|
|:--|:----------|-----:|------:|-------:|------:|------:|------:|
|1  |colMedians | 1.711| 2.4715| 3.84250| 3.0365| 4.8330| 12.082|
|2  |rowMedians | 1.782| 2.1550| 3.37298| 3.5515| 3.9675| 13.235|


|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMedians | 1.041496| 0.8719401| 0.8778087| 1.169603| 0.8209187| 1.095431|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3173762 169.5    4823098 257.6  4823098 257.6
Vcells 5842949  44.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3173756 169.5    4823098 257.6  4823098 257.6
Vcells 5847992  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|       max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMedians   | 0.129535| 0.1334695| 0.1365322| 0.1366125| 0.137976|  0.159086|
|2  |apply+median | 3.135094| 3.1815025| 3.3040187| 3.2060880| 3.270724| 10.822026|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 24.20268| 23.83693| 24.19956| 23.46848| 23.70502| 68.02626|
_Table: Benchmarking of rowMedians() and apply+median() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMedians   | 0.129776| 0.1333535| 0.1398785| 0.137732| 0.1423075|  0.178343|
|2  |apply+median | 3.089520| 3.1800935| 3.3444179| 3.213434| 3.3074545| 10.663782|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|2  |apply+median | 23.80656| 23.84709| 23.90944| 23.33106| 23.2416| 59.79367|
_Figure: Benchmarking of colMedians() and apply+median() on integer+100x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x100,benchmark.png)
![](figures/rowMedians,integer,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 129.535| 133.4695| 136.5322| 136.6125| 137.9760| 159.086|
|2  |rowMedians | 129.776| 133.3535| 139.8785| 137.7320| 142.3075| 178.343|


|   |expr       |      min|        lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.001861| 0.9991309| 1.024509| 1.008195| 1.031393| 1.121048|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174491 169.6    4823098 257.6  4823098 257.6
Vcells 5846458  44.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174485 169.6    4823098 257.6  4823098 257.6
Vcells 5851501  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMedians   | 0.110804| 0.1181490| 0.1200400| 0.1202560| 0.1216315| 0.134185|
|2  |apply+median | 0.523524| 0.5404815| 0.5534637| 0.5519005| 0.5622195| 0.756405|


|   |expr         |      min|       lq|    mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |colMedians   | 1.000000| 1.000000| 1.00000| 1.00000| 1.000000| 1.000000|
|2  |apply+median | 4.724775| 4.574575| 4.61066| 4.58938| 4.622318| 5.637031|
_Table: Benchmarking of rowMedians() and apply+median() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowMedians   | 0.117333| 0.1195280| 0.1217672| 0.121969| 0.122909| 0.163262|
|2  |apply+median | 0.533243| 0.5414625| 0.5557463| 0.553524| 0.565875| 0.721791|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+median | 4.544698| 4.530005| 4.564006| 4.538235| 4.604016| 4.421059|
_Figure: Benchmarking of colMedians() and apply+median() on integer+1000x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x10,benchmark.png)
![](figures/rowMedians,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|  median|       uq|     max|
|:--|:----------|-------:|-------:|--------:|-------:|--------:|-------:|
|1  |colMedians | 110.804| 118.149| 120.0400| 120.256| 121.6315| 134.185|
|2  |rowMedians | 117.333| 119.528| 121.7672| 121.969| 122.9090| 163.262|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 1.058924| 1.011672| 1.014389| 1.014245| 1.010503| 1.216693|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174679 169.6    4823098 257.6  4823098 257.6
Vcells 5847137  44.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174673 169.6    4823098 257.6  4823098 257.6
Vcells 5852180  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|         lq|       mean|    median|        uq|       max|
|:--|:------------|---------:|----------:|----------:|---------:|---------:|---------:|
|1  |colMedians   |  0.134067|  0.1468045|  0.1613846|  0.162717|  0.169032|   0.29647|
|2  |apply+median | 26.069842| 29.5057070| 32.8852296| 29.840781| 30.830965| 235.70674|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+median | 194.4538| 200.9864| 203.7694| 183.3907| 182.3972| 795.0441|
_Table: Benchmarking of rowMedians() and apply+median() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|       mean|     median|         uq|       max|
|:--|:------------|---------:|---------:|----------:|----------:|----------:|---------:|
|1  |rowMedians   |  0.139521|  0.149138|  0.1606941|  0.1632305|  0.1721155|  0.185996|
|2  |apply+median | 28.295033| 29.351764| 30.7572544| 29.7015225| 30.6513635| 37.322971|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.000|   1.0000|
|2  |apply+median | 202.8012| 196.8094| 191.4025| 181.9606| 178.086| 200.6654|
_Figure: Benchmarking of colMedians() and apply+median() on integer+10x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,10x1000,benchmark.png)
![](figures/rowMedians,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 134.067| 146.8045| 161.3846| 162.7170| 169.0320| 296.470|
|2  |rowMedians | 139.521| 149.1380| 160.6941| 163.2305| 172.1155| 185.996|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.040681| 1.015895| 0.9957218| 1.003156| 1.018242| 0.6273687|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174878 169.6    4823098 257.6  4823098 257.6
Vcells 5847641  44.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3174866 169.6    4823098 257.6  4823098 257.6
Vcells 5897674  45.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMedians   |  1.279077|  1.371523|  1.383655|  1.380272|  1.391689|  1.652314|
|2  |apply+median | 31.085904| 33.448419| 35.203530| 33.630552| 34.448537| 52.621553|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 24.30339| 24.38779| 25.44243| 24.36516| 24.75305| 31.84719|
_Table: Benchmarking of rowMedians() and apply+median() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMedians   |  1.337162|  1.383319|  1.406415|  1.401075|  1.424826|  1.485195|
|2  |apply+median | 30.045616| 33.160421| 35.040341| 33.499725| 34.533353| 45.578174|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 22.46969| 23.97164| 24.91465| 23.91002| 24.23688| 30.68834|
_Figure: Benchmarking of colMedians() and apply+median() on integer+100x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,100x1000,benchmark.png)
![](figures/rowMedians,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.279077| 1.371523| 1.383655| 1.380272| 1.391689| 1.652314|
|2  |rowMedians | 1.337162| 1.383319| 1.406415| 1.401075| 1.424826| 1.485195|


|   |expr       |      min|       lq|    mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.045412| 1.008601| 1.01645| 1.015072| 1.023811| 0.8988576|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175060 169.6    4823098 257.6  4823098 257.6
Vcells 5848206  44.7   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175048 169.6    4823098 257.6  4823098 257.6
Vcells 5898239  45.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians   | 1.162423| 1.172041| 1.195195| 1.200192| 1.211365|  1.335459|
|2  |apply+median | 5.193197| 5.270815| 5.549136| 5.362402| 5.436303| 13.329423|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+median | 4.467562| 4.497127| 4.642872| 4.467952| 4.487749| 9.981155|
_Table: Benchmarking of rowMedians() and apply+median() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians   | 1.203723| 1.217246| 1.244856| 1.227961| 1.258123|  1.702868|
|2  |apply+median | 5.210343| 5.303332| 5.593976| 5.394066| 5.462613| 13.516684|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+median | 4.328523| 4.356829| 4.493673| 4.392703| 4.341873| 7.937599|
_Figure: Benchmarking of colMedians() and apply+median() on integer+1000x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,integer,1000x100,benchmark.png)
![](figures/rowMedians,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.162423| 1.172041| 1.195195| 1.200192| 1.211365| 1.335459|
|2  |rowMedians | 1.203723| 1.217246| 1.244856| 1.227961| 1.258123| 1.702868|


|   |expr       |      min|      lq|     mean|   median|     uq|      max|
|:--|:----------|--------:|-------:|--------:|--------:|------:|--------:|
|1  |colMedians | 1.000000| 1.00000| 1.000000| 1.000000| 1.0000| 1.000000|
|2  |rowMedians | 1.035529| 1.03857| 1.041551| 1.023136| 1.0386| 1.275118|
_Figure: Benchmarking of colMedians() and rowMedians() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,integer,1000x100,benchmark.png)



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
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175254 169.6    4823098 257.6  4823098 257.6
Vcells 5964593  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175239 169.6    4823098 257.6  4823098 257.6
Vcells 5964721  45.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMedians   | 0.002514| 0.002997| 0.0041254| 0.0035055| 0.0050285| 0.015071|
|2  |apply+median | 0.307578| 0.310985| 0.3158763| 0.3130885| 0.3152890| 0.513385|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians   |   1.0000|   1.0000|  1.0000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 122.3461| 103.7654| 76.5694| 89.31351| 62.70041| 34.06443|
_Table: Benchmarking of rowMedians() and apply+median() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMedians   | 0.002534| 0.0032170| 0.0045017| 0.0047795| 0.0052990| 0.014777|
|2  |apply+median | 0.307897| 0.3122295| 0.3233444| 0.3182130| 0.3270145| 0.511024|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   |   1.0000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 121.5063| 97.05611| 71.82766| 66.57872| 61.71249| 34.58239|
_Figure: Benchmarking of colMedians() and apply+median() on double+10x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x10,benchmark.png)
![](figures/rowMedians,double,10x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|    lq|    mean| median|     uq|    max|
|:--|:----------|-----:|-----:|-------:|------:|------:|------:|
|1  |colMedians | 2.514| 2.997| 4.12536| 3.5055| 5.0285| 15.071|
|2  |rowMedians | 2.534| 3.217| 4.50167| 4.7795| 5.2990| 14.777|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMedians | 1.007955| 1.073407| 1.091219| 1.363429| 1.053793| 0.9804923|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175444 169.6    4823098 257.6  4823098 257.6
Vcells 5964715  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175438 169.6    4823098 257.6  4823098 257.6
Vcells 5974758  45.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colMedians   | 0.213485| 0.2227715| 0.2259823| 0.225554| 0.2283445|  0.243829|
|2  |apply+median | 3.408947| 3.5531480| 3.7022288| 3.579080| 3.6422065| 11.720917|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 15.96809| 15.94974| 16.38282| 15.86795| 15.95049| 48.07023|
_Table: Benchmarking of rowMedians() and apply+median() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMedians   | 0.207255| 0.2126965| 0.2159089| 0.2149545| 0.2197155|  0.234163|
|2  |apply+median | 3.273959| 3.3216765| 3.4911493| 3.3826465| 3.4247835| 11.342539|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 15.79677| 15.61698| 16.16955| 15.73657| 15.58736| 48.43865|
_Figure: Benchmarking of colMedians() and apply+median() on double+100x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x100,benchmark.png)
![](figures/rowMedians,double,100x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMedians | 207.255| 212.6965| 215.9089| 214.9545| 219.7155| 234.163|
|1  |colMedians | 213.485| 222.7715| 225.9823| 225.5540| 228.3445| 243.829|


|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMedians | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colMedians | 1.03006| 1.047368| 1.046656| 1.04931| 1.039273| 1.041279|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175639 169.6    4823098 257.6  4823098 257.6
Vcells 5965619  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175627 169.6    4823098 257.6  4823098 257.6
Vcells 5975652  45.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMedians   | 0.196116| 0.2043245| 0.2123857| 0.208194| 0.2110050| 0.291303|
|2  |apply+median | 0.696521| 0.7184805| 0.7503181| 0.730300| 0.7395715| 1.758189|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMedians   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+median | 3.551577| 3.51637| 3.532809| 3.507786| 3.504995| 6.035602|
_Table: Benchmarking of rowMedians() and apply+median() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMedians   | 0.186639| 0.198217| 0.2011959| 0.2000555| 0.2027900| 0.237917|
|2  |apply+median | 0.615446| 0.628612| 0.6410753| 0.6358965| 0.6476505| 0.832092|


|   |expr         |      min|       lq|     mean| median|     uq|      max|
|:--|:------------|--------:|--------:|--------:|------:|------:|--------:|
|1  |rowMedians   | 1.000000| 1.000000| 1.000000| 1.0000| 1.0000| 1.000000|
|2  |apply+median | 3.297521| 3.171332| 3.186324| 3.1786| 3.1937| 3.497405|
_Figure: Benchmarking of colMedians() and apply+median() on double+1000x10 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x10,benchmark.png)
![](figures/rowMedians,double,1000x10,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowMedians | 186.639| 198.2170| 201.1959| 200.0555| 202.790| 237.917|
|1  |colMedians | 196.116| 204.3245| 212.3857| 208.1940| 211.005| 291.303|


|   |expr       |      min|       lq|     mean|   median|      uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowMedians | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMedians | 1.050777| 1.030812| 1.055616| 1.040681| 1.04051| 1.224389|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175821 169.7    4823098 257.6  4823098 257.6
Vcells 5966650  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3175815 169.7    4823098 257.6  4823098 257.6
Vcells 5976693  45.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|       mean|    median|         uq|       max|
|:--|:------------|---------:|---------:|----------:|---------:|----------:|---------:|
|1  |colMedians   |  0.222037|  0.231852|  0.2434508|  0.240609|  0.2484495|  0.347971|
|2  |apply+median | 28.984020| 29.822360| 32.2189772| 30.736877| 33.6595700| 45.611479|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+median | 130.5369| 128.6267| 132.3428| 127.7462| 135.4785| 131.0784|
_Table: Benchmarking of rowMedians() and apply+median() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|         lq|       mean|     median|        uq|       max|
|:--|:------------|--------:|----------:|----------:|----------:|---------:|---------:|
|1  |rowMedians   |  0.23162|  0.2434315|  0.2513885|  0.2516265|  0.257131|  0.346719|
|2  |apply+median | 30.68545| 31.0860790| 32.7753843| 31.5918410| 33.234813| 43.540998|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMedians   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |apply+median | 132.4819| 127.6995| 130.3774| 125.5505| 129.2525| 125.5801|
_Figure: Benchmarking of colMedians() and apply+median() on double+10x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,10x1000,benchmark.png)
![](figures/rowMedians,double,10x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|       uq|     max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 222.037| 231.8520| 243.4508| 240.6090| 248.4495| 347.971|
|2  |rowMedians | 231.620| 243.4315| 251.3885| 251.6265| 257.1310| 346.719|


|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMedians | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMedians | 1.04316| 1.049943| 1.032605| 1.04579| 1.034943| 0.996402|
_Figure: Benchmarking of colMedians() and rowMedians() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3176020 169.7    4823098 257.6  4823098 257.6
Vcells 5966790  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3176008 169.7    4823098 257.6  4823098 257.6
Vcells 6066823  46.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|     mean|    median|       uq|       max|
|:--|:------------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |colMedians   |  2.089263|  2.179882|  2.20321|  2.194308|  2.23206|  2.338915|
|2  |apply+median | 32.727107| 35.488872| 37.25960| 35.774807| 36.51938| 45.715617|


|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMedians   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|2  |apply+median | 15.66443| 16.28018| 16.9115| 16.30346| 16.36128| 19.54565|
_Table: Benchmarking of rowMedians() and apply+median() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |       min|        lq|      mean|    median|        uq|        max|
|:--|:------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMedians   |  1.998129|  2.231154|  2.476644|  2.308943|  2.392842|   3.691285|
|2  |apply+median | 31.669473| 35.068327| 42.032005| 35.420111| 42.114567| 243.085891|


|   |expr         |      min|       lq|     mean|  median|       uq|    max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|------:|
|1  |rowMedians   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.000|
|2  |apply+median | 15.84956| 15.71757| 16.97135| 15.3404| 17.60023| 65.854|
_Figure: Benchmarking of colMedians() and apply+median() on double+100x1000 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,100x1000,benchmark.png)
![](figures/rowMedians,double,100x1000,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 2.089263| 2.179882| 2.203210| 2.194308| 2.232060| 2.338915|
|2  |rowMedians | 1.998129| 2.231154| 2.476644| 2.308943| 2.392842| 3.691285|


|   |expr       |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMedians | 0.9563798| 1.023521| 1.124107| 1.052242| 1.072033| 1.578204|
_Figure: Benchmarking of colMedians() and rowMedians() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3176202 169.7    4823098 257.6  4823098 257.6
Vcells 5968011  45.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMedians = colMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 2L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3176190 169.7    4823098 257.6  4823098 257.6
Vcells 6068044  46.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMedians = rowMedians(X, na.rm = FALSE), `apply+median` = apply(X, MARGIN = 1L, 
+     FUN = median, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMedians() and apply+median() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMedians   | 1.988723| 2.064777| 2.123668| 2.087695| 2.135200|  2.849902|
|2  |apply+median | 6.296663| 6.377491| 6.733738| 6.435583| 6.533938| 13.694167|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+median | 3.166184| 3.088707| 3.170805| 3.082626| 3.060106| 4.805136|
_Table: Benchmarking of rowMedians() and apply+median() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMedians   | 1.967648| 2.101330| 2.272789| 2.147640| 2.335323|  3.516807|
|2  |apply+median | 6.144464| 6.486266| 7.650521| 6.690563| 8.099174| 14.620479|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowMedians   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |apply+median | 3.122746| 3.086742| 3.366138| 3.11531| 3.468118| 4.157316|
_Figure: Benchmarking of colMedians() and apply+median() on double+1000x100 data  as well as rowMedians() and apply+median() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMedians,double,1000x100,benchmark.png)
![](figures/rowMedians,double,1000x100,benchmark.png)
_Table: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMedians | 1.988723| 2.064777| 2.123668| 2.087695| 2.135200| 2.849902|
|2  |rowMedians | 1.967648| 2.101330| 2.272789| 2.147640| 2.335323| 3.516807|


|   |expr       |       min|       lq|     mean|   median|       uq|     max|
|:--|:----------|---------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMedians | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMedians | 0.9894027| 1.017703| 1.070218| 1.028714| 1.093725| 1.23401|
_Figure: Benchmarking of colMedians() and rowMedians() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMedians_vs_rowMedians,double,1000x100,benchmark.png)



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
Total processing time was 56.61 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMedians')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:08:46 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



