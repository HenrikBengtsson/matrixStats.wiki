





[matrixStats]: Benchmark report

---------------------------------------



# colAnyMissings() and rowAnyMissings() benchmarks

This report benchmark the performance of colAnyMissings() and rowAnyMissings() against alternative methods.

## Alternative methods

* colAnyMissings() and rowAnyMissings()
* apply() + anyMissing()
* colSums() + is.na() and rowSums() + is.na()

where

```r
> colAnyMissings <- function(x, ...) colAnys(x, value = NA)
```

and

```r
> rowAnyMissings <- function(x, ...) rowAnys(x, value = NA)
```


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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610685 32.7    1168576 62.5  1168576  62.5
Vcells 822491  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609234 32.6    1168576 62.5  1168576  62.5
Vcells 818615  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.009344| 0.0102370| 0.0126987| 0.0109475| 0.0112355| 0.204563|
|3  |colSums          | 0.015186| 0.0162355| 0.0176729| 0.0170690| 0.0176805| 0.047371|
|2  |apply+anyMissing | 0.128942| 0.1314975| 0.1348110| 0.1326935| 0.1344935| 0.236034|


|   |expr             |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000| 1.0000000|
|3  |colSums          |  1.625214|  1.585963|  1.39171|  1.559169|  1.573628| 0.2315717|
|2  |apply+anyMissing | 13.799444| 12.845316| 10.61613| 12.120895| 11.970406| 1.1538450|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.009707| 0.0106640| 0.0129723| 0.0111490| 0.0114550| 0.200697|
|3  |rowSums          | 0.014054| 0.0151635| 0.0161730| 0.0159275| 0.0163770| 0.045513|
|2  |apply+anyMissing | 0.129715| 0.1320290| 0.1344494| 0.1330550| 0.1345065| 0.223972|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |rowSums          |  1.447821|  1.421934|  1.246731|  1.428603|  1.429681| 0.2267747|
|2  |apply+anyMissing | 13.363037| 12.380814| 10.364333| 11.934254| 11.742165| 1.1159708|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|     lq|     mean|  median|      uq|     max|
|:--------------|-----:|------:|--------:|-------:|-------:|-------:|
|colAnyMissings | 9.344| 10.237| 12.69870| 10.9475| 11.2355| 204.563|
|rowAnyMissings | 9.707| 10.664| 12.97232| 11.1490| 11.4550| 200.697|


|expr           |      min|       lq|     mean|   median|       uq|       max|
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowAnyMissings | 1.038849| 1.041711| 1.021547| 1.018406| 1.019536| 0.9811012|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609405 32.6    1168576 62.5  1168576  62.5
Vcells 820005  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609399 32.6    1168576 62.5  1168576  62.5
Vcells 825048  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.044052| 0.0451575| 0.0461774| 0.0458905| 0.0464170| 0.081756|
|3  |colSums          | 0.114941| 0.1181970| 0.1198061| 0.1193020| 0.1211805| 0.134985|
|2  |apply+anyMissing | 1.325459| 1.3383535| 1.3458832| 1.3444165| 1.3508610| 1.451195|


|   |expr             |       min|        lq|      mean|   median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|3  |colSums          |  2.609212|  2.617439|  2.594474|  2.59971|  2.610692|  1.651072|
|2  |apply+anyMissing | 30.088509| 29.637458| 29.145910| 29.29618| 29.102721| 17.750318|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.056559| 0.0579945| 0.0590159| 0.0587230| 0.0591360| 0.072906|
|3  |rowSums          | 0.116699| 0.1182320| 0.1195363| 0.1191375| 0.1196405| 0.132614|
|2  |apply+anyMissing | 1.326656| 1.3368065| 1.3480031| 1.3442645| 1.3509500| 1.540988|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.063314|  2.038676|  2.025491|  2.028805|  2.023142|  1.818972|
|2  |apply+anyMissing | 23.456143| 23.050574| 22.841340| 22.891618| 22.844798| 21.136642|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|     uq|    max|
|:--------------|------:|-------:|--------:|-------:|------:|------:|
|colAnyMissings | 44.052| 45.1575| 46.17743| 45.8905| 46.417| 81.756|
|rowAnyMissings | 56.559| 57.9945| 59.01594| 58.7230| 59.136| 72.906|


