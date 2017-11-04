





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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1540569 82.3    2637877 140.9  2637877 140.9
Vcells 2384008 18.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1540917 82.3    2637877 140.9  2637877 140.9
Vcells 2385369 18.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.002236| 0.0025485| 0.0049771| 0.0030965| 0.003383| 0.199337|
|3  |colSums          | 0.004003| 0.0046810| 0.0054698| 0.0052600| 0.005708| 0.024951|
|2  |apply+anyMissing | 0.027610| 0.0294570| 0.0331986| 0.0299810| 0.031201| 0.192106|


|   |expr             |      min|        lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|---------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings   |  1.00000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums          |  1.79025|  1.836767| 1.099000| 1.698692| 1.687260| 0.1251699|
|2  |apply+anyMissing | 12.34794| 11.558564| 6.670316| 9.682222| 9.222879| 0.9637247|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.002399| 0.0027485| 0.0052483| 0.0032075| 0.0035015| 0.212345|
|3  |rowSums          | 0.003946| 0.0044050| 0.0052084| 0.0049245| 0.0053775| 0.031495|
|2  |apply+anyMissing | 0.029239| 0.0305495| 0.0330173| 0.0315910| 0.0329995| 0.088430|


|   |expr             |       min|        lq|      mean|   median|      uq|       max|
|:--|:----------------|---------:|---------:|---------:|--------:|-------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|3  |rowSums          |  1.644852|  1.602692| 0.9923937| 1.535308| 1.53577| 0.1483200|
|2  |apply+anyMissing | 12.187995| 11.114972| 6.2910807| 9.849104| 9.42439| 0.4164449|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|     max|
|:--|:--------------|-----:|------:|-------:|------:|------:|-------:|
|1  |colAnyMissings | 2.236| 2.5485| 4.97707| 3.0965| 3.3830| 199.337|
|2  |rowAnyMissings | 2.399| 2.7485| 5.24827| 3.2075| 3.5015| 212.345|


|   |expr           |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.072898| 1.078477| 1.05449| 1.035847| 1.035028| 1.065256|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1539782 82.3    2637877 140.9  2637877 140.9
Vcells 2192350 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1539776 82.3    2637877 140.9  2637877 140.9
Vcells 2197393 16.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.007437| 0.0081360| 0.0088257| 0.0087445| 0.0091585| 0.018152|
|3  |colSums          | 0.014425| 0.0158965| 0.0168412| 0.0165180| 0.0171845| 0.037023|
|2  |apply+anyMissing | 0.228459| 0.2365080| 0.2455600| 0.2438230| 0.2479315| 0.336539|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|3  |colSums          |  1.939626|  1.953847|  1.908189|  1.888959|  1.876344|  2.03961|
|2  |apply+anyMissing | 30.719242| 29.069322| 27.823199| 27.883012| 27.071191| 18.54005|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowAnyMissings   | 0.010652| 0.0113745| 0.0120977| 0.011777| 0.0122865| 0.025865|
|3  |rowSums          | 0.033487| 0.0349445| 0.0365419| 0.035992| 0.0377620| 0.049392|
|2  |apply+anyMissing | 0.226013| 0.2333580| 0.2442912| 0.239938| 0.2451385| 0.375436|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  3.143729|  3.072179|  3.020563|  3.056126|  3.073455|  1.909608|
|2  |apply+anyMissing | 21.217893| 20.515891| 20.193192| 20.373440| 19.951858| 14.515214|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings |  7.437|  8.1360|  8.82573|  8.7445|  9.1585| 18.152|
|2  |rowAnyMissings | 10.652| 11.3745| 12.09770| 11.7770| 12.2865| 25.865|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.432298| 1.398046| 1.370731| 1.346789| 1.341541| 1.424912|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541183 82.4    2637877 140.9  2637877 140.9
Vcells 2196502 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541177 82.4    2637877 140.9  2637877 140.9
Vcells 2201545 16.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings   | 0.006136| 0.0065795| 0.0075930| 0.007125| 0.0075450| 0.025549|
|3  |colSums          | 0.015180| 0.0156465| 0.0166819| 0.016675| 0.0171340| 0.029187|
|2  |apply+anyMissing | 0.115190| 0.1179415| 0.1222577| 0.119578| 0.1224315| 0.184744|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums          |  2.473924|  2.378068|  2.197014|  2.340351|  2.270908| 1.142393|
|2  |apply+anyMissing | 18.772816| 17.925602| 16.101412| 16.782877| 16.226839| 7.230968|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.010629| 0.0111875| 0.0117684| 0.0116145| 0.0118935| 0.022409|
|3  |rowSums          | 0.034472| 0.0353075| 0.0374404| 0.0360540| 0.0372920| 0.089322|
|2  |apply+anyMissing | 0.114778| 0.1176560| 0.1235770| 0.1197450| 0.1240925| 0.218722|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums          |  3.243203|  3.155978|  3.181449|  3.104223|  3.135494| 3.985988|
|2  |apply+anyMissing | 10.798570| 10.516737| 10.500797| 10.309957| 10.433640| 9.760453|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings |  6.136|  6.5795|  7.59298|  7.1250|  7.5450| 25.549|
|2  |rowAnyMissings | 10.629| 11.1875| 11.76835| 11.6145| 11.8935| 22.409|


