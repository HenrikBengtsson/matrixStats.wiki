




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099663 165.6    4823098 257.6  4823098 257.6
Vcells 5695497  43.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098171 165.5    4823098 257.6  4823098 257.6
Vcells 5691359  43.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.001706| 0.0020735| 0.0027845| 0.0025835| 0.0028995| 0.020609|
|3  |colSums          | 0.003248| 0.0038150| 0.0051001| 0.0044045| 0.0050910| 0.053440|
|2  |apply+anyMissing | 0.023035| 0.0242790| 0.0273969| 0.0256135| 0.0265915| 0.084918|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |colSums          |  1.903869|  1.839884| 1.831573| 1.704858| 1.755820| 2.593042|
|2  |apply+anyMissing | 13.502345| 11.709187| 9.838953| 9.914264| 9.171064| 4.120433|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.001659| 0.0019290| 0.0025126| 0.0023610| 0.0025555| 0.020296|
|3  |rowSums          | 0.003605| 0.0039915| 0.0049193| 0.0043585| 0.0049885| 0.043212|
|2  |apply+anyMissing | 0.022648| 0.0235320| 0.0248326| 0.0238720| 0.0243690| 0.081244|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000|  1.00000| 1.000000| 1.000000|
|3  |rowSums          |  2.172996|  2.069207| 1.957868|  1.84604| 1.952064| 2.129090|
|2  |apply+anyMissing | 13.651597| 12.199067| 9.883244| 10.11097| 9.535903| 4.002956|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x10,benchmark.png)
![](figures/rowAnyMissings,integer,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnyMissings | 1.659| 1.9290| 2.51260| 2.3610| 2.5555| 20.296|
|1  |colAnyMissings | 1.706| 2.0735| 2.78453| 2.5835| 2.8995| 20.609|


|   |expr           |     min|       lq|     mean|  median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowAnyMissings | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|1  |colAnyMissings | 1.02833| 1.074909| 1.108227| 1.09424| 1.134612| 1.015422|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3096785 165.4    4823098 257.6  4823098 257.6
Vcells 5308034  40.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3096779 165.4    4823098 257.6  4823098 257.6
Vcells 5313077  40.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.006360| 0.0073420| 0.0086879| 0.0078945| 0.0087135| 0.043361|
|3  |colSums          | 0.013173| 0.0138970| 0.0156109| 0.0150840| 0.0158595| 0.031677|
|2  |apply+anyMissing | 0.196202| 0.2031605| 0.2151045| 0.2057585| 0.2155895| 0.495121|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |colSums          |  2.071226|  1.892808|  1.796863|  1.910697|  1.820107|  0.7305413|
|2  |apply+anyMissing | 30.849371| 27.671003| 24.759175| 26.063525| 24.742010| 11.4185789|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.008249| 0.0092810| 0.0102268| 0.0099990| 0.0105185| 0.024617|
|3  |rowSums          | 0.040672| 0.0443880| 0.0461807| 0.0458725| 0.0476870| 0.082109|
|2  |apply+anyMissing | 0.176619| 0.1866625| 0.1943600| 0.1939760| 0.2006545| 0.282897|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums          |  4.930537|  4.782674|  4.515661|  4.587709|  4.533631|  3.335459|
|2  |apply+anyMissing | 21.410959| 20.112326| 19.005008| 19.399540| 19.076342| 11.491936|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x100,benchmark.png)
![](figures/rowAnyMissings,integer,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|    lq|     mean| median|      uq|    max|
|:--|:--------------|-----:|-----:|--------:|------:|-------:|------:|
|1  |colAnyMissings | 6.360| 7.342|  8.68787| 7.8945|  8.7135| 43.361|
|2  |rowAnyMissings | 8.249| 9.281| 10.22678| 9.9990| 10.5185| 24.617|


|   |expr           |      min|       lq|     mean|   median|      uq|       max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|2  |rowAnyMissings | 1.297013| 1.264097| 1.177133| 1.266578| 1.20715| 0.5677221|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097538 165.5    4823098 257.6  4823098 257.6
Vcells 5311814  40.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097532 165.5    4823098 257.6  4823098 257.6
Vcells 5316857  40.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.004604| 0.0051660| 0.0056978| 0.0056550| 0.0058685| 0.020756|
|3  |colSums          | 0.011398| 0.0119255| 0.0130436| 0.0126375| 0.0131420| 0.054315|
|2  |apply+anyMissing | 0.075106| 0.0763170| 0.0787319| 0.0772255| 0.0790960| 0.138644|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|3  |colSums          |  2.475673|  2.308459|  2.289256|  2.234748|  2.239414| 2.616834|
|2  |apply+anyMissing | 16.313206| 14.772938| 13.818070| 13.656145| 13.478061| 6.679707|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.007773| 0.0083675| 0.0093078| 0.0088225| 0.0092705| 0.041512|
|2  |apply+anyMissing | 0.075426| 0.0774885| 0.0802988| 0.0789535| 0.0799990| 0.155405|
|3  |rowSums          | 0.137683| 0.1387935| 0.1432245| 0.1446225| 0.1460030| 0.164889|


|   |expr             |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|2  |apply+anyMissing |  9.703589|  9.260651|  8.627074|  8.949107|  8.629416| 3.743616|
|3  |rowSums          | 17.712981| 16.587212| 15.387624| 16.392463| 15.749204| 3.972080|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x10,benchmark.png)
![](figures/rowAnyMissings,integer,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings | 4.604| 5.1660| 5.69775| 5.6550| 5.8685| 20.756|
|2  |rowAnyMissings | 7.773| 8.3675| 9.30777| 8.8225| 9.2705| 41.512|


|   |expr           |      min|       lq|     mean|   median|       uq| max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|---:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1|
|2  |rowAnyMissings | 1.688314| 1.619725| 1.633587| 1.560124| 1.579705|   2|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097751 165.5    4823098 257.6  4823098 257.6
Vcells 5312616  40.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097745 165.5    4823098 257.6  4823098 257.6
Vcells 5317659  40.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colAnyMissings   | 0.009565| 0.0110565| 0.0152264| 0.0130650| 0.017263| 0.044032|
|3  |colSums          | 0.014033| 0.0156725| 0.0212607| 0.0170535| 0.024834| 0.056416|
|2  |apply+anyMissing | 1.187819| 1.3393830| 1.4887424| 1.3922905| 1.467958| 5.762249|


|   |expr             |       min|         lq|    mean|     median|        uq|       max|
|:--|:----------------|---------:|----------:|-------:|----------:|---------:|---------:|
|1  |colAnyMissings   |   1.00000|   1.000000|  1.0000|   1.000000|  1.000000|   1.00000|
|3  |colSums          |   1.46712|   1.417492|  1.3963|   1.305281|  1.438568|   1.28125|
|2  |apply+anyMissing | 124.18390| 121.139872| 97.7735| 106.566437| 85.034901| 130.86503|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.009455| 0.0115495| 0.0148454| 0.0123005| 0.0172605| 0.053050|
|3  |rowSums          | 0.033831| 0.0417260| 0.0446011| 0.0435435| 0.0476870| 0.063266|
|2  |apply+anyMissing | 1.147562| 1.3466465| 1.4394550| 1.3805705| 1.4331240| 5.716385|


|   |expr             |        min|         lq|      mean|     median|        uq|        max|
|:--|:----------------|----------:|----------:|---------:|----------:|---------:|----------:|
|1  |rowAnyMissings   |   1.000000|   1.000000|  1.000000|   1.000000|  1.000000|   1.000000|
|3  |rowSums          |   3.578107|   3.612797|  3.004372|   3.539978|  2.762782|   1.192573|
|2  |apply+anyMissing | 121.370915| 116.597818| 96.963032| 112.236942| 83.029113| 107.754665|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,10x1000,benchmark.png)
![](figures/rowAnyMissings,integer,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|      lq|     mean|  median|      uq|    max|
|:--|:--------------|-----:|-------:|--------:|-------:|-------:|------:|
|2  |rowAnyMissings | 9.455| 11.5495| 14.84540| 12.3005| 17.2605| 53.050|
|1  |colAnyMissings | 9.565| 11.0565| 15.22644| 13.0650| 17.2630| 44.032|


|   |expr           |      min|        lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |rowAnyMissings | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colAnyMissings | 1.011634| 0.9573142| 1.025667| 1.062152| 1.000145| 0.8300094|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097950 165.5    4823098 257.6  4823098 257.6
Vcells 5313180  40.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3097944 165.5    4823098 257.6  4823098 257.6
Vcells 5363223  41.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   | 0.046085| 0.0508545| 0.0612828| 0.0565535| 0.0692055|  0.118039|
|3  |colSums          | 0.091701| 0.1010865| 0.1116771| 0.1062175| 0.1169350|  0.197782|
|2  |apply+anyMissing | 1.885184| 2.0123440| 2.3543880| 2.0893870| 2.2351530| 17.938912|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums          |  1.989823|  1.987759|  1.822322|  1.878177|  1.689678|   1.675565|
|2  |apply+anyMissing | 40.906672| 39.570618| 38.418383| 36.945317| 32.297332| 151.974449|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   | 0.057299| 0.068940| 0.0711003| 0.0702610| 0.0721930|  0.092217|
|3  |rowSums          | 0.276056| 0.334482| 0.3366742| 0.3368145| 0.3468135|  0.370883|
|2  |apply+anyMissing | 1.669420| 1.893677| 2.0771742| 1.9421195| 1.9786895| 16.106074|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums          |  4.817815|  4.851784|  4.735198|  4.793762|  4.803977|   4.021851|
|2  |apply+anyMissing | 29.135238| 27.468487| 29.214687| 27.641501| 27.408329| 174.654066|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,100x1000,benchmark.png)
![](figures/rowAnyMissings,integer,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 46.085| 50.8545| 61.28285| 56.5535| 69.2055| 118.039|
|2  |rowAnyMissings | 57.299| 68.9400| 71.10034| 70.2610| 72.1930|  92.217|


|   |expr           |      min|       lq|   mean|   median|       uq|       max|
|:--|:--------------|--------:|--------:|------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.243333| 1.355632| 1.1602| 1.242381| 1.043168| 0.7812418|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,integer,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098159 165.5    4823098 257.6  4823098 257.6
Vcells 5313836  40.6   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098153 165.5    4823098 257.6  4823098 257.6
Vcells 5363879  41.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.030591| 0.0372640| 0.0382050| 0.0381320| 0.0388500| 0.077853|
|3  |colSums          | 0.081654| 0.0972785| 0.0992493| 0.1007405| 0.1020470| 0.117511|
|2  |apply+anyMissing | 0.632675| 0.6937020| 0.7738510| 0.7113720| 0.7198485| 7.357369|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  2.669216|  2.610522|  2.597809|  2.641889|  2.626692|  1.509396|
|2  |apply+anyMissing | 20.681736| 18.615876| 20.255229| 18.655512| 18.528919| 94.503346|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.062611| 0.0745805| 0.0757431| 0.0762085| 0.0778585| 0.102348|
|3  |rowSums          | 0.374973| 0.4428015| 0.4429545| 0.4441980| 0.4573520| 0.479632|
|2  |apply+anyMissing | 0.675948| 0.7104735| 0.7914273| 0.7244110| 0.7349525| 7.395795|


|   |expr             |       min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowSums          |  5.988932| 5.937229|  5.848118| 5.828720| 5.874143|  4.686286|
|2  |apply+anyMissing | 10.795994| 9.526264| 10.448839| 9.505646| 9.439592| 72.261256|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on integer+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,integer,1000x100,benchmark.png)
![](figures/rowAnyMissings,integer,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 30.591| 37.2640| 38.20500| 38.1320| 38.8500|  77.853|
|2  |rowAnyMissings | 62.611| 74.5805| 75.74309| 76.2085| 77.8585| 102.348|


|   |expr           |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowAnyMissings | 2.046713| 2.001409| 1.982544| 1.998544| 2.00408| 1.314631|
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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098388 165.5    4823098 257.6  4823098 257.6
Vcells 5429674  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098373 165.5    4823098 257.6  4823098 257.6
Vcells 5429802  41.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.001701| 0.0020185| 0.0025515| 0.0025215| 0.0026730| 0.018285|
|3  |colSums          | 0.003282| 0.0036455| 0.0046919| 0.0040850| 0.0047565| 0.050335|
|2  |apply+anyMissing | 0.023225| 0.0241690| 0.0255320| 0.0247080| 0.0253020| 0.079086|


|   |expr             |       min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|---------:|--------:|--------:|--------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|
|3  |colSums          |  1.929453|  1.806044|  1.838868| 1.620067| 1.779461| 2.752803|
|2  |apply+anyMissing | 13.653733| 11.973743| 10.006620| 9.798929| 9.465769| 4.325185|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.001662| 0.0018765| 0.0023804| 0.0022880| 0.0024715| 0.016757|
|3  |rowSums          | 0.002517| 0.0027780| 0.0037237| 0.0032560| 0.0036885| 0.044115|
|2  |apply+anyMissing | 0.022445| 0.0234850| 0.0244787| 0.0237395| 0.0241885| 0.080557|


|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   |  1.00000|  1.000000|  1.000000|  1.000000| 1.000000| 1.000000|
|3  |rowSums          |  1.51444|  1.480416|  1.564334|  1.423077| 1.492414| 2.632631|
|2  |apply+anyMissing | 13.50481| 12.515321| 10.283444| 10.375656| 9.786971| 4.807364|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x10,benchmark.png)
![](figures/rowAnyMissings,double,10x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|2  |rowAnyMissings | 1.662| 1.8765| 2.38040| 2.2880| 2.4715| 16.757|
|1  |colAnyMissings | 1.701| 2.0185| 2.55151| 2.5215| 2.6730| 18.285|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colAnyMissings | 1.023466| 1.075673| 1.071883| 1.102054| 1.081529| 1.091186|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098577 165.5    4823098 257.6  4823098 257.6
Vcells 5430592  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098571 165.5    4823098 257.6  4823098 257.6
Vcells 5440635  41.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.007816| 0.0089345| 0.0102406| 0.0093945| 0.0100400| 0.056610|
|3  |colSums          | 0.010973| 0.0128310| 0.0138993| 0.0134520| 0.0143490| 0.028863|
|2  |apply+anyMissing | 0.229780| 0.2446615| 0.2524578| 0.2527890| 0.2605235| 0.329304|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colSums          |  1.403915|  1.436118|  1.357271|  1.431902|  1.429183| 0.5098569|
|2  |apply+anyMissing | 29.398669| 27.383905| 24.652562| 26.908191| 25.948556| 5.8170641|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.008400| 0.0092615| 0.0110824| 0.0100330| 0.0108475| 0.053668|
|3  |rowSums          | 0.021914| 0.0240195| 0.0262254| 0.0253225| 0.0265895| 0.062834|
|2  |apply+anyMissing | 0.176330| 0.1911195| 0.2018416| 0.1965545| 0.2062270| 0.358877|


|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnyMissings   |  1.00000|  1.000000|  1.000000|  1.000000|  1.00000| 1.000000|
|3  |rowSums          |  2.60881|  2.593478|  2.366403|  2.523921|  2.45121| 1.170791|
|2  |apply+anyMissing | 20.99167| 20.635912| 18.212853| 19.590800| 19.01148| 6.686983|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x100,benchmark.png)
![](figures/rowAnyMissings,double,100x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|-----:|------:|--------:|-------:|-------:|------:|
|1  |colAnyMissings | 7.816| 8.9345| 10.24063|  9.3945| 10.0400| 56.610|
|2  |rowAnyMissings | 8.400| 9.2615| 11.08237| 10.0330| 10.8475| 53.668|


|   |expr           |      min|     lq|     mean|   median|       uq|       max|
|:--|:--------------|--------:|------:|--------:|--------:|--------:|---------:|
|1  |colAnyMissings | 1.000000| 1.0000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowAnyMissings | 1.074718| 1.0366| 1.082196| 1.067965| 1.080428| 0.9480304|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098788 165.5    4823098 257.6  4823098 257.6
Vcells 5431644  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098782 165.5    4823098 257.6  4823098 257.6
Vcells 5441687  41.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|--------:|--------:|---------:|--------:|
|1  |colAnyMissings   | 0.006277| 0.0072275| 0.007955| 0.007590| 0.0083465| 0.021273|
|3  |colSums          | 0.011505| 0.0130465| 0.014814| 0.013681| 0.0144335| 0.057428|
|2  |apply+anyMissing | 0.120927| 0.1271145| 0.135215| 0.131247| 0.1371110| 0.249352|


|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.832882|  1.805119|  1.862232|  1.802503|  1.729288|  2.699572|
|2  |apply+anyMissing | 19.265095| 17.587617| 16.997551| 17.292095| 16.427365| 11.721525|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.007608| 0.0083755| 0.0091153| 0.0087840| 0.0091350| 0.044236|
|3  |rowSums          | 0.021821| 0.0230625| 0.0238150| 0.0237755| 0.0244555| 0.030841|
|2  |apply+anyMissing | 0.078461| 0.0809120| 0.0842085| 0.0824855| 0.0840945| 0.164839|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |rowSums          |  2.868165| 2.753567| 2.612630| 2.706683| 2.677121| 0.6971923|
|2  |apply+anyMissing | 10.312960| 9.660558| 9.238133| 9.390426| 9.205747| 3.7263541|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x10 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x10,benchmark.png)
![](figures/rowAnyMissings,double,1000x10,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |   min|     lq|    mean| median|     uq|    max|
|:--|:--------------|-----:|------:|-------:|------:|------:|------:|
|1  |colAnyMissings | 6.277| 7.2275| 7.95497|  7.590| 8.3465| 21.273|
|2  |rowAnyMissings | 7.608| 8.3755| 9.11532|  8.784| 9.1350| 44.236|


|   |expr           |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.212044| 1.158838| 1.145865| 1.157312| 1.094471| 2.079443|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099001 165.6    4823098 257.6  4823098 257.6
Vcells 5431788  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3098995 165.6    4823098 257.6  4823098 257.6
Vcells 5441831  41.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.010294| 0.011439| 0.0130494| 0.0122565| 0.0131575| 0.078137|
|3  |colSums          | 0.013276| 0.015621| 0.0169092| 0.0165050| 0.0177865| 0.027615|
|2  |apply+anyMissing | 1.036267| 1.241555| 1.3441009| 1.3079435| 1.3705595| 5.875176|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.0000000|
|3  |colSums          |   1.289683|   1.365591|   1.295788|   1.346632|   1.351815|  0.3534177|
|2  |apply+anyMissing | 100.667088| 108.537023| 103.001368| 106.714274| 104.165647| 75.1907035|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.009179| 0.011338| 0.0132618| 0.0121035| 0.0132975| 0.046598|
|3  |rowSums          | 0.020657| 0.025326| 0.0277575| 0.0268960| 0.0282515| 0.113563|
|2  |apply+anyMissing | 1.044621| 1.262153| 1.3712468| 1.3142265| 1.3562130| 5.976842|


|   |expr             |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowAnyMissings   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |rowSums          |   2.250463|   2.233727|   2.093044|   2.222167|   2.124572|   2.437079|
|2  |apply+anyMissing | 113.805534| 111.320603| 103.398319| 108.582352| 101.990073| 128.263917|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+10x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,10x1000,benchmark.png)
![](figures/rowAnyMissings,double,10x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowAnyMissings |  9.179| 11.338| 13.26179| 12.1035| 13.2975| 46.598|
|1  |colAnyMissings | 10.294| 11.439| 13.04935| 12.2565| 13.1575| 78.137|


|   |expr           |      min|       lq|     mean|   median|        uq|      max|
|:--|:--------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowAnyMissings | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colAnyMissings | 1.121473| 1.008908| 0.983981| 1.012641| 0.9894717| 1.676832|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099200 165.6    4823098 257.6  4823098 257.6
Vcells 5433014  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099194 165.6    4823098 257.6  4823098 257.6
Vcells 5533057  42.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   | 0.058543| 0.0660215| 0.0701224| 0.0686795| 0.0735485|  0.086185|
|3  |colSums          | 0.074509| 0.0839920| 0.0876814| 0.0869410| 0.0900865|  0.140527|
|2  |apply+anyMissing | 2.133637| 2.3885785| 2.5431871| 2.4460470| 2.4807155| 14.591519|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colSums          |  1.272723|  1.272192|  1.250405|  1.265894|  1.224858|   1.630527|
|2  |apply+anyMissing | 36.445638| 36.178798| 36.267838| 35.615387| 33.728975| 169.304624|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnyMissings   | 0.058488| 0.0699005| 0.0754530| 0.0730120| 0.0788075|  0.107944|
|3  |rowSums          | 0.186288| 0.2227075| 0.2288674| 0.2303585| 0.2362835|  0.257695|
|2  |apply+anyMissing | 1.687195| 1.9122250| 2.1238322| 1.9645805| 2.0374010| 13.679137|


|   |expr             |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnyMissings   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums          |  3.185064|  3.186065|  3.033244|  3.155077|  2.998236|   2.387303|
|2  |apply+anyMissing | 28.846857| 27.356385| 28.147743| 26.907639| 25.852882| 126.724385|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+100x1000 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,100x1000,benchmark.png)
![](figures/rowAnyMissings,double,100x1000,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 58.543| 66.0215| 70.12238| 68.6795| 73.5485|  86.185|
|2  |rowAnyMissings | 58.488| 69.9005| 75.45302| 73.0120| 78.8075| 107.944|


|   |expr           |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 0.9990605| 1.058754| 1.076019| 1.063083| 1.071504| 1.252468|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099415 165.6    4823098 257.6  4823098 257.6
Vcells 5433164  41.5   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colAnyMissings = colAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 2L, 
+     FUN = anyMissing), colSums = is.na(colSums(X, na.rm = FALSE)), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3099403 165.6    4823098 257.6  4823098 257.6
Vcells 5533197  42.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowAnyMissings = rowAnyMissings(X), `apply+anyMissing` = apply(X, MARGIN = 1L, 
+     FUN = anyMissing), rowSums = is.na(rowSums(X, na.rm = FALSE)), unit = "ms")
```

_Table: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnyMissings   | 0.045664| 0.0545425| 0.0570652| 0.0562030| 0.0581965| 0.111081|
|3  |colSums          | 0.079533| 0.0949755| 0.0968349| 0.0975970| 0.0991225| 0.114402|
|2  |apply+anyMissing | 0.684726| 0.7142230| 0.7810541| 0.7270485| 0.7369300| 6.137116|


|   |expr             |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnyMissings   |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums          |  1.74170|  1.741312|  1.696916|  1.736509|  1.703238|  1.029897|
|2  |apply+anyMissing | 14.99488| 13.094798| 13.687043| 12.936115| 12.662789| 55.249017|
_Table: Benchmarking of rowAnyMissings(), apply+anyMissing() and rowSums() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnyMissings   | 0.062888| 0.0749475| 0.0858354| 0.0782485| 0.0832875| 0.384114|
|3  |rowSums          | 0.190049| 0.2258720| 0.2381520| 0.2332735| 0.2391530| 0.372793|
|2  |apply+anyMissing | 0.715080| 0.7563030| 0.8566680| 0.7718235| 0.7907575| 6.172492|


|   |expr             |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |rowAnyMissings   |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |rowSums          |  3.022023|  3.013736| 2.774521| 2.981188| 2.871415|  0.970527|
|2  |apply+anyMissing | 11.370691| 10.091104| 9.980361| 9.863748| 9.494312| 16.069427|
_Figure: Benchmarking of colAnyMissings(), apply+anyMissing() and colSums() on double+1000x100 data  as well as rowAnyMissings(), apply+anyMissing() and rowSums() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnyMissings,double,1000x100,benchmark.png)
![](figures/rowAnyMissings,double,1000x100,benchmark.png)
_Table: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr           |    min|      lq|     mean|  median|      uq|     max|
|:--|:--------------|------:|-------:|--------:|-------:|-------:|-------:|
|1  |colAnyMissings | 45.664| 54.5425| 57.06522| 56.2030| 58.1965| 111.081|
|2  |rowAnyMissings | 62.888| 74.9475| 85.83537| 78.2485| 83.2875| 384.114|


|   |expr           |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colAnyMissings | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowAnyMissings | 1.37719| 1.374112| 1.504163| 1.392248| 1.431143| 3.457963|
_Figure: Benchmarking of colAnyMissings() and rowAnyMissings() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnyMissings_vs_rowAnyMissings,double,1000x100,benchmark.png)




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
Total processing time was 26.34 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 14:58:16 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