|expr           |      min|       lq|     mean|   median|       uq|       max|
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowAnyMissings | 1.283915| 1.284272| 1.278026| 1.279633| 1.274016| 0.8917511|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609437 32.6    1168576 62.5  1168576  62.5
Vcells 820487  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609431 32.6    1168576 62.5  1168576  62.5
Vcells 825530  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.041395| 0.0423260| 0.0432921| 0.0431015| 0.0437725| 0.060897|
|3  |colSums          | 0.111788| 0.1141615| 0.1285232| 0.1312910| 0.1365385| 0.168255|
|2  |apply+anyMissing | 0.632177| 0.6380175| 0.6466061| 0.6412815| 0.6472690| 0.775037|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.700519|  2.697196|  2.968745|  3.046089|  3.119276|  2.762944|
|2  |apply+anyMissing | 15.271820| 15.073891| 14.935899| 14.878403| 14.787115| 12.727014|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.055846| 0.0571275| 0.0605841| 0.0578250| 0.0658080| 0.095237|
|3  |rowSums          | 0.116857| 0.1180465| 0.1199407| 0.1191485| 0.1198435| 0.152422|
|2  |apply+anyMissing | 0.644080| 0.6617815| 0.6743151| 0.6680170| 0.6838060| 0.777021|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums          |  2.092487|  2.066369|  1.979739|  2.060501|  1.821108| 1.600449|
|2  |apply+anyMissing | 11.533145| 11.584290| 11.130232| 11.552391| 10.390925| 8.158814|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|      uq|    max|
|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|colAnyMissings | 41.395| 42.3260| 43.29208| 43.1015| 43.7725| 60.897|
|rowAnyMissings | 55.846| 57.1275| 60.58410| 57.8250| 65.8080| 95.237|


|expr           |    min|       lq|     mean|   median|      uq|      max|
|:--------------|------:|--------:|--------:|--------:|-------:|--------:|
|colAnyMissings | 1.0000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowAnyMissings | 1.3491| 1.349702| 1.399427| 1.341601| 1.50341| 1.563903|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609476 32.6    1168576 62.5  1168576  62.5
Vcells 821181  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609470 32.6    1168576 62.5  1168576  62.5
Vcells 826224  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   | 0.051480| 0.0530525| 0.0550414| 0.0547375| 0.0561255|  0.063690|
|3  |colSums          | 0.125494| 0.1276265| 0.1315585| 0.1305940| 0.1336170|  0.152004|
|2  |apply+anyMissing | 7.803891| 7.9317100| 8.1360127| 7.9880550| 8.0677600| 11.432549|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |colSums          |   2.437723|   2.405664|   2.390174|   2.385823|   2.380683|   2.386623|
|2  |apply+anyMissing | 151.590734| 149.506809| 147.816266| 145.933866| 143.745000| 179.503046|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |rowAnyMissings   | 0.067043| 0.0685865| 0.0713149| 0.069903| 0.071543|  0.105525|
|3  |rowSums          | 0.130008| 0.1317850| 0.1352647| 0.134459| 0.136640|  0.158793|
|2  |apply+anyMissing | 7.799093| 7.9491030| 8.1764188| 8.015826| 8.100770| 11.420414|