|   |expr           |      min|       lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.732236| 1.700357| 1.549899| 1.630105| 1.576342| 0.8770989|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541283 82.4    2637877 140.9  2637877 140.9
Vcells 2197226 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541277 82.4    2637877 140.9  2637877 140.9
Vcells 2202269 16.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.008019| 0.0096455| 0.0114719| 0.0104975| 0.011569| 0.054821|
|3  |colSums          | 0.012874| 0.0143175| 0.0184739| 0.0162775| 0.018370| 0.080815|
|2  |apply+anyMissing | 1.274632| 1.3272835| 1.4224813| 1.3936535| 1.473013| 2.882404|


|   |expr             |        min|         lq|       mean|     median|         uq|       max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|3  |colSums          |   1.605437|   1.484371|   1.610365|   1.550607|   1.587864|  1.474161|
|2  |apply+anyMissing | 158.951490| 137.606500| 123.997226| 132.760514| 127.324099| 52.578465|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.010228| 0.0115585| 0.0133077| 0.0124345| 0.0141410| 0.022895|
|3  |rowSums          | 0.031442| 0.0350945| 0.0378359| 0.0364820| 0.0382135| 0.066490|
|2  |apply+anyMissing | 1.293542| 1.3889000| 1.4792534| 1.4112390| 1.4761905| 2.981494|


|   |expr             |       min|        lq|       mean|     median|        uq|        max|
|:--|:----------------|---------:|---------:|----------:|----------:|---------:|----------:|
|1  |rowAnyMissings   |   1.00000|   1.00000|   1.000000|   1.000000|   1.00000|   1.000000|
|3  |rowSums          |   3.07411|   3.03625|   2.843159|   2.933934|   2.70232|   2.904127|
|2  |apply+anyMissing | 126.47067| 120.16265| 111.157786| 113.493828| 104.39081| 130.224678|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings |  8.019|  9.6455| 11.47188| 10.4975| 11.569| 54.821|
|2  |rowAnyMissings | 10.228| 11.5585| 13.30769| 12.4345| 14.141| 22.895|


|   |expr           |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.275471| 1.198331| 1.160027| 1.18452| 1.222318| 0.4176319|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541400 82.4    2637877 140.9  2637877 140.9
Vcells 2197747 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541394 82.4    2637877 140.9  2637877 140.9
Vcells 2247790 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.043675| 0.0481640| 0.0561181| 0.0532315| 0.0602285| 0.109172|
|3  |colSums          | 0.088380| 0.0965385| 0.1060149| 0.1031555| 0.1110635| 0.156003|
|2  |apply+anyMissing | 1.800011| 1.9659370| 2.2944009| 2.0936925| 2.2174050| 7.543767|


|   |expr             |       min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.023583|  2.00437|  1.889139|  1.937866|  1.844036|  1.428965|
|2  |apply+anyMissing | 41.213761| 40.81756| 40.885228| 39.331834| 36.816540| 69.099833|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.064251| 0.0721405| 0.0842194| 0.0796700| 0.0860235| 0.142908|
|3  |rowSums          | 0.242487| 0.2743635| 0.2990177| 0.2947045| 0.3055155| 0.422056|
|2  |apply+anyMissing | 1.810109| 2.0224610| 2.5283839| 2.1877240| 2.3679720| 7.248753|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  3.774058|  3.803183|  3.550461|  3.699065|  3.551535|  2.953341|
|2  |apply+anyMissing | 28.172464| 28.035029| 30.021402| 27.459822| 27.527036| 50.723213|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 43.675| 48.1640| 56.11809| 53.2315| 60.2285| 109.172|
|2  |rowAnyMissings | 64.251| 72.1405| 84.21938| 79.6700| 86.0235| 142.908|


