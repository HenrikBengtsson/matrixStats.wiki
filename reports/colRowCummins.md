





[matrixStats]: Benchmark report

---------------------------------------



# colCummins() and rowCummins() benchmarks

This report benchmark the performance of colCummins() and rowCummins() against alternative methods.

## Alternative methods

* apply() + cummin()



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
Ncells 612799 32.8    1168576 62.5  1168576  62.5
Vcells 824806  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611290 32.7    1168576 62.5  1168576  62.5
Vcells 820655  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|       uq|      max|
|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCummins   | 0.007233| 0.0080015| 0.0099442| 0.0086930| 0.009116| 0.146768|
|apply+cummin | 0.109796| 0.1126940| 0.1155400| 0.1138495| 0.115910| 0.223821|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 15.17987| 14.08411| 11.61882| 13.09669| 12.71501| 1.524999|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCummins   | 0.007421| 0.0081535| 0.0102654| 0.0089315| 0.0093165| 0.146184|
|apply+cummin | 0.110664| 0.1125870| 0.1155972| 0.1136285| 0.1159795| 0.215627|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 14.91228| 13.80843| 11.26082| 12.72222| 12.44883| 1.475038|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x10,benchmark.png)
![](figures/rowCummins,integer,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|     lq|     mean| median|     uq|     max|
|:----------|-----:|------:|--------:|------:|------:|-------:|
|colCummins | 7.233| 8.0015|  9.94421| 8.6930| 9.1160| 146.768|
|rowCummins | 7.421| 8.1535| 10.26543| 8.9315| 9.3165| 146.184|


|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowCummins | 1.025992| 1.018996| 1.032302| 1.027436| 1.021994| 0.9960209|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611381 32.7    1168576 62.5  1168576  62.5
Vcells 821734  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611375 32.7    1168576 62.5  1168576  62.5
Vcells 826777  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max|
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|colCummins   | 0.094453| 0.102928| 0.1080312| 0.108564| 0.1118435| 0.132194|
|apply+cummin | 1.231333| 1.245701| 1.3093562| 1.251812| 1.2624780| 6.640162|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|apply+cummin | 13.03646| 12.10264| 12.12017| 11.53063| 11.2879| 50.23043|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCummins   | 0.091016| 0.0927575| 0.0956554| 0.0942625| 0.0956665| 0.132939|
|apply+cummin | 1.237625| 1.2538405| 1.3160231| 1.2608880| 1.2688580| 6.596208|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 13.59788| 13.5174| 13.75796| 13.37635| 13.26335| 49.61831|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x100,benchmark.png)
![](figures/rowCummins,integer,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|       lq|      mean|   median|       uq|     max|
|:--|:----------|------:|--------:|---------:|--------:|--------:|-------:|
|2  |rowCummins | 91.016|  92.7575|  95.65539|  94.2625|  95.6665| 132.939|
|1  |colCummins | 94.453| 102.9280| 108.03120| 108.5640| 111.8435| 132.194|


|   |expr       |      min|       lq|     mean|  median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colCummins | 1.037763| 1.109646| 1.129379| 1.15172| 1.169098| 0.9943959|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611415 32.7    1168576 62.5  1168576  62.5
Vcells 821970  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611409 32.7    1168576 62.5  1168576  62.5
Vcells 827013  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max|
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|colCummins   | 0.094792| 0.1035125| 0.1063645| 0.107141| 0.1087590| 0.155834|
|apply+cummin | 0.904424| 0.9121740| 0.9576206| 0.917892| 0.9257865| 4.453181|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cummin | 9.541143| 8.812211| 9.003196| 8.567141| 8.512275| 28.57644|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|    median|        uq|      max|
|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCummins   | 0.099598| 0.1057525| 0.1426515| 0.1070255| 0.1081295| 3.623536|
|apply+cummin | 0.916091| 0.9362545| 0.9426529| 0.9412400| 0.9467960| 1.044515|


|expr         |      min|       lq|     mean|  median|      uq|       max|
|:------------|--------:|--------:|--------:|-------:|-------:|---------:|
|rowCummins   | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000| 1.0000000|
|apply+cummin | 9.197885| 8.853261| 6.608085| 8.79454| 8.75613| 0.2882585|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x10,benchmark.png)
![](figures/rowCummins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |    min|       lq|     mean|   median|       uq|      max|
|:--|:----------|------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 99.598| 105.7525| 142.6515| 107.0255| 108.1295| 3623.536|
|1  |colCummins | 94.792| 103.5125| 106.3645| 107.1410| 108.7590|  155.834|


|   |expr       |      min|        lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 0.951746| 0.9788185| 0.7456251| 1.001079| 1.005822| 0.0430061|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611452 32.7    1168576 62.5  1168576  62.5
Vcells 822552  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611446 32.7    1168576 62.5  1168576  62.5
Vcells 827595  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|      max|
|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|colCummins   | 0.119860| 0.1261365| 0.1314128| 0.131825| 0.135479| 0.158199|
|apply+cummin | 4.029753| 4.0986745| 4.2469322| 4.170068| 4.229744| 7.653782|


|expr         |     min|       lq|    mean|   median|       uq|      max|
|:------------|-------:|--------:|-------:|--------:|--------:|--------:|
|colCummins   |  1.0000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 33.6205| 32.49396| 32.3175| 31.63336| 31.22067| 48.38072|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|      max|
|:------------|--------:|---------:|---------:|--------:|---------:|--------:|
|rowCummins   | 0.104588| 0.1100795| 0.1481979| 0.114656| 0.1215025| 3.342432|
|apply+cummin | 4.037925| 4.1093310| 4.2084211| 4.152516| 4.2285335| 7.362280|


|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 38.60792| 37.33057| 28.3973| 36.21718| 34.80203| 2.202672|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,10x1000,benchmark.png)
![](figures/rowCummins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|       lq|     mean|  median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowCummins | 104.588| 110.0795| 148.1979| 114.656| 121.5025| 3342.432|
|1  |colCummins | 119.860| 126.1365| 131.4127| 131.825| 135.4790|  158.199|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.146021| 1.145867| 0.8867382| 1.149744| 1.115031| 0.0473305|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611481 32.7    1168576 62.5  1168576  62.5
Vcells 822924  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611484 32.7    1168576 62.5  1168576  62.5
Vcells 872982  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|      max|
|:------------|---------:|---------:|---------:|---------:|---------:|--------:|
|colCummins   |  1.056401|  1.066274|  1.183809|  1.070339|  1.085719|  6.46539|
|apply+cummin | 11.701256| 11.863280| 13.061670| 11.929707| 12.139965| 17.63162|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 11.07653| 11.12592| 11.03359| 11.14573| 11.18149| 2.727078|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|         lq|      mean|     median|         uq|       max|
|:------------|---------:|----------:|---------:|----------:|----------:|---------:|
|rowCummins   |  0.850578|  0.8643865|  1.074146|  0.8773035|  0.8928495|  6.062544|
|apply+cummin | 11.839049| 11.9523760| 13.192157| 12.0544420| 12.5965000| 17.918720|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000| 1.000000|
|apply+cummin | 13.91883| 13.82758| 12.28153| 13.74033| 14.1082| 2.955644|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,100x1000,benchmark.png)
![](figures/rowCummins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|     mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|--------:|---------:|---------:|--------:|
|2  |rowCummins |  850.578|  864.3865| 1074.146|  877.3035|  892.8495| 6062.544|
|1  |colCummins | 1056.401| 1066.2740| 1183.809| 1070.3385| 1085.7195| 6465.390|


|   |expr       |     min|       lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.24198| 1.233562| 1.102093| 1.220032| 1.216016| 1.066448|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611523 32.7    1168576 62.5  1168576  62.5
Vcells 823398  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611517 32.7    1168576 62.5  1168576  62.5
Vcells 873441  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|        max|
|:------------|--------:|--------:|---------:|--------:|--------:|----------:|
|colCummins   | 1.003697| 1.025515|  1.226005| 1.030661| 1.043286|   4.422205|
|apply+cummin | 8.417973| 8.519400| 10.217230| 8.566284| 8.647474| 113.453572|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cummin | 8.386966| 8.307435| 8.333756| 8.311443| 8.288694| 25.65543|
_Table: Benchmarking of rowCummins() and apply+cummin() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|        uq|       max|
|:------------|--------:|---------:|---------:|--------:|---------:|---------:|
|rowCummins   | 0.822199| 0.8287315| 0.9079851| 0.836114| 0.8499175|  4.346112|
|apply+cummin | 8.538807| 8.5832570| 9.4086384| 8.651915| 8.9381420| 12.171446|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 10.38533| 10.3571| 10.36211| 10.34777| 10.51648| 2.800537|
_Figure: Benchmarking of colCummins() and apply+cummin() on integer+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,integer,1000x100,benchmark.png)
![](figures/rowCummins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |rowCummins |  822.199|  828.7315|  907.9851|  836.114|  849.9175| 4346.112|
|1  |colCummins | 1003.697| 1025.5150| 1226.0054| 1030.661| 1043.2855| 4422.205|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colCummins | 1.220747| 1.237451| 1.350248| 1.232681| 1.227514| 1.017508|
_Figure: Benchmarking of colCummins() and rowCummins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,integer,1000x100,benchmark.png)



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
Ncells 611568 32.7    1168576 62.5  1168576  62.5
Vcells 939015  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611553 32.7    1168576 62.5  1168576  62.5
Vcells 939143  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|colCummins   | 0.007633| 0.008303| 0.0092894| 0.0091945| 0.0097080| 0.036621|
|apply+cummin | 0.111533| 0.114247| 0.1168278| 0.1153745| 0.1169415| 0.214702|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 14.61195| 13.75973| 12.57649| 12.54821| 12.04589| 5.862811|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|       uq|      max|
|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|rowCummins   | 0.007768| 0.008585| 0.0094843| 0.0092245| 0.009840| 0.035881|
|apply+cummin | 0.111853| 0.114525| 0.1174164| 0.1156435| 0.117114| 0.215331|