|   |expr             |        min|         lq|       mean|     median|       uq|       max|
|:--|:----------------|----------:|----------:|----------:|----------:|--------:|---------:|
|1  |rowAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.0000|   1.00000|
|3  |rowSums          |   1.939173|   1.921442|   1.896725|   1.923508|   1.9099|   1.50479|
|2  |apply+anyMissing | 116.329714| 115.898945| 114.652354| 114.670701| 113.2294| 108.22472|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|      uq|     max|
|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|colAnyMissings | 51.480| 53.0525| 55.04139| 54.7375| 56.1255|  63.690|
|rowAnyMissings | 67.043| 68.5865| 71.31488| 69.9030| 71.5430| 105.525|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAnyMissings | 1.302312| 1.292804| 1.295659| 1.277059| 1.274697| 1.656853|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609510 32.6    1168576 62.5  1168576  62.5
Vcells 821640  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609504 32.6    1168576 62.5  1168576  62.5
Vcells 871683  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|       mean|     median|         uq|       max|
|:--|:----------------|---------:|---------:|----------:|----------:|----------:|---------:|
|1  |colAnyMissings   |  0.350835|  0.359133|  0.3629427|  0.3616435|  0.3654095|  0.390548|
|3  |colSums          |  1.020984|  1.024728|  1.0350652|  1.0328735|  1.0425335|  1.080154|
|2  |apply+anyMissing | 12.722643| 12.832627| 13.3546702| 12.8816515| 12.9374425| 19.167599|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.910154|  2.853338|  2.851869|  2.856054|  2.853055|  2.765739|
|2  |apply+anyMissing | 36.263893| 35.732243| 36.795529| 35.619751| 35.405326| 49.078728|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|         lq|       mean|     median|         uq|       max|
|:--|:----------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |rowAnyMissings   |  0.472609|  0.4752215|  0.4816428|  0.4792115|  0.4855625|  0.507984|
|3  |rowSums          |  1.038764|  1.0410095|  1.0533785|  1.0485020|  1.0575565|  1.229289|
|2  |apply+anyMissing | 12.792239| 12.9173450| 13.5122749| 12.9961465| 13.0701400| 19.241894|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.197935|  2.190577|  2.187053|  2.187973|  2.178003|  2.419936|
|2  |apply+anyMissing | 27.067278| 27.181735| 28.054554| 27.119855| 26.917524| 37.878937|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|       lq|     mean|   median|       uq|     max|
|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|colAnyMissings | 350.835| 359.1330| 362.9427| 361.6435| 365.4095| 390.548|
|rowAnyMissings | 472.609| 475.2215| 481.6428| 479.2115| 485.5625| 507.984|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAnyMissings | 1.347098| 1.323246| 1.327049| 1.325094| 1.328817| 1.300695|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609546 32.6    1168576 62.5  1168576  62.5
Vcells 822190  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609540 32.6    1168576 62.5  1168576  62.5
Vcells 872233  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|        max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|----------:|
|1  |colAnyMissings   | 0.332643| 0.3355785| 0.3392789| 0.3376805| 0.341538|   0.355532|
|3  |colSums          | 0.995649| 1.0024005| 1.0133217| 1.0084260| 1.016832|   1.077128|
|2  |apply+anyMissing | 5.868575| 5.8999240| 7.2489418| 5.9263940| 6.002757| 109.912130|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums          |  2.993146|  2.987082|  2.986692|  2.986332|  2.977213|   3.029623|
|2  |apply+anyMissing | 17.642262| 17.581353| 21.365731| 17.550300| 17.575662| 309.148347|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings   | 0.470432| 0.4742845| 0.4785806| 0.477809| 0.4804805| 0.503586|
|3  |rowSums          | 1.036069| 1.0376000| 1.0450657| 1.041687| 1.0486565| 1.082601|
|2  |apply+anyMissing | 5.924147| 5.9540400| 6.3381387| 5.988913| 6.1185395| 9.620931|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  2.202378|  2.187716|  2.183677|  2.180133|  2.182516|  2.149784|
|2  |apply+anyMissing | 12.592993| 12.553731| 13.243617| 12.534116| 12.734210| 19.104842|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|       lq|     mean|   median|       uq|     max|
|:--------------|-------:|--------:|--------:|--------:|--------:|-------:|
|colAnyMissings | 332.643| 335.5785| 339.2789| 337.6805| 341.5380| 355.532|
|rowAnyMissings | 470.432| 474.2845| 478.5806| 477.8090| 480.4805| 503.586|