|   |expr           |      min|      lq|     mean|  median|       uq|      max|
|:--|:--------------|--------:|-------:|--------:|-------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.471116| 1.49781| 1.500753| 1.49667| 1.428286| 1.309017|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541504 82.4    2637877 140.9  2637877 140.9
Vcells 2198342 16.8    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541498 82.4    2637877 140.9  2637877 140.9
Vcells 2248385 17.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.035897| 0.0392700| 0.0460919| 0.0415030| 0.0458875| 0.102362|
|3  |colSums          | 0.098977| 0.1054275| 0.1137694| 0.1112950| 0.1178140| 0.173190|
|2  |apply+anyMissing | 0.843041| 0.9140805| 1.1127552| 0.9704535| 1.0303765| 4.365081|


|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.75725|  2.684683|  2.468319|  2.681613|  2.567453|  1.691936|
|2  |apply+anyMissing | 23.48500| 23.276814| 24.142115| 23.382731| 22.454405| 42.643569|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.075135| 0.0844840| 0.0917940| 0.0874620| 0.0930115| 0.139187|
|3  |rowSums          | 0.270934| 0.2931100| 0.3044286| 0.3026405| 0.3129735| 0.393316|
|2  |apply+anyMissing | 0.866772| 0.9826375| 1.1384654| 1.0209715| 1.0791415| 3.500441|


|   |expr             |       min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|
|3  |rowSums          |  3.605963|  3.469414|  3.316433|  3.460251|  3.36489|  2.82581|
|2  |apply+anyMissing | 11.536195| 11.631049| 12.402396| 11.673315| 11.60224| 25.14919|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean| median|      uq|     max|
|:--|:--------------|------:|------:|--------:|------:|-------:|-------:|
|1  |colAnyMissings | 35.897| 39.270| 46.09187| 41.503| 45.8875| 102.362|
|2  |rowAnyMissings | 75.135| 84.484| 91.79399| 87.462| 93.0115| 139.187|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 2.093072| 2.151362| 1.991544| 2.107366| 2.026946| 1.359753|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x100,benchmark.png)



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

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541621 82.4    2637877 140.9  2637877 140.9
Vcells 2314100 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541606 82.4    2637877 140.9  2637877 140.9
Vcells 2314228 17.7    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.002385| 0.0026825| 0.0032646| 0.0032495| 0.0035170| 0.012197|
|3  |colSums          | 0.004325| 0.0049500| 0.0058935| 0.0055750| 0.0059525| 0.033418|
|2  |apply+anyMissing | 0.029959| 0.0308620| 0.0324521| 0.0315255| 0.0323715| 0.084664|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colSums          |  1.813417|  1.845294| 1.805283| 1.715649| 1.692494| 2.739854|
|2  |apply+anyMissing | 12.561426| 11.504939| 9.940648| 9.701646| 9.204293| 6.941379|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.002357| 0.0026865| 0.0032229| 0.0031795| 0.0034845| 0.012919|
|3  |rowSums          | 0.004076| 0.0043765| 0.0054508| 0.0050945| 0.0053840| 0.047260|
|2  |apply+anyMissing | 0.029508| 0.0308045| 0.0329029| 0.0316600| 0.0325290| 0.102725|


|   |expr             |       min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums          |  1.729317|  1.629071|  1.691295| 1.602296| 1.545128| 3.658178|
|2  |apply+anyMissing | 12.519304| 11.466406| 10.209250| 9.957541| 9.335342| 7.951467|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnyMissings | 2.357| 2.6865| 3.22285| 3.1795| 3.4845| 12.919|
|1  |colAnyMissings | 2.385| 2.6825| 3.26459| 3.2495| 3.5170| 12.197|


|   |expr           |     min|        lq|     mean|   median|       uq|       max|
|:--|:--------------|-------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings | 1.00000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colAnyMissings | 1.01188| 0.9985111| 1.012951| 1.022016| 1.009327| 0.9441133|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541719 82.4    2637877 140.9  2637877 140.9
Vcells 2314945 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541713 82.4    2637877 140.9  2637877 140.9
Vcells 2324988 17.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.010467| 0.0114495| 0.0124656| 0.0121225| 0.012802| 0.023188|
|3  |colSums          | 0.012289| 0.0130480| 0.0151804| 0.0140535| 0.014999| 0.047620|
|2  |apply+anyMissing | 0.234371| 0.2434870| 0.2561080| 0.2474065| 0.264218| 0.386610|


