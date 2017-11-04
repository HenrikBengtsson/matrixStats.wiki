





[matrixStats]: Benchmark report

---------------------------------------



# colCumsums() and rowCumsums() benchmarks

This report benchmark the performance of colCumsums() and rowCumsums() against alternative methods.

## Alternative methods

* apply() + cumsum()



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569492 83.9    2637877 140.9  2637877 140.9
Vcells 2835922 21.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569118 83.8    2637877 140.9  2637877 140.9
Vcells 2835411 21.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colCumsums   | 0.001354| 0.0016380| 0.0032765| 0.002034| 0.0023205| 0.124353|
|2  |apply+cumsum | 0.030687| 0.0319215| 0.0340864| 0.032579| 0.0337170| 0.122547|


|   |expr         |      min|      lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |colCumsums   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cumsum | 22.66396| 19.4881| 10.40341| 16.01721| 14.53006| 0.9854768|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums   | 0.001323| 0.0016965| 0.0028222| 0.0020985| 0.0023825| 0.077135|
|2  |apply+cumsum | 0.029885| 0.0307940| 0.0332662| 0.0314980| 0.0322705| 0.130420|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumsum | 22.58881| 18.15149| 11.78732| 15.00977| 13.54481| 1.690802|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x10,benchmark.png)
![](figures/rowCumsums,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|     uq|     max|
|:--|:----------|-----:|------:|-------:|------:|------:|-------:|
|1  |colCumsums | 1.354| 1.6380| 3.27646| 2.0340| 2.3205| 124.353|
|2  |rowCumsums | 1.323| 1.6965| 2.82220| 2.0985| 2.3825|  77.135|


|   |expr       |       min|       lq|      mean|   median|       uq|       max|
|:--|:----------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumsums | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumsums | 0.9771049| 1.035714| 0.8613565| 1.031711| 1.026718| 0.6202906|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567681 83.8    2637877 140.9  2637877 140.9
Vcells 2451848 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1567675 83.8    2637877 140.9  2637877 140.9
Vcells 2456891 18.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums   | 0.024981| 0.0256755| 0.0288182| 0.0267050| 0.0324285| 0.046936|
|2  |apply+cumsum | 0.239082| 0.2502955| 0.3102830| 0.2608835| 0.2774290| 4.720777|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums   | 1.000000| 1.000000|  1.00000| 1.000000| 1.000000|   1.000|
|2  |apply+cumsum | 9.570554| 9.748418| 10.76692| 9.769088| 8.555098| 100.579|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumsums   | 0.027474| 0.0284335| 0.0302478| 0.029193| 0.0310305| 0.054113|
|2  |apply+cumsum | 0.238196| 0.2458585| 0.3023897| 0.252216| 0.2614750| 4.783864|


|   |expr         |     min|      lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums   | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |apply+cumsum | 8.66987| 8.64679| 9.997091| 8.639605| 8.426387| 88.40508|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x100,benchmark.png)
![](figures/rowCumsums,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean| median|      uq|    max|
|:--|:----------|------:|-------:|--------:|------:|-------:|------:|
|1  |colCumsums | 24.981| 25.6755| 28.81819| 26.705| 32.4285| 46.936|
|2  |rowCumsums | 27.474| 28.4335| 30.24777| 29.193| 31.0305| 54.113|


|   |expr       |      min|       lq|     mean|   median|        uq|     max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|-------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|
|2  |rowCumsums | 1.099796| 1.107418| 1.049607| 1.093166| 0.9568898| 1.15291|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569075 83.8    2637877 140.9  2637877 140.9
Vcells 2455742 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569069 83.8    2637877 140.9  2637877 140.9
Vcells 2460785 18.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums   | 0.024242| 0.0252495| 0.0261855| 0.0257250| 0.026305| 0.038532|
|2  |apply+cumsum | 0.158896| 0.1643210| 0.1711021| 0.1689695| 0.174550| 0.253025|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |apply+cumsum | 6.554575| 6.507891| 6.534228| 6.568299| 6.635621| 6.56662|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumsums   | 0.028973| 0.030146| 0.0311330| 0.0306235| 0.0311185| 0.049495|
|2  |apply+cumsum | 0.154221| 0.161396| 0.1670659| 0.1650470| 0.1708550| 0.247033|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |rowCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |apply+cumsum | 5.322921| 5.353811| 5.366209| 5.389554| 5.490464| 4.99107|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x10,benchmark.png)
![](figures/rowCumsums,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumsums | 24.242| 25.2495| 26.18551| 25.7250| 26.3050| 38.532|
|2  |rowCumsums | 28.973| 30.1460| 31.13295| 30.6235| 31.1185| 49.495|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.195157| 1.193925| 1.188938| 1.190418| 1.182988| 1.284517|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569187 83.9    2637877 140.9  2637877 140.9
Vcells 2456380 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569181 83.9    2637877 140.9  2637877 140.9
Vcells 2461423 18.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumsums   | 0.021353| 0.0237835| 0.0260969| 0.0260545| 0.027125| 0.043453|
|2  |apply+cumsum | 0.832872| 0.9281255| 0.9917680| 0.9787650| 1.010102| 2.741786|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|2  |apply+cumsum | 39.00492| 39.02392| 38.00333| 37.56606| 37.2388| 63.09774|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|     mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |rowCumsums   | 0.022124| 0.0245645| 0.026658| 0.0259860| 0.0273205| 0.043171|
|2  |apply+cumsum | 0.848729| 0.9433410| 1.011486| 0.9904325| 1.0295950| 2.838453|


|   |expr         |      min|       lq|     mean|   median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|2  |apply+cumsum | 38.36237| 38.40261| 37.94306| 38.11408| 37.6858| 65.74907|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,10x1000,benchmark.png)
![](figures/rowCumsums,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|      uq|    max|
|:--|:----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCumsums | 22.124| 24.5645| 26.65801| 25.9860| 27.3205| 43.171|
|1  |colCumsums | 21.353| 23.7835| 26.09687| 26.0545| 27.1250| 43.453|


|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowCumsums | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.000000|
|1  |colCumsums | 0.965151| 0.9682062| 0.9789504| 1.002636| 0.9928442| 1.006532|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569294 83.9    2637877 140.9  2637877 140.9
Vcells 2456821 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569288 83.9    2637877 140.9  2637877 140.9
Vcells 2506864 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumsums   | 0.215669| 0.237822| 0.4079577| 0.2407825| 0.2476345| 4.926982|
|2  |apply+cumsum | 2.138059| 2.289709| 2.7052921| 2.3417315| 2.4239200| 7.202900|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumsum | 9.913613| 9.627827| 6.631305| 9.725505| 9.788297| 1.461929|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|        max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|----------:|
|1  |rowCumsums   | 0.236217| 0.253992| 0.3142679| 0.258610| 0.2689035|   4.677115|
|2  |apply+cumsum | 2.138695| 2.333526| 4.0162633| 2.426382| 2.5635200| 120.244882|


|   |expr         |      min|     lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|------:|--------:|--------:|--------:|-------:|
|1  |rowCumsums   | 1.000000| 1.0000|  1.00000| 1.000000| 1.000000|  1.0000|
|2  |apply+cumsum | 9.053942| 9.1874| 12.77974| 9.382398| 9.533234| 25.7092|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,100x1000,benchmark.png)
![](figures/rowCumsums,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 215.669| 237.822| 407.9577| 240.7825| 247.6345| 4926.982|
|2  |rowCumsums | 236.217| 253.992| 314.2679| 258.6100| 268.9035| 4677.115|


|   |expr       |      min|       lq|      mean|  median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|-------:|--------:|--------:|
|1  |colCumsums | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000|
|2  |rowCumsums | 1.095276| 1.067992| 0.7703442| 1.07404| 1.085889| 0.949286|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569400 83.9    2637877 140.9  2637877 140.9
Vcells 2457333 18.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569394 83.9    2637877 140.9  2637877 140.9
Vcells 2507376 19.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colCumsums   | 0.211498| 0.223350| 0.3238812| 0.2315465| 0.237262| 2.590271|
|2  |apply+cumsum | 1.261003| 1.361373| 1.5561442| 1.4071875| 1.447787| 3.848129|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumsum | 5.962245| 6.095243| 4.804676| 6.077343| 6.102058| 1.485609|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowCumsums   | 0.244770| 0.262236| 0.311965| 0.265005| 0.2737985| 2.584713|
|2  |apply+cumsum | 1.303689| 1.391938| 1.661216| 1.433156| 1.4778740| 3.938608|


|   |expr         |     min|       lq|     mean|   median|      uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumsums   | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |apply+cumsum | 5.32618| 5.307957| 5.325009| 5.408036| 5.39767| 1.523809|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on integer+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,integer,1000x100,benchmark.png)
![](figures/rowCumsums,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 211.498| 223.350| 323.8812| 231.5465| 237.2620| 2590.271|
|2  |rowCumsums | 244.770| 262.236| 311.9650| 265.0050| 273.7985| 2584.713|


|   |expr       |      min|       lq|      mean| median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|------:|--------:|---------:|
|1  |colCumsums | 1.000000| 1.000000| 1.0000000| 1.0000| 1.000000| 1.0000000|
|2  |rowCumsums | 1.157316| 1.174103| 0.9632082| 1.1445| 1.153992| 0.9978543|
_Figure: Benchmarking of colCumsums() and rowCumsums() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,integer,1000x100,benchmark.png)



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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569517 83.9    2637877 140.9  2637877 140.9
Vcells 2573000 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569502 83.9    2637877 140.9  2637877 140.9
Vcells 2573128 19.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCumsums   | 0.001277| 0.001496| 0.0019058| 0.001825| 0.0021540| 0.008593|
|2  |apply+cumsum | 0.029599| 0.030554| 0.0327901| 0.031429| 0.0328885| 0.096093|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colCumsums   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumsum | 23.17854| 20.4238| 17.20526| 17.22137| 15.26857| 11.18271|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums   | 0.001303| 0.0016095| 0.0021531| 0.0019455| 0.002215| 0.020881|
|2  |apply+cumsum | 0.029800| 0.0316200| 0.0338744| 0.0323165| 0.033454| 0.107447|