|expr           |      min|       lq|     mean|   median|       uq|     max|
|:--------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowAnyMissings | 1.414225| 1.413334| 1.410582| 1.414974| 1.406814| 1.41643|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609593 32.6    1168576 62.5  1168576  62.5
Vcells 937908  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609578 32.6    1168576 62.5  1168576  62.5
Vcells 938036  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.009443| 0.0104000| 0.0110701| 0.0111310| 0.0114855| 0.021380|
|3  |colSums          | 0.015062| 0.0159365| 0.0170921| 0.0168885| 0.0174430| 0.050521|
|2  |apply+anyMissing | 0.131060| 0.1325545| 0.1353638| 0.1335515| 0.1355385| 0.223406|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.595044|  1.532356|  1.543987|  1.517249|  1.518698|  2.363003|
|2  |apply+anyMissing | 13.879064| 12.745625| 12.227842| 11.998158| 11.800836| 10.449298|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.009805| 0.0109960| 0.0114654| 0.0114905| 0.0117785| 0.020554|
|3  |rowSums          | 0.013661| 0.0149635| 0.0160506| 0.0157185| 0.0162535| 0.041414|
|2  |apply+anyMissing | 0.131037| 0.1331700| 0.1362652| 0.1338570| 0.1353300| 0.228866|


|   |expr             |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|3  |rowSums          |  1.393269|  1.360813|  1.399918|  1.367956|  1.37993|  2.014888|
|2  |apply+anyMissing | 13.364304| 12.110768| 11.884913| 11.649363| 11.48958| 11.134864|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |   min|     lq|     mean|  median|      uq|    max|
|:--------------|-----:|------:|--------:|-------:|-------:|------:|
|colAnyMissings | 9.443| 10.400| 11.07013| 11.1310| 11.4855| 21.380|
|rowAnyMissings | 9.805| 10.996| 11.46539| 11.4905| 11.7785| 20.554|


|expr           |      min|       lq|     mean|   median|      uq|       max|
|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|rowAnyMissings | 1.038335| 1.057308| 1.035705| 1.032297| 1.02551| 0.9613658|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609621 32.6    1168576 62.5  1168576  62.5
Vcells 938716  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609615 32.6    1168576 62.5  1168576  62.5
Vcells 948759  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.060169| 0.061071| 0.0632175| 0.0622585| 0.0629495| 0.103730|
|3  |colSums          | 0.108360| 0.110218| 0.1128573| 0.1125935| 0.1141750| 0.130755|
|2  |apply+anyMissing | 1.337492| 1.348689| 1.4132547| 1.3547555| 1.3625185| 6.925936|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.800927|  1.804752|  1.785222|  1.808484|  1.813756|  1.260532|
|2  |apply+anyMissing | 22.228922| 22.083952| 22.355431| 21.760169| 21.644628| 66.768881|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.076439| 0.0777525| 0.0792982| 0.0785470| 0.0790830| 0.101616|
|3  |rowSums          | 0.105487| 0.1068655| 0.1094266| 0.1076495| 0.1082725| 0.146404|
|2  |apply+anyMissing | 1.340179| 1.3607485| 1.4268505| 1.3664435| 1.3794790| 6.951063|


|   |expr             |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|3  |rowSums          |  1.380015|  1.374432|  1.379939|  1.370511|  1.36910|  1.440757|
|2  |apply+anyMissing | 17.532660| 17.501026| 17.993481| 17.396508| 17.44343| 68.405202|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|      uq|     max|
|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|colAnyMissings | 60.169| 61.0710| 63.21751| 62.2585| 62.9495| 103.730|
|rowAnyMissings | 76.439| 77.7525| 79.29819| 78.5470| 79.0830| 101.616|