|   |expr             |       min|        lq|     mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.174071|  1.139613|  1.21778|  1.159291|  1.171614|  2.053648|
|2  |apply+anyMissing | 22.391421| 21.266169| 20.54513| 20.408868| 20.638806| 16.672848|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.011003| 0.0119050| 0.0127423| 0.0124120| 0.0129400| 0.022589|
|3  |rowSums          | 0.033543| 0.0350990| 0.0368692| 0.0361335| 0.0379780| 0.061392|
|2  |apply+anyMissing | 0.233191| 0.2401075| 0.2529780| 0.2466855| 0.2533305| 0.402391|


|   |expr             |       min|        lq|      mean|    median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|3  |rowSums          |  3.048532|  2.948257|  2.893439|  2.911175|  2.93493|  2.717783|
|2  |apply+anyMissing | 21.193402| 20.168627| 19.853353| 19.874758| 19.57732| 17.813582|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|     uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|------:|------:|
|1  |colAnyMissings | 10.467| 11.4495| 12.46563| 12.1225| 12.802| 23.188|
|2  |rowAnyMissings | 11.003| 11.9050| 12.74233| 12.4120| 12.940| 22.589|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAnyMissings | 1.051209| 1.039783| 1.022197| 1.023881| 1.01078| 0.9741677|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541831 82.4    2637877 140.9  2637877 140.9
Vcells 2315930 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541825 82.4    2637877 140.9  2637877 140.9
Vcells 2325973 17.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.009956| 0.0107005| 0.0154277| 0.0119265| 0.0199405| 0.040142|
|3  |colSums          | 0.015425| 0.0167925| 0.0206126| 0.0176960| 0.0230865| 0.046847|
|2  |apply+anyMissing | 0.120856| 0.1253615| 0.1659406| 0.1309405| 0.2227615| 0.337889|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums          |  1.549317|  1.569319|  1.336079|  1.483755|  1.157769| 1.167032|
|2  |apply+anyMissing | 12.139012| 11.715481| 10.756033| 10.978954| 11.171310| 8.417343|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.010803| 0.011350| 0.0123995| 0.0118560| 0.0125225| 0.023410|
|3  |rowSums          | 0.034355| 0.035446| 0.0370951| 0.0359225| 0.0382705| 0.047679|
|2  |apply+anyMissing | 0.120377| 0.123141| 0.1324545| 0.1266085| 0.1348370| 0.223035|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |rowSums          |  3.180135|  3.122996|  2.991652|  3.029901|  3.056139| 2.036694|
|2  |apply+anyMissing | 11.142923| 10.849427| 10.682220| 10.678855| 10.767578| 9.527339|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowAnyMissings | 10.803| 11.3500| 12.39953| 11.8560| 12.5225| 23.410|
|1  |colAnyMissings |  9.956| 10.7005| 15.42768| 11.9265| 19.9405| 40.142|


|   |expr           |       min|        lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings | 0.9215959| 0.9427753| 1.244215| 1.005946| 1.592374| 1.714737|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541931 82.4    2637877 140.9  2637877 140.9
Vcells 2315994 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1541925 82.4    2637877 140.9  2637877 140.9
Vcells 2326037 17.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.011899| 0.0129665| 0.0173588| 0.0146625| 0.0171500| 0.106424|
|1  |colAnyMissings   | 0.011844| 0.0137200| 0.0162610| 0.0151415| 0.0170235| 0.036902|
|2  |apply+anyMissing | 1.340612| 1.4195985| 1.5083226| 1.4479845| 1.5390830| 2.975373|


|   |expr             |         min|         lq|       mean|    median|         uq|        max|
|:--|:----------------|-----------:|----------:|----------:|---------:|----------:|----------:|
|3  |colSums          |   1.0000000|   1.000000|  1.0000000|  1.000000|  1.0000000|  1.0000000|
|1  |colAnyMissings   |   0.9953778|   1.058111|  0.9367565|  1.032668|  0.9926239|  0.3467451|
|2  |apply+anyMissing | 112.6659383| 109.482011| 86.8910476| 98.754271| 89.7424490| 27.9577257|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.010971| 0.0119085| 0.0139085| 0.0128570| 0.0151435| 0.026174|
|3  |rowSums          | 0.032974| 0.0355745| 0.0379762| 0.0366865| 0.0387400| 0.088671|
|2  |apply+anyMissing | 1.355984| 1.3938725| 1.4822560| 1.4260625| 1.5365550| 3.209045|