|expr         |     min|       lq|     mean|   median|       uq|      max|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|rowCummins   |  1.0000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cummin | 14.3992| 13.34013| 12.38003| 12.53656| 11.90183| 6.001254|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x10,benchmark.png)
![](figures/rowCummins,double,10x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |   min|    lq|    mean| median|    uq|    max|
|:----------|-----:|-----:|-------:|------:|-----:|------:|
|colCummins | 7.633| 8.303| 9.28938| 9.1945| 9.708| 36.621|
|rowCummins | 7.768| 8.585| 9.48434| 9.2245| 9.840| 35.881|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCummins | 1.017686| 1.033964| 1.020987| 1.003263| 1.013597| 0.979793|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611597 32.7    1168576 62.5  1168576  62.5
Vcells 939692  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611591 32.7    1168576 62.5  1168576  62.5
Vcells 949735  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|colCummins   | 0.112183| 0.124523| 0.1262847| 0.1257405| 0.1276565| 0.152599|
|apply+cummin | 1.253541| 1.280781| 1.4311289| 1.2877220| 1.2967670| 6.095177|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 11.17407| 10.2855| 11.33256| 10.24111| 10.15825| 39.94244|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|       uq|      max|
|:------------|--------:|--------:|---------:|--------:|--------:|--------:|
|rowCummins   | 0.123091| 0.127092| 0.1306788| 0.129110| 0.132229| 0.158301|
|apply+cummin | 1.271428| 1.289646| 1.4430198| 1.297003| 1.305109| 6.120115|


|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|  1.00000|
|apply+cummin | 10.32917| 10.14734| 11.0425| 10.04572| 9.870062| 38.66125|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x100,benchmark.png)
![](figures/rowCummins,double,100x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|      lq|     mean|   median|       uq|     max|
|:----------|-------:|-------:|--------:|--------:|--------:|-------:|
|colCummins | 112.183| 124.523| 126.2847| 125.7405| 127.6565| 152.599|
|rowCummins | 123.091| 127.092| 130.6788| 129.1100| 132.2290| 158.301|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCummins | 1.097234| 1.020631| 1.034795| 1.026797| 1.035819| 1.037366|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611631 32.7    1168576 62.5  1168576  62.5
Vcells 940479  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611625 32.7    1168576 62.5  1168576  62.5
Vcells 950522  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|colCummins   | 0.109914| 0.117993| 0.1198789| 0.1195095| 0.1208770| 0.156227|
|apply+cummin | 0.913984| 0.923042| 1.0297309| 0.9254300| 0.9293255| 4.331264|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cummin | 8.315447| 7.822854| 8.589757| 7.743569| 7.688191| 27.72417|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCummins   | 0.129766| 0.132709| 0.1682167| 0.1343335| 0.1356615| 3.459119|
|apply+cummin | 0.915694| 0.925309| 0.9973878| 0.9282435| 0.9329905| 4.284061|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCummins   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+cummin | 7.056502| 6.972466| 5.929184| 6.909993| 6.877342| 1.238483|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x10 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x10,benchmark.png)
![](figures/rowCummins,double,1000x10,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |     min|      lq|     mean|   median|       uq|      max|
|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|colCummins | 109.914| 117.993| 119.8789| 119.5095| 120.8770|  156.227|
|rowCummins | 129.766| 132.709| 168.2167| 134.3335| 135.6615| 3459.119|


|expr       |      min|       lq|     mean|  median|      uq|      max|
|:----------|--------:|--------:|--------:|-------:|-------:|--------:|
|colCummins | 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|  1.00000|
|rowCummins | 1.180614| 1.124719| 1.403221| 1.12404| 1.12231| 22.14162|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611668 32.7    1168576 62.5  1168576  62.5
Vcells 940504  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611662 32.7    1168576 62.5  1168576  62.5
Vcells 950547  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|       uq|      max|
|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|colCummins   | 0.139323| 0.145209| 0.1513531| 0.1511655| 0.156178| 0.179299|
|apply+cummin | 4.102064| 4.162636| 4.3467512| 4.2014370| 4.293405| 7.452446|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 29.44283| 28.66652| 28.71927| 27.79362| 27.49046| 41.56435|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCummins   | 0.136147| 0.139120| 0.1775546| 0.1437765| 0.1495315| 3.405141|
|apply+cummin | 4.105945| 4.172409| 4.3282395| 4.1962815| 4.3020940| 7.642977|


|expr         |      min|       lq|     mean|   median|       uq|     max|
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.00000|
|apply+cummin | 30.15817| 29.99144| 24.37695| 29.18614| 28.77049| 2.24454|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+10x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,10x1000,benchmark.png)
![](figures/rowCummins,double,10x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |     min|      lq|     mean|   median|       uq|      max|
|:--|:----------|-------:|-------:|--------:|--------:|--------:|--------:|
|2  |rowCummins | 136.147| 139.120| 177.5546| 143.7765| 149.5315| 3405.141|
|1  |colCummins | 139.323| 145.209| 151.3531| 151.1655| 156.1780|  179.299|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colCummins | 1.023328| 1.043768| 0.8524315| 1.051392| 1.044449| 0.0526554|
_Figure: Benchmarking of colCummins() and rowCummins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611697 32.7    1168576 62.5  1168576  62.5
Vcells 941433  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611700 32.7    1168576 62.5  1168576  62.5
Vcells 1041491  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max|
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|
|colCummins   |  1.179698|  1.195907|  1.567012|  1.220006|  1.248093|   5.442671|
|apply+cummin | 12.250742| 12.403845| 15.502126| 14.313951| 16.541031| 118.035831|


|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colCummins   |  1.00000|  1.00000| 1.00000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 10.38464| 10.37191| 9.89279| 11.73268| 13.25304| 21.68711|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |       min|        lq|      mean|    median|        uq|        max|
|:------------|---------:|---------:|---------:|---------:|---------:|----------:|
|rowCummins   |  1.206283|  1.249618|  1.499711|  1.274162|  1.297104|   5.536259|
|apply+cummin | 12.948162| 13.683286| 17.804741| 16.668671| 17.814521| 120.662042|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCummins   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cummin | 10.73393| 10.94997| 11.87212| 13.08207| 13.73407| 21.79487|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+100x1000 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,100x1000,benchmark.png)
![](figures/rowCummins,double,100x1000,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins | 1.179698| 1.195907| 1.567012| 1.220006| 1.248093| 5.442671|
|rowCummins | 1.206283| 1.249618| 1.499711| 1.274162| 1.297104| 5.536259|


|expr       |      min|       lq|      mean|  median|       uq|      max|
|:----------|--------:|--------:|---------:|-------:|--------:|--------:|
|colCummins | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.000000|
|rowCummins | 1.022535| 1.044912| 0.9570508| 1.04439| 1.039269| 1.017195|
_Figure: Benchmarking of colCummins() and rowCummins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611739 32.7    1168576 62.5  1168576  62.5
Vcells 941469  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCummins = colCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 2, FUN = cummin), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  611733 32.7    1168576 62.5  1168576  62.5
Vcells 1041512  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCummins = rowCummins(X), 
+     `apply+cummin` = apply(X, MARGIN = 1, FUN = cummin), unit = "ms")
```

_Table: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|   median|        uq|      max|
|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|colCummins   | 1.126456| 1.147010|  2.493856| 1.170610|  1.192611| 106.4952|
|apply+cummin | 8.655075| 8.736664| 11.234011| 8.837357| 11.964576| 114.0055|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000| 1.000000|
|apply+cummin | 7.683456| 7.616906| 4.504675| 7.549364| 10.03225| 1.070523|
_Table: Benchmarking of rowCummins() and apply+cummin() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|      mean|    median|        uq|      max|
|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|rowCummins   | 1.172138| 1.197169|  2.453108|  1.219081|  1.238004| 106.2108|
|apply+cummin | 9.161299| 9.328352| 12.097410| 12.047358| 12.576621| 114.8574|


|expr         |      min|       lq|     mean|   median|       uq|     max|
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowCummins   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000| 1.00000|
|apply+cummin | 7.815888| 7.792009| 4.931463| 9.882332| 10.15879| 1.08141|
_Figure: Benchmarking of colCummins() and apply+cummin() on double+1000x100 data  as well as rowCummins() and apply+cummin() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCummins,double,1000x100,benchmark.png)
![](figures/rowCummins,double,1000x100,benchmark.png)
_Table: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCummins | 1.126456| 1.147010| 2.493856| 1.170610| 1.192611| 106.4952|
|rowCummins | 1.172138| 1.197169| 2.453108| 1.219081| 1.238004| 106.2108|


|expr       |      min|       lq|      mean|   median|       uq|       max|
|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|colCummins | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|rowCummins | 1.040554| 1.043731| 0.9836605| 1.041407| 1.038061| 0.9973295|
_Figure: Benchmarking of colCummins() and rowCummins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCummins_vs_rowCummins,double,1000x100,benchmark.png)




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
Total processing time was 34.08 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colCummins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:31:33 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