|expr           |      min|       lq|     mean|   median|       uq|       max|
|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowAnyMissings | 1.270405| 1.273149| 1.254371| 1.261627| 1.256293| 0.9796202|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609653 32.6    1168576 62.5  1168576  62.5
Vcells 939646  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609647 32.6    1168576 62.5  1168576  62.5
Vcells 949689  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.057688| 0.0587050| 0.0598161| 0.0593990| 0.0599950| 0.071069|
|3  |colSums          | 0.111128| 0.1136520| 0.1528183| 0.1549725| 0.1905020| 0.222235|
|2  |apply+anyMissing | 0.625462| 0.6343295| 0.6744907| 0.6381890| 0.6414705| 4.079279|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.926362|  1.935985|  2.554802|  2.609009|  3.175298|  3.127032|
|2  |apply+anyMissing | 10.842151| 10.805374| 11.276072| 10.744103| 10.692066| 57.398852|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   | 0.075703| 0.0868535| 0.0870217| 0.0889090| 0.089665| 0.117115|
|3  |rowSums          | 0.105606| 0.1067225| 0.1080018| 0.1075345| 0.108275| 0.127592|
|2  |apply+anyMissing | 0.630051| 0.6368185| 0.6758557| 0.6396110| 0.644205| 4.065095|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowSums          | 1.395004| 1.228765| 1.241091| 1.209490| 1.207550|  1.089459|
|2  |apply+anyMissing | 8.322669| 7.332099| 7.766520| 7.193996| 7.184576| 34.710285|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean| median|     uq|     max|
|:--------------|------:|-------:|--------:|------:|------:|-------:|
|colAnyMissings | 57.688| 58.7050| 59.81610| 59.399| 59.995|  71.069|
|rowAnyMissings | 75.703| 86.8535| 87.02169| 88.909| 89.665| 117.115|


|expr           |      min|       lq|     mean|  median|       uq|      max|
|:--------------|--------:|--------:|--------:|-------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowAnyMissings | 1.312283| 1.479491| 1.454821| 1.49681| 1.494541| 1.647906|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609692 32.6    1168576 62.5  1168576  62.5
Vcells 939673  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609686 32.6    1168576 62.5  1168576  62.5
Vcells 949716  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   | 0.069939| 0.0807875| 0.0825449| 0.0821785| 0.0837425|  0.102288|
|3  |colSums          | 0.114383| 0.1252585| 0.1350272| 0.1328365| 0.1414275|  0.182081|
|2  |apply+anyMissing | 8.111161| 8.2425155| 8.4216957| 8.2996025| 8.3716975| 11.551319|


|   |expr             |        min|         lq|       mean|     median|        uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|---------:|----------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|   1.000000|
|3  |colSums          |   1.635468|   1.550469|   1.635802|   1.616439|  1.688838|   1.780082|
|2  |apply+anyMissing | 115.974792| 102.027114| 102.025584| 100.994816| 99.969520| 112.929366|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   | 0.086395| 0.087977| 0.0906930| 0.0893255| 0.0914295|  0.131288|
|3  |rowSums          | 0.118423| 0.119482| 0.1236335| 0.1222320| 0.1249565|  0.150507|
|2  |apply+anyMissing | 8.149237| 8.247519| 8.5818359| 8.3219710| 8.5816675| 22.726919|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums          |  1.370716|  1.358105|  1.363209|  1.368389|  1.366698|   1.146388|
|2  |apply+anyMissing | 94.325331| 93.746314| 94.625130| 93.164561| 93.861035| 173.107359|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |    min|      lq|     mean|  median|      uq|     max|
|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|colAnyMissings | 69.939| 80.7875| 82.54494| 82.1785| 83.7425| 102.288|
|rowAnyMissings | 86.395| 87.9770| 90.69299| 89.3255| 91.4295| 131.288|