|   |expr             |       min|        lq|       mean|     median|         uq|        max|
|:--|:----------------|---------:|---------:|----------:|----------:|----------:|----------:|
|1  |rowAnyMissings   |   1.00000|   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowSums          |   3.00556|   2.98732|   2.730427|   2.853426|   2.558193|   3.387751|
|2  |apply+anyMissing | 123.59712| 117.04854| 106.571723| 110.917205| 101.466306| 122.604302|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowAnyMissings | 10.971| 11.9085| 13.90853| 12.8570| 15.1435| 26.174|
|1  |colAnyMissings | 11.844| 13.7200| 16.26095| 15.1415| 17.0235| 36.902|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings | 1.079573| 1.152118| 1.169135| 1.177685| 1.124146| 1.409872|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542048 82.4    2637877 140.9  2637877 140.9
Vcells 2317164 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542042 82.4    2637877 140.9  2637877 140.9
Vcells 2417207 18.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |colSums          | 0.077548| 0.0813995| 0.0944787| 0.0908195| 0.1011835| 0.163026|
|1  |colAnyMissings   | 0.084881| 0.0860395| 0.0965842| 0.0916920| 0.1023255| 0.174185|
|2  |apply+anyMissing | 2.101865| 2.2481190| 2.6659689| 2.2661130| 2.3584630| 7.702052|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |colSums          |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colAnyMissings   |  1.094561|  1.057003|  1.022285|  1.009607|  1.011286|  1.068449|
|2  |apply+anyMissing | 27.104052| 27.618339| 28.217659| 24.951833| 23.308771| 47.244317|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.070598| 0.078966| 0.0871434| 0.0847430| 0.0939145| 0.137563|
|3  |rowSums          | 0.265660| 0.294617| 0.2970152| 0.2974975| 0.3044320| 0.337117|
|2  |apply+anyMissing | 2.057821| 2.271648| 2.6842698| 2.3257715| 2.4533570| 7.768036|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  3.762996|  3.730935|  3.408348|  3.510585|  3.241587|  2.450637|
|2  |apply+anyMissing | 29.148432| 28.767419| 30.802887| 27.444998| 26.123304| 56.468934|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean| median|       uq|     max|
|:--|:--------------|------:|-------:|--------:|------:|--------:|-------:|
|2  |rowAnyMissings | 70.598| 78.9660| 87.14345| 84.743|  93.9145| 137.563|
|1  |colAnyMissings | 84.881| 86.0395| 96.58418| 91.692| 102.3255| 174.185|


|   |expr           |      min|       lq|     mean|   median|      uq|     max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|1  |colAnyMissings | 1.202314| 1.089576| 1.108335| 1.082001| 1.08956| 1.26622|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542152 82.4    2637877 140.9  2637877 140.9
Vcells 2317232 17.7    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1542146 82.4    2637877 140.9  2637877 140.9
Vcells 2417275 18.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnyMissings   | 0.073780| 0.0767785| 0.0849205| 0.079456| 0.0865005| 0.156237|
|3  |colSums          | 0.102547| 0.1101970| 0.1157173| 0.113210| 0.1176025| 0.200892|
|2  |apply+anyMissing | 0.974429| 1.0470890| 1.2381299| 1.061258| 1.1067040| 3.779392|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.389902|  1.435259|  1.362654|  1.424814|  1.359559|  1.285816|
|2  |apply+anyMissing | 13.207224| 13.637789| 14.579872| 13.356549| 12.794192| 24.190121|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.083964| 0.0884905| 0.0981704| 0.0905265| 0.0977315| 0.193953|
|3  |rowSums          | 0.280502| 0.3009670| 0.3069934| 0.3028720| 0.3107030| 0.382442|
|2  |apply+anyMissing | 0.952201| 1.0639145| 1.2885807| 1.0785875| 1.1361865| 4.295595|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  3.340741|  3.401122|  3.127147|  3.345672|  3.179149|  1.971828|
|2  |apply+anyMissing | 11.340586| 12.022923| 13.125955| 11.914605| 11.625592| 22.147608|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 73.780| 76.7785| 84.92049| 79.4560| 86.5005| 156.237|
|2  |rowAnyMissings | 83.964| 88.4905| 98.17044| 90.5265| 97.7315| 193.953|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.138032| 1.152543| 1.156028| 1.139329| 1.129837| 1.241402|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 15.21 secs.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:05:16 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



