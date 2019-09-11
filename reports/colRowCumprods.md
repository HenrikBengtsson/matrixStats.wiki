




[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks

This report benchmark the performance of colCumprods() and rowCumprods() against alternative methods.

## Alternative methods

* apply() + cumprod()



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
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3131494 167.3    4823098 257.6  4823098 257.6
Vcells 5910485  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129814 167.2    4823098 257.6  4823098 257.6
Vcells 5905573  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.001179| 0.001513| 0.0019876| 0.0017365| 0.0022080| 0.011635|
|2  |apply+cumprod | 0.028287| 0.029336| 0.0311301| 0.0297130| 0.0301745| 0.135101|


|   |expr          |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|
|2  |apply+cumprod | 23.99237| 19.38929| 15.66178| 17.11086| 13.66599| 11.6116|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods   | 0.001041| 0.0015845| 0.0019834| 0.0020215| 0.002214| 0.009254|
|2  |apply+cumprod | 0.025988| 0.0266050| 0.0287708| 0.0270315| 0.027472| 0.109669|


|   |expr          |      min|       lq|    mean| median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.0000|  1.000|  1.00000|  1.00000|
|2  |apply+cumprod | 24.96446| 16.79079| 14.5056| 13.372| 12.40831| 11.85098|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|    uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|-----:|------:|
|1  |colCumprods | 1.179| 1.5130| 1.98765| 1.7365| 2.208| 11.635|
|2  |rowCumprods | 1.041| 1.5845| 1.98343| 2.0215| 2.214|  9.254|


|   |expr        |       min|       lq|      mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 0.8829517| 1.047257| 0.9978769| 1.164123| 1.002717| 0.7953588|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3128429 167.1    4823098 257.6  4823098 257.6
Vcells 5522010  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3128423 167.1    4823098 257.6  4823098 257.6
Vcells 5527053  42.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.017323| 0.0178020| 0.0190326| 0.0185070| 0.0191090| 0.035864|
|2  |apply+cumprod | 0.183464| 0.1896695| 0.2068245| 0.1924135| 0.1987075| 0.608111|


|   |expr          |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|
|2  |apply+cumprod | 10.59078| 10.65439| 10.86686| 10.3968| 10.39863| 16.95603|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowCumprods   | 0.018232| 0.0185205| 0.0200460| 0.019232| 0.019970| 0.035690|
|2  |apply+cumprod | 0.183332| 0.1873055| 0.2038184| 0.191935| 0.200998| 0.390974|


|   |expr          |      min|       lq|     mean|   median|     uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000| 1.000000|  1.000|  1.00000|
|2  |apply+cumprod | 10.05551| 10.11341| 10.16754| 9.979981| 10.065| 10.95472|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean| median|     uq|    max|
|:--|:-----------|------:|-------:|--------:|------:|------:|------:|
|1  |colCumprods | 17.323| 17.8020| 19.03259| 18.507| 19.109| 35.864|
|2  |rowCumprods | 18.232| 18.5205| 20.04598| 19.232| 19.970| 35.690|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.052474| 1.040361| 1.053245| 1.039174| 1.045057| 0.9951483|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129158 167.2    4823098 257.6  4823098 257.6
Vcells 5525522  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129152 167.2    4823098 257.6  4823098 257.6
Vcells 5530565  42.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.016800| 0.0170275| 0.0179039| 0.0175015| 0.0177825| 0.048752|
|2  |apply+cumprod | 0.110837| 0.1134895| 0.1184866| 0.1148105| 0.1182020| 0.221710|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumprod | 6.597441| 6.665071| 6.617922| 6.560038| 6.647097| 4.547711|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowCumprods   | 0.019522| 0.0198975| 0.0206442| 0.020370| 0.0206740| 0.043338|
|2  |apply+cumprod | 0.111547| 0.1133965| 0.1174916| 0.114533| 0.1177575| 0.195074|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |apply+cumprod | 5.713913| 5.699033| 5.691272| 5.622631| 5.695922| 4.501223|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colCumprods | 16.800| 17.0275| 17.90390| 17.5015| 17.7825| 48.752|
|2  |rowCumprods | 19.522| 19.8975| 20.64418| 20.3700| 20.6740| 43.338|


|   |expr        |      min|       lq|     mean| median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|------:|--------:|---------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.0000000|
|2  |rowCumprods | 1.162024| 1.168551| 1.153055| 1.1639| 1.162604| 0.8889481|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129346 167.2    4823098 257.6  4823098 257.6
Vcells 5526209  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129340 167.2    4823098 257.6  4823098 257.6
Vcells 5531252  42.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.018159| 0.019516| 0.0220353| 0.0202135| 0.0214315| 0.058732|
|2  |apply+cumprod | 0.785815| 0.870431| 0.9189629| 0.9177930| 0.9348275| 1.663597|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 43.27413| 44.60089| 41.70409| 45.40495| 43.61932| 28.32522|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.017331| 0.018640| 0.0196637| 0.0194320| 0.0201595| 0.033425|
|2  |apply+cumprod | 0.785704| 0.883108| 0.9016902| 0.9126395| 0.9279025| 0.981226|


|   |expr          |      min|       lq|    mean|  median|       uq|      max|
|:--|:-------------|--------:|--------:|-------:|-------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.0000|  1.0000|  1.00000|  1.00000|
|2  |apply+cumprod | 45.33518| 47.37704| 45.8555| 46.9658| 46.02805| 29.35605|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowCumprods | 17.331| 18.640| 19.66373| 19.4320| 20.1595| 33.425|
|1  |colCumprods | 18.159| 19.516| 22.03532| 20.2135| 21.4315| 58.732|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.047776| 1.046996| 1.120607| 1.040217| 1.063097| 1.757128|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129545 167.2    4823098 257.6  4823098 257.6
Vcells 5526708  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129533 167.2    4823098 257.6  4823098 257.6
Vcells 5576741  42.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colCumprods   | 0.162829| 0.174725| 0.1948483| 0.194988| 0.2113165|  0.274803|
|2  |apply+cumprod | 1.711355| 1.849235| 2.4970803| 1.990735| 2.2260345| 14.147812|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 10.51014| 10.58369| 12.81551| 10.20952| 10.53413| 51.48347|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.164852| 0.1819515| 0.3211068| 0.1966295| 0.2107195| 12.55524|
|2  |apply+cumprod | 1.713854| 1.8791845| 2.4563963| 2.0454490| 2.2281060| 14.97553|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000| 1.000000|  1.00000|  1.0000| 1.000000|
|2  |apply+cumprod | 10.39632| 10.32794| 7.649781| 10.40255| 10.5738| 1.192771|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|-------:|--------:|--------:|--------:|--------:|---------:|
|1  |colCumprods | 162.829| 174.7250| 194.8483| 194.9880| 211.3165|   274.803|
|2  |rowCumprods | 164.852| 181.9515| 321.1068| 196.6295| 210.7195| 12555.241|


|   |expr        |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|  1.00000|
|2  |rowCumprods | 1.012424| 1.041359| 1.647983| 1.008419| 0.9971749| 45.68815|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129721 167.2    4823098 257.6  4823098 257.6
Vcells 5527250  42.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129715 167.2    4823098 257.6  4823098 257.6
Vcells 5577293  42.6   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods   | 0.157396| 0.1670995| 0.1882302| 0.1894525| 0.205147| 0.232671|
|2  |apply+cumprod | 0.933633| 1.0040575| 1.3488847| 1.1336140| 1.226859| 6.994942|


|   |expr          |      min|      lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|-------:|--------:|--------:|-------:|--------:|
|1  |colCumprods   | 1.000000| 1.00000| 1.000000| 1.000000| 1.00000|  1.00000|
|2  |apply+cumprod | 5.931745| 6.00874| 7.166146| 5.983632| 5.98039| 30.06366|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowCumprods   | 0.170651| 0.204232| 0.2289611| 0.218589| 0.249070|   0.35074|
|2  |apply+cumprod | 1.041603| 1.161631| 3.8869885| 1.236855| 1.305818| 246.84597|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   | 1.000000| 1.000000|  1.00000| 1.000000| 1.000000|   1.0000|
|2  |apply+cumprod | 6.103703| 5.687801| 16.97663| 5.658359| 5.242775| 703.7862|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colCumprods | 157.396| 167.0995| 188.2302| 189.4525| 205.147| 232.671|
|2  |rowCumprods | 170.651| 204.2320| 228.9611| 218.5890| 249.070| 350.740|


|   |expr        |      min|       lq|     mean|   median|       uq|     max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowCumprods | 1.084214| 1.222218| 1.216389| 1.153793| 1.214105| 1.50745|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129921 167.2    4823098 257.6  4823098 257.6
Vcells 5643624  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3129906 167.2    4823098 257.6  4823098 257.6
Vcells 5643752  43.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|      uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|-------:|--------:|
|1  |colCumprods   | 0.001111| 0.0013005| 0.0018058| 0.0015885| 0.00209| 0.009125|
|2  |apply+cumprod | 0.026077| 0.0265900| 0.0282864| 0.0269370| 0.02729| 0.131660|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 23.47165| 20.44598| 15.66419| 16.95751| 13.05742| 14.42849|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.001021| 0.001521| 0.0020010| 0.0019885| 0.0021855| 0.013196|
|2  |apply+cumprod | 0.025187| 0.026088| 0.0275717| 0.0264790| 0.0267710| 0.127347|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 24.66895| 17.15187| 13.77868| 13.31607| 12.24937| 9.650424|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|     lq|    mean| median|     uq|    max|
|:--|:-----------|-----:|------:|-------:|------:|------:|------:|
|1  |colCumprods | 1.111| 1.3005| 1.80580| 1.5885| 2.0900|  9.125|
|2  |rowCumprods | 1.021| 1.5210| 2.00104| 1.9885| 2.1855| 13.196|


|   |expr        |       min|      lq|     mean|  median|       uq|      max|
|:--|:-----------|---------:|-------:|--------:|-------:|--------:|--------:|
|1  |colCumprods | 1.0000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowCumprods | 0.9189919| 1.16955| 1.108118| 1.25181| 1.045694| 1.446137|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130111 167.2    4823098 257.6  4823098 257.6
Vcells 5643746  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130105 167.2    4823098 257.6  4823098 257.6
Vcells 5653789  43.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colCumprods   | 0.011080| 0.0120350| 0.0130208| 0.0125635| 0.0132645| 0.026507|
|2  |apply+cumprod | 0.223481| 0.2380065| 0.2441967| 0.2436855| 0.2504725| 0.359169|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 20.16977| 19.77619| 18.75431| 19.39631| 18.88292| 13.54997|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.008293| 0.0093495| 0.0103351| 0.0099935| 0.0106915| 0.018180|
|2  |apply+cumprod | 0.178096| 0.1863465| 0.1965079| 0.1943180| 0.1982760| 0.321253|


|   |expr          |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|2  |apply+cumprod | 21.47546| 19.93117| 19.01366| 19.44444| 18.5452| 17.67068|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|      uq|    max|
|:--|:-----------|------:|-------:|--------:|-------:|-------:|------:|
|2  |rowCumprods |  8.293|  9.3495| 10.33509|  9.9935| 10.6915| 18.180|
|1  |colCumprods | 11.080| 12.0350| 13.02083| 12.5635| 13.2645| 26.507|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.336067| 1.287235| 1.259866| 1.257167| 1.240659| 1.458031|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130300 167.2    4823098 257.6  4823098 257.6
Vcells 5644630  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130294 167.2    4823098 257.6  4823098 257.6
Vcells 5654673  43.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colCumprods   | 0.024697| 0.0254810| 0.0262129| 0.0261565| 0.026737| 0.033422|
|2  |apply+cumprod | 0.415503| 0.4231685| 0.4346518| 0.4351405| 0.440117| 0.501194|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 16.82403| 16.60722| 16.58162| 16.63604| 16.46097| 14.99593|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods   | 0.023733| 0.025358| 0.0265246| 0.0260705| 0.026838| 0.056133|
|2  |apply+cumprod | 0.374139| 0.377958| 0.3910306| 0.3799035| 0.388023| 0.727019|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 15.76451| 14.90488| 14.74216| 14.57216| 14.45797| 12.95172|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|     lq|     mean|  median|     uq|    max|
|:--|:-----------|------:|------:|--------:|-------:|------:|------:|
|2  |rowCumprods | 23.733| 25.358| 26.52465| 26.0705| 26.838| 56.133|
|1  |colCumprods | 24.697| 25.481| 26.21286| 26.1565| 26.737| 33.422|


|   |expr        |      min|       lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colCumprods | 1.040618| 1.004851| 0.9882453| 1.003299| 0.9962367| 0.5954073|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130488 167.2    4823098 257.6  4823098 257.6
Vcells 5645662  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130482 167.2    4823098 257.6  4823098 257.6
Vcells 5655705  43.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colCumprods   | 0.008298| 0.0112060| 0.0140937| 0.012157| 0.014537| 0.058162|
|2  |apply+cumprod | 0.731720| 0.9233875| 0.9730012| 0.947844| 0.996112| 1.933146|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 88.18028| 82.40117| 69.03797| 77.96693| 68.52253| 33.23727|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowCumprods   | 0.009011| 0.0116105| 0.0125152| 0.0120600| 0.0129505| 0.026102|
|2  |apply+cumprod | 0.753609| 0.9202830| 0.9393824| 0.9484015| 0.9644685| 1.220342|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 83.63212| 79.26299| 75.05944| 78.64026| 74.47346| 46.75282|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |   min|      lq|     mean| median|      uq|    max|
|:--|:-----------|-----:|-------:|--------:|------:|-------:|------:|
|2  |rowCumprods | 9.011| 11.6105| 12.51518| 12.060| 12.9505| 26.102|
|1  |colCumprods | 8.298| 11.2060| 14.09371| 12.157| 14.5370| 58.162|


|   |expr        |       min|        lq|     mean|   median|       uq|      max|
|:--|:-----------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 0.9208745| 0.9651608| 1.126129| 1.008043| 1.122505| 2.228258|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130687 167.2    4823098 257.6  4823098 257.6
Vcells 5645802  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130675 167.2    4823098 257.6  4823098 257.6
Vcells 5745835  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |colCumprods   | 0.100726| 0.117080| 0.2263275| 0.130255| 0.144628|  9.259504|
|2  |apply+cumprod | 2.089845| 2.319695| 2.9610015| 2.487232| 2.802363| 13.163710|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|2  |apply+cumprod | 20.74782| 19.81291| 13.08282| 19.09509| 19.37635| 1.421643|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |     min|        lq|      mean|    median|       uq|       max|
|:--|:-------------|-------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowCumprods   | 0.07308| 0.0807305| 0.0917139| 0.0890325| 0.099789|  0.158626|
|2  |apply+cumprod | 1.69846| 1.8425405| 2.4548722| 1.9856575| 2.100041| 12.071858|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 23.24111| 22.82335| 26.76662| 22.30261| 21.04481| 76.10264|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|      mean|   median|      uq|      max|
|:--|:-----------|-------:|--------:|---------:|--------:|-------:|--------:|
|2  |rowCumprods |  73.080|  80.7305|  91.71393|  89.0325|  99.789|  158.626|
|1  |colCumprods | 100.726| 117.0800| 226.32747| 130.2550| 144.628| 9259.504|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colCumprods | 1.378298| 1.450257| 2.467755| 1.463005| 1.449338| 58.37318|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130863 167.3    4823098 257.6  4823098 257.6
Vcells 5647008  43.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colCumprods = colCumprods(X), `apply+cumprod` = apply(X, MARGIN = 2L, 
+     FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3130857 167.3    4823098 257.6  4823098 257.6
Vcells 5747051  43.9   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), `apply+cumprod` = apply(X, MARGIN = 1L, 
+     FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|       lq|      mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colCumprods   | 0.239112| 0.247733| 0.2582163| 0.252097| 0.265871| 0.347216|
|2  |apply+cumprod | 3.499652| 3.584509| 4.0030626| 3.664509| 3.838303| 9.686864|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 14.63604| 14.46924| 15.50275| 14.53611| 14.43671| 27.89867|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowCumprods   | 0.210093| 0.2177605| 0.2295051| 0.2241835| 0.234256| 0.305243|
|2  |apply+cumprod | 3.515303| 3.5701010| 3.9728440| 3.6847375| 3.800282| 9.107859|


|   |expr          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+cumprod | 16.73213| 16.39462| 17.31048| 16.43626| 16.22278| 29.83806|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |     min|       lq|     mean|   median|      uq|     max|
|:--|:-----------|-------:|--------:|--------:|--------:|-------:|-------:|
|2  |rowCumprods | 210.093| 217.7605| 229.5051| 224.1835| 234.256| 305.243|
|1  |colCumprods | 239.112| 247.7330| 258.2163| 252.0970| 265.871| 347.216|


|   |expr        |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCumprods | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCumprods | 1.138124| 1.13764| 1.125101| 1.124512| 1.134959| 1.137507|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
Total processing time was 26.12 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCumprods')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:01:49 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