|expr           |      min|       lq|    mean|   median|       uq|      max|
|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|rowAnyMissings | 1.235291| 1.088993| 1.09871| 1.086969| 1.091793| 1.283513|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609726 32.6    1168576 62.5  1168576  62.5
Vcells 940785  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609720 32.6    1168576 62.5  1168576  62.5
Vcells 1040828  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|         lq|       mean|     median|        uq|       max|
|:--|:----------------|---------:|----------:|----------:|----------:|---------:|---------:|
|1  |colAnyMissings   |  0.515405|  0.5196320|  0.5330062|  0.5276545|  0.544200|  0.585636|
|3  |colSums          |  0.966134|  0.9807135|  0.9914164|  0.9890790|  1.000082|  1.040383|
|2  |apply+anyMissing | 12.948419| 13.0730540| 14.1314097| 13.1225720| 13.238048| 18.875922|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.874514|  1.887323|  1.860047|  1.874482|  1.837711|  1.776501|
|2  |apply+anyMissing | 25.122804| 25.158293| 26.512658| 24.869630| 24.325705| 32.231492|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowAnyMissings   |  0.665014|  0.6698065|  0.6807333|  0.6747820|  0.6872170|   0.733573|
|3  |rowSums          |  0.914799|  0.9203055|  0.9325052|  0.9280665|  0.9413395|   0.984021|
|2  |apply+anyMissing | 13.008469| 13.1774775| 15.4455432| 13.4189585| 14.3566570| 119.329168|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums          |  1.375609|  1.373987|  1.369854|  1.375358|  1.369785|   1.341408|
|2  |apply+anyMissing | 19.561196| 19.673559| 22.689566| 19.886361| 20.891010| 162.668430|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|       lq|     mean|   median|      uq|     max|
|:--------------|-------:|--------:|--------:|--------:|-------:|-------:|
|colAnyMissings | 515.405| 519.6320| 533.0062| 527.6545| 544.200| 585.636|
|rowAnyMissings | 665.014| 669.8065| 680.7333| 674.7820| 687.217| 733.573|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAnyMissings | 1.290275| 1.289002| 1.277159| 1.278833| 1.262802| 1.252609|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609762 32.6    1168576 62.5  1168576  62.5
Vcells 940809  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 2, FUN = anyMissing), 
+     colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  609756 32.6    1168576 62.5  1168576  62.5
Vcells 1040852  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), 
+     `apply+anyMissing` = apply(X, MARGIN = 1, FUN = anyMissing), 
+     rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.495923| 0.500022| 0.5093018| 0.5071395| 0.513529| 0.557113|
|3  |colSums          | 1.250391| 1.419491| 1.5111008| 1.5103440| 1.598170| 1.791116|
|2  |apply+anyMissing | 5.873991| 5.917209| 6.5728385| 5.9364145| 5.998553| 9.444843|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.521341|  2.838858|  2.967005|  2.978163|  3.112132|  3.214996|
|2  |apply+anyMissing | 11.844563| 11.833897| 12.905587| 11.705683| 11.681041| 16.953191|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   | 0.665945| 0.6724070| 0.6816943| 0.6777395| 0.686528| 0.734096|
|3  |rowSums          | 0.917122| 0.9213695| 0.9295920| 0.9294120| 0.935043| 0.994494|
|2  |apply+anyMissing | 6.192490| 6.2447300| 6.9350478| 6.2840020| 6.385606| 9.831236|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowAnyMissings   | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowSums          | 1.377174| 1.370256|  1.363649| 1.371341| 1.361988|  1.354719|
|2  |apply+anyMissing | 9.298801| 9.287128| 10.173252| 9.272002| 9.301305| 13.392303|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr           |     min|      lq|     mean|   median|      uq|     max|
|:--------------|-------:|-------:|--------:|--------:|-------:|-------:|
|colAnyMissings | 495.923| 500.022| 509.3018| 507.1395| 513.529| 557.113|
|rowAnyMissings | 665.945| 672.407| 681.6943| 677.7395| 686.528| 734.096|


|expr           |      min|       lq|     mean|   median|       uq|      max|
|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAnyMissings | 1.342839| 1.344755| 1.338488| 1.336397| 1.336883| 1.317679|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 34.03 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnyMissings')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:29:37 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