|   |expr         |     min|       lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|1  |rowCumsums   |  1.0000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|
|2  |apply+cumsum | 22.8703| 19.64585| 15.73306| 16.6109| 15.10339| 5.145683|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x10,benchmark.png)
![](figures/rowCumsums,double,10x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |   min|     lq|    mean| median|    uq|    max|
|:--|:----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCumsums | 1.277| 1.4960| 1.90582| 1.8250| 2.154|  8.593|
|2  |rowCumsums | 1.303| 1.6095| 2.15307| 1.9455| 2.215| 20.881|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowCumsums | 1.02036| 1.075869| 1.129734| 1.066027| 1.028319| 2.430001|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569616 83.9    2637877 140.9  2637877 140.9
Vcells 2573744 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569610 83.9    2637877 140.9  2637877 140.9
Vcells 2583787 19.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colCumsums   | 0.014258| 0.014872| 0.0166910| 0.015616| 0.0167035| 0.035407|
|2  |apply+cumsum | 0.242906| 0.247105| 0.3052293| 0.258268| 0.2715410| 4.249247|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|2  |apply+cumsum | 17.03647| 16.61545| 18.28705| 16.53868| 16.25653| 120.0115|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums   | 0.010686| 0.011714| 0.0126362| 0.0122485| 0.012789| 0.025201|
|2  |apply+cumsum | 0.236169| 0.245478| 0.2958762| 0.2523650| 0.263532| 4.180274|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.0000|
|2  |apply+cumsum | 22.10079| 20.95595| 23.41489| 20.60375| 20.60615| 165.8773|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x100,benchmark.png)
![](figures/rowCumsums,double,100x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|      uq|    max|
|:--|:----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCumsums | 10.686| 11.714| 12.63624| 12.2485| 12.7890| 25.201|
|1  |colCumsums | 14.258| 14.872| 16.69101| 15.6160| 16.7035| 35.407|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumsums | 1.334269| 1.269592| 1.320884| 1.274932| 1.306083| 1.404984|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569723 83.9    2637877 140.9  2637877 140.9
Vcells 2574582 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569717 83.9    2637877 140.9  2637877 140.9
Vcells 2584625 19.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumsums   | 0.016212| 0.0166895| 0.0386892| 0.0169715| 0.0177320| 2.091153|
|2  |apply+cumsum | 0.153092| 0.1558355| 0.1627306| 0.1576930| 0.1634595| 0.254542|


|   |expr         |      min|       lq|   mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|------:|--------:|--------:|---------:|
|1  |colCumsums   | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|2  |apply+cumsum | 9.443129| 9.337338| 4.2061| 9.291636| 9.218334| 0.1217233|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums   | 0.013320| 0.014063| 0.0149713| 0.0145760| 0.014901| 0.031805|
|2  |apply+cumsum | 0.153068| 0.156668| 0.1852618| 0.1586175| 0.165270| 2.358920|


|   |expr         |      min|       lq|     mean|  median|      uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|-------:|--------:|
|1  |rowCumsums   |  1.00000|  1.00000|  1.00000|  1.0000|  1.0000|  1.00000|
|2  |apply+cumsum | 11.49159| 11.14044| 12.37448| 10.8821| 11.0912| 74.16821|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x10 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x10,benchmark.png)
![](figures/rowCumsums,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|      lq|     mean|  median|     uq|      max|
|:--|:----------|------:|-------:|--------:|-------:|------:|--------:|
|2  |rowCumsums | 13.320| 14.0630| 14.97128| 14.5760| 14.901|   31.805|
|1  |colCumsums | 16.212| 16.6895| 38.68918| 16.9715| 17.732| 2091.153|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colCumsums | 1.217117| 1.186767| 2.584227| 1.164346| 1.189987| 65.74919|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569835 83.9    2637877 140.9  2637877 140.9
Vcells 2574658 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569829 83.9    2637877 140.9  2637877 140.9
Vcells 2584701 19.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums   | 0.012298| 0.013125| 0.0149102| 0.013789| 0.015629| 0.024635|
|2  |apply+cumsum | 0.999461| 1.041261| 1.1060816| 1.059453| 1.091292| 3.033954|


|   |expr         |      min|       lq|     mean|  median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumsums   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|   1.0000|
|2  |apply+cumsum | 81.27021| 79.33417| 74.18283| 76.8332| 69.82478| 123.1562|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|      mean|    median|       uq|      max|
|:--|:------------|-------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums   | 0.00923| 0.010066| 0.0123273| 0.0109865| 0.012593| 0.044767|
|2  |apply+cumsum | 1.00351| 1.046151| 1.1083674| 1.0645510| 1.083908| 2.996943|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums   |   1.0000|   1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumsum | 108.7226| 103.9292| 89.91168| 96.89628| 86.07226| 66.94536|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+10x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,10x1000,benchmark.png)
![](figures/rowCumsums,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|     lq|     mean|  median|     uq|    max|
|:--|:----------|------:|------:|--------:|-------:|------:|------:|
|2  |rowCumsums |  9.230| 10.066| 12.32729| 10.9865| 12.593| 44.767|
|1  |colCumsums | 12.298| 13.125| 14.91021| 13.7890| 15.629| 24.635|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.332394| 1.303894| 1.209529| 1.255086| 1.241086| 0.5502937|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569942 83.9    2637877 140.9  2637877 140.9
Vcells 2575655 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1569936 83.9    2637877 140.9  2637877 140.9
Vcells 2675698 20.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumsums   | 0.129152| 0.134704| 0.2988471| 0.144171| 0.150137| 3.457695|
|2  |apply+cumsum | 2.315242| 2.445842| 3.3465807| 2.483517| 2.928665| 7.693578|


|   |expr         |      min|       lq|    mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|-------:|
|1  |colCumsums   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000| 1.00000|
|2  |apply+cumsum | 17.92649| 18.15716| 11.1983| 17.22619| 19.50662| 2.22506|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|    median|        uq|        max|
|:--|:------------|--------:|--------:|--------:|---------:|---------:|----------:|
|1  |rowCumsums   | 0.083023| 0.111134| 1.496268| 0.1184215| 0.1357825| 121.010283|
|2  |apply+cumsum | 2.359700| 2.591073| 3.442309| 2.7069785| 3.0747115|   7.382066|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowCumsums   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.0000000|
|2  |apply+cumsum | 28.42224| 23.31485| 2.300597| 22.85884| 22.64439| 0.0610036|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+100x1000 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,100x1000,benchmark.png)
![](figures/rowCumsums,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|      mean|   median|       uq|        max|
|:--|:----------|-------:|-------:|---------:|--------:|--------:|----------:|
|2  |rowCumsums |  83.023| 111.134| 1496.2680| 118.4215| 135.7825| 121010.283|
|1  |colCumsums | 129.152| 134.704|  298.8471| 144.1710| 150.1370|   3457.695|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.555617| 1.212086| 0.1997283| 1.217439| 1.105717| 0.0285736|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1570048 83.9    2637877 140.9  2637877 140.9
Vcells 2575725 19.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colCumsums = colCumsums(X), `apply+cumsum` = apply(X, MARGIN = 2L, FUN = cumsum), 
+     unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1570042 83.9    2637877 140.9  2637877 140.9
Vcells 2675768 20.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowCumsums = rowCumsums(X), `apply+cumsum` = apply(X, MARGIN = 1L, FUN = cumsum), 
+     unit = "ms")
```

_Table: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|        max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|----------:|
|1  |colCumsums   | 0.144392| 0.1552515| 0.2061236| 0.161298| 0.175473|   2.165955|
|2  |apply+cumsum | 1.331019| 1.3986175| 3.1782322| 1.424137| 3.334196| 121.122430|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumsums   | 1.000000| 1.000000|  1.00000| 1.000000|  1.00000|  1.00000|
|2  |apply+cumsum | 9.218094| 9.008721| 15.41906| 8.829229| 19.00119| 55.92103|
_Table: Benchmarking of rowCumsums() and apply+cumsum() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumsums   | 0.094094| 0.1094885| 0.2541701| 0.1214175| 0.139596| 2.917946|
|2  |apply+cumsum | 1.363731| 1.4524620| 1.9802151| 1.5101135| 1.866325| 4.394202|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumsums   |  1.00000|  1.00000| 1.000000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumsum | 14.49328| 13.26589| 7.790904| 12.43736| 13.36947| 1.505923|
_Figure: Benchmarking of colCumsums() and apply+cumsum() on double+1000x100 data  as well as rowCumsums() and apply+cumsum() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumsums,double,1000x100,benchmark.png)
![](figures/rowCumsums,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|   median|      uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowCumsums |  94.094| 109.4885| 254.1701| 121.4175| 139.596| 2917.946|
|1  |colCumsums | 144.392| 155.2515| 206.1236| 161.2980| 175.473| 2165.955|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowCumsums | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colCumsums | 1.534551| 1.417971| 0.810967| 1.328458| 1.257006| 0.7422876|
_Figure: Benchmarking of colCumsums() and rowCumsums() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumsums_vs_rowCumsums,double,1000x100,benchmark.png)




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
Total processing time was 15.46 secs.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:07:51 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



