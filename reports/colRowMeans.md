





[matrixStats]: Benchmark report

---------------------------------------



# colMeans() and rowMeans() benchmarks

This report benchmark the performance of colMeans() and rowMeans() against alternative methods.

## Alternative methods

* .colMeans() and .rowMeans()
* apply() + mean()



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
Ncells 616497 33.0    1168576 62.5  1168576  62.5
Vcells 827706  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615599 32.9    1168576 62.5  1168576  62.5
Vcells 825589  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.007355| 0.007860| 0.0087624| 0.0085225| 0.0090390| 0.032800|
|1  |colMeans   | 0.014193| 0.015206| 0.0159449| 0.0158150| 0.0164755| 0.027566|
|3  |apply+mean | 0.215569| 0.217974| 0.2224661| 0.2196960| 0.2223910| 0.316931|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|1  |colMeans   |  1.929708|  1.934606|  1.819692|  1.855676|  1.822713| 0.8404268|
|3  |apply+mean | 29.309177| 27.732061| 25.388719| 25.778351| 24.603496| 9.6625305|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.006684| 0.0073200| 0.0077826| 0.007702| 0.0080210| 0.018935|
|1  |rowMeans   | 0.013266| 0.0141875| 0.0149426| 0.014720| 0.0153575| 0.027193|
|3  |apply+mean | 0.212327| 0.2166685| 0.2215646| 0.218686| 0.2211825| 0.318073|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans   |  1.98474|  1.938183|  1.920007|  1.911192|  1.914662|  1.436124|
|3  |apply+mean | 31.76646| 29.599522| 28.469375| 28.393404| 27.575427| 16.798152|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x10,benchmark.png)
![](figures/rowMeans,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|      lq|     mean| median|      uq|    max|
|:--|:--------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowMeans | 13.266| 14.1875| 14.94257| 14.720| 15.3575| 27.193|
|1  |colMeans | 14.193| 15.2060| 15.94487| 15.815| 16.4755| 27.566|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.069878| 1.071789| 1.067077| 1.074389| 1.072798| 1.013717|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615666 32.9    1168576 62.5  1168576  62.5
Vcells 826773  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615660 32.9    1168576 62.5  1168576  62.5
Vcells 831816  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colMeans  | 0.107746| 0.1094435| 0.1111904| 0.110390| 0.1116775| 0.129946|
|1  |colMeans   | 0.114994| 0.1174825| 0.1204554| 0.118797| 0.1208940| 0.170876|
|3  |apply+mean | 2.291283| 2.3443360| 2.4734353| 2.417152| 2.4498400| 9.783914|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.067269|  1.073453|  1.083326|  1.076157|  1.082528|  1.314977|
|3  |apply+mean | 21.265597| 21.420514| 22.245047| 21.896476| 21.936737| 75.292152|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.rowMeans  | 0.109095| 0.1102760| 0.1118093| 0.111009| 0.1118375| 0.134488|
|1  |rowMeans   | 0.116350| 0.1176695| 0.1196994| 0.119037| 0.1206780| 0.143869|
|3  |apply+mean | 2.295406| 2.3632460| 2.4820856| 2.417689| 2.4588375| 9.715718|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans   |  1.066502|  1.067045|  1.070567|  1.072318|  1.079048|  1.069753|
|3  |apply+mean | 21.040433| 21.430284| 22.199279| 21.779221| 21.985805| 72.242267|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x100,benchmark.png)
![](figures/rowMeans,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|  median|      uq|     max|
|:--------|-------:|--------:|--------:|-------:|-------:|-------:|
|colMeans | 114.994| 117.4825| 120.4554| 118.797| 120.894| 170.876|
|rowMeans | 116.350| 117.6695| 119.6993| 119.037| 120.678| 143.869|


|expr     |      min|       lq|      mean|  median|        uq|       max|
|:--------|--------:|--------:|---------:|-------:|---------:|---------:|
|colMeans | 1.000000| 1.000000| 1.0000000| 1.00000| 1.0000000| 1.0000000|
|rowMeans | 1.011792| 1.001592| 0.9937231| 1.00202| 0.9982133| 0.8419497|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615698 32.9    1168576 62.5  1168576  62.5
Vcells 827258  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615692 32.9    1168576 62.5  1168576  62.5
Vcells 832301  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.103878| 0.1045355| 0.1064329| 0.1053550| 0.1063610| 0.128788|
|1  |colMeans   | 0.110817| 0.1123800| 0.1146019| 0.1133745| 0.1169590| 0.124920|
|3  |apply+mean | 0.802559| 0.8504205| 0.8631019| 0.8618865| 0.8762705| 0.930265|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMeans   | 1.066799| 1.075041| 1.076753| 1.076119| 1.099642| 0.9699661|
|3  |apply+mean | 7.725977| 8.135232| 8.109355| 8.180784| 8.238645| 7.2232273|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.rowMeans  | 0.115894| 0.1169205| 0.1195736| 0.1175490| 0.118682| 0.164244|
|1  |rowMeans   | 0.123021| 0.1240095| 0.1261507| 0.1250335| 0.125787| 0.163215|
|3  |apply+mean | 0.826902| 0.8654695| 0.8818275| 0.8805845| 0.894809| 1.051848|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |rowMeans   | 1.061496| 1.060631| 1.055004| 1.063671| 1.059866| 0.9937349|
|3  |apply+mean | 7.134985| 7.402205| 7.374767| 7.491212| 7.539551| 6.4041791|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x10,benchmark.png)
![](figures/rowMeans,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |     min|       lq|     mean|   median|      uq|     max|
|:--------|-------:|--------:|--------:|--------:|-------:|-------:|
|colMeans | 110.817| 112.3800| 114.6019| 113.3745| 116.959| 124.920|
|rowMeans | 123.021| 124.0095| 126.1507| 125.0335| 125.787| 163.215|


|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMeans | 1.110127| 1.103484| 1.100773| 1.102836| 1.075479| 1.306556|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615737 32.9    1168576 62.5  1168576  62.5
Vcells 827584  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615731 32.9    1168576 62.5  1168576  62.5
Vcells 832627  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|     median|         uq|       max|
|:--|:----------|---------:|---------:|----------:|----------:|----------:|---------:|
|2  |.colMeans  |  0.124854|  0.128077|  0.1414962|  0.1325855|  0.1430055|  0.239038|
|1  |colMeans   |  0.131846|  0.135166|  0.1472945|  0.1433655|  0.1538465|  0.216534|
|3  |apply+mean | 16.352235| 16.667565| 17.1423880| 16.7903490| 16.9642070| 20.651092|


|   |expr       |        min|         lq|       mean|     median|         uq|       max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|---------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|  1.000000|
|1  |colMeans   |   1.056001|   1.055349|   1.040978|   1.081306|   1.075808|  0.905856|
|3  |apply+mean | 130.970854| 130.137062| 121.150855| 126.637898| 118.626256| 86.392507|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|    median|         uq|       max|
|:--|:----------|---------:|----------:|----------:|---------:|----------:|---------:|
|2  |.rowMeans  |  0.123974|  0.1256885|  0.1291278|  0.128458|  0.1308340|  0.154547|
|1  |rowMeans   |  0.130642|  0.1330410|  0.1388638|  0.138923|  0.1430545|  0.164034|
|3  |apply+mean | 16.501426| 16.6759575| 17.1539277| 16.832155| 16.9792815| 20.447843|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.rowMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |rowMeans   |   1.053786|   1.058498|   1.075398|   1.081466|   1.093405|   1.061386|
|3  |apply+mean | 133.103925| 132.676876| 132.844534| 131.032357| 129.777287| 132.308249|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,10x1000,benchmark.png)
![](figures/rowMeans,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|      lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|-------:|--------:|--------:|--------:|-------:|
|2  |rowMeans | 130.642| 133.041| 138.8638| 138.9230| 143.0545| 164.034|
|1  |colMeans | 131.846| 135.166| 147.2945| 143.3655| 153.8465| 216.534|


|   |expr     |      min|       lq|     mean|   median|      uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|-------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colMeans | 1.009216| 1.015972| 1.060712| 1.031978| 1.07544| 1.320056|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615771 32.9    1168576 62.5  1168576  62.5
Vcells 828527  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615765 32.9    1168576 62.5  1168576  62.5
Vcells 878570  6.8    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  |  1.018484|  1.021468|  1.029684|  1.025489|  1.034686|  1.06450|
|1  |colMeans   |  1.026822|  1.030705|  1.041327|  1.037886|  1.052151|  1.08010|
|3  |apply+mean | 22.297491| 22.920861| 23.795439| 23.031650| 23.262644| 30.67818|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.008187|  1.009043|  1.011307|  1.012089|  1.016879|  1.014655|
|3  |apply+mean | 21.892824| 22.439138| 23.109449| 22.459199| 22.482805| 28.819337|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.035169|  1.037127|  1.046581|  1.040623|  1.051130|  1.142496|
|1  |rowMeans   |  1.042180|  1.044750|  1.055888|  1.054334|  1.063668|  1.087839|
|3  |apply+mean | 22.303165| 22.976802| 23.919875| 23.160355| 23.569271| 31.184639|


|   |expr       |       min|       lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|1  |rowMeans   |  1.006773|  1.00735|  1.008892|  1.013176|  1.011929|  0.95216|
|3  |apply+mean | 21.545434| 22.15427| 22.855255| 22.256240| 22.422794| 27.29518|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,100x1000,benchmark.png)
![](figures/rowMeans,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMeans | 1.026822| 1.030705| 1.041327| 1.037886| 1.052151| 1.080100|
|rowMeans | 1.042180| 1.044750| 1.055888| 1.054334| 1.063668| 1.087839|


|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMeans | 1.014957| 1.013627| 1.013983| 1.015848| 1.010947| 1.007165|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615807 32.9    1168576 62.5  1168576  62.5
Vcells 829098  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615801 32.9    1168576 62.5  1168576  62.5
Vcells 879141  6.8    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colMeans  | 0.984671| 0.987102| 0.997170| 0.992417| 1.004284|  1.040784|
|1  |colMeans   | 0.992758| 0.996354| 1.007776| 1.003894| 1.012887|  1.162181|
|3  |apply+mean | 7.620838| 8.115591| 8.457905| 8.174065| 8.222231| 12.028477|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.colMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |colMeans   | 1.008213| 1.009373| 1.010636| 1.011565| 1.008566|  1.11664|
|3  |apply+mean | 7.739476| 8.221634| 8.481909| 8.236523| 8.187161| 11.55713|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.033761| 1.035279| 1.039530| 1.037256| 1.040790|  1.062265|
|1  |rowMeans   | 1.040556| 1.042663| 1.048349| 1.047632| 1.051621|  1.077414|
|3  |apply+mean | 7.778597| 8.257378| 8.626841| 8.317778| 8.399888| 12.217334|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |rowMeans   | 1.006573| 1.007132| 1.008483| 1.010004| 1.010407|  1.014261|
|3  |apply+mean | 7.524560| 7.975993| 8.298788| 8.019025| 8.070688| 11.501211|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,integer,1000x100,benchmark.png)
![](figures/rowMeans,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr     |      min|       lq|     mean|   median|       uq|      max|
|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMeans |  992.758|  996.354| 1007.776| 1003.894| 1012.886| 1162.181|
|rowMeans | 1040.556| 1042.663| 1048.349| 1047.632| 1051.621| 1077.414|


|expr     |      min|       lq|     mean|   median|       uq|       max|
|:--------|--------:|--------:|--------:|--------:|--------:|---------:|
|colMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowMeans | 1.048147| 1.046479| 1.040259| 1.043568| 1.038242| 0.9270621|
_Figure: Benchmarking of colMeans() and rowMeans() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,integer,1000x100,benchmark.png)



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
Ncells 615857 32.9    1168576 62.5  1168576  62.5
Vcells 944854  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615839 32.9    1168576 62.5  1168576  62.5
Vcells 944977  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.007071| 0.007724| 0.0083297| 0.0081770| 0.0087620| 0.019944|
|1  |colMeans   | 0.014260| 0.014955| 0.0156822| 0.0156775| 0.0162195| 0.023504|
|3  |apply+mean | 0.216257| 0.219285| 0.2226997| 0.2208135| 0.2231420| 0.316320|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|1  |colMeans   |  2.016688|  1.936173|  1.882694|  1.917268|  1.851119|  1.17850|
|3  |apply+mean | 30.583651| 28.390083| 26.735746| 27.004219| 25.467017| 15.86041|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|--------:|--------:|
|2  |.rowMeans  | 0.006549| 0.007069| 0.0075886| 0.0075840| 0.007943| 0.014135|
|1  |rowMeans   | 0.013168| 0.013920| 0.0149314| 0.0146105| 0.015345| 0.027904|
|3  |apply+mean | 0.214629| 0.218981| 0.2223437| 0.2205775| 0.222630| 0.320459|


|   |expr       |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.00000|  1.00000|  1.00000|  1.000000|
|1  |rowMeans   |  2.010689|  1.969161|  1.96761|  1.92649|  1.93189|  1.974107|
|3  |apply+mean | 32.772790| 30.977649| 29.29982| 29.08459| 28.02845| 22.671312|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x10,benchmark.png)
![](figures/rowMeans,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |    min|     lq|     mean|  median|      uq|    max|
|:--|:--------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowMeans | 13.168| 13.920| 14.93135| 14.6105| 15.3450| 27.904|
|1  |colMeans | 14.260| 14.955| 15.68220| 15.6775| 16.2195| 23.504|


|   |expr     |      min|       lq|     mean|  median|       uq|       max|
|:--|:--------|--------:|--------:|--------:|-------:|--------:|---------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|1  |colMeans | 1.082928| 1.074353| 1.050287| 1.07303| 1.056989| 0.8423165|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615882 32.9    1168576 62.5  1168576  62.5
Vcells 945643  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615876 32.9    1168576 62.5  1168576  62.5
Vcells 955686  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.099691| 0.1035785| 0.1054620| 0.1050160| 0.1067995| 0.122962|
|1  |colMeans   | 0.107443| 0.1111235| 0.1136787| 0.1133675| 0.1147685| 0.151814|
|3  |apply+mean | 2.340428| 2.3651905| 2.4610126| 2.3747285| 2.4058475| 8.588336|


|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.07776|  1.072843|  1.077911|  1.079526|  1.074617|  1.234642|
|3  |apply+mean | 23.47682| 22.834763| 23.335543| 22.613016| 22.526767| 69.845448|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.097414| 0.0984025| 0.0994805| 0.0990685| 0.0998105| 0.112404|
|1  |rowMeans   | 0.104431| 0.1054855| 0.1073139| 0.1067055| 0.1080785| 0.122780|
|3  |apply+mean | 2.329380| 2.3650505| 2.4620558| 2.3766020| 2.3995635| 8.619219|


|   |expr       |       min|       lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.00000|
|1  |rowMeans   |  1.072033|  1.07198|  1.078743|  1.077088|  1.082837|  1.09231|
|3  |apply+mean | 23.912169| 24.03446| 24.749135| 23.989482| 24.041193| 76.68071|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x100,benchmark.png)
![](figures/rowMeans,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMeans | 104.431| 105.4855| 107.3139| 106.7055| 108.0785| 122.780|
|1  |colMeans | 107.443| 111.1235| 113.6787| 113.3675| 114.7685| 151.814|


|   |expr     |      min|       lq|    mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.028842| 1.053448| 1.05931| 1.062434| 1.061899| 1.236472|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615914 32.9    1168576 62.5  1168576  62.5
Vcells 945663  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615908 32.9    1168576 62.5  1168576  62.5
Vcells 955706  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.108841| 0.1247700| 0.1306814| 0.1259715| 0.137140| 0.157286|
|1  |colMeans   | 0.114388| 0.1324755| 0.1387338| 0.1334800| 0.145275| 0.175777|
|3  |apply+mean | 0.846391| 0.8545575| 0.9007787| 0.8582245| 0.869790| 4.456912|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colMeans   | 1.050964| 1.061758| 1.061619| 1.059605| 1.059319|  1.117563|
|3  |apply+mean | 7.776399| 6.849062| 6.892936| 6.812847| 6.342351| 28.336355|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.098492| 0.099073| 0.1000158| 0.0995855| 0.0999430| 0.113002|
|1  |rowMeans   | 0.105080| 0.106321| 0.1079000| 0.1072945| 0.1078305| 0.138962|
|3  |apply+mean | 0.850180| 0.855937| 0.9023801| 0.8603545| 0.8707225| 4.417428|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |.rowMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |rowMeans   | 1.066889| 1.073158| 1.078830| 1.077411| 1.078920|  1.22973|
|3  |apply+mean | 8.631970| 8.639458| 9.022379| 8.639355| 8.712191| 39.09159|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x10,benchmark.png)
![](figures/rowMeans,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMeans | 105.080| 106.3210| 107.9000| 107.2945| 107.8305| 138.962|
|1  |colMeans | 114.388| 132.4755| 138.7338| 133.4800| 145.2750| 175.777|


|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.08858| 1.245996| 1.285763| 1.244053| 1.347253| 1.264928|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615944 32.9    1168576 62.5  1168576  62.5
Vcells 946621  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615947 32.9    1168576 62.5  1168576  62.5
Vcells 956679  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|         uq|       max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|---------:|
|2  |.colMeans  |  0.109532|  0.1459115|  0.1797036|  0.1734875|  0.2089315|  0.290783|
|1  |colMeans   |  0.117430|  0.1598390|  0.1919758|  0.1880955|  0.2189040|  0.298934|
|3  |apply+mean | 16.810641| 16.9649135| 17.4429730| 17.0867810| 17.2746645| 20.568158|


|   |expr       |        min|         lq|      mean|    median|        uq|       max|
|:--|:----------|----------:|----------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |   1.000000|   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |   1.072107|   1.095452|  1.068291|  1.084202|  1.047731|  1.028031|
|3  |apply+mean | 153.476984| 116.268516| 97.065235| 98.489983| 82.680996| 70.733702|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|         uq|       max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|---------:|
|2  |.rowMeans  |  0.111858|  0.1131235|  0.1168611|  0.1160335|  0.1188365|  0.139379|
|1  |rowMeans   |  0.119027|  0.1205055|  0.1259215|  0.1253390|  0.1297315|  0.153371|
|3  |apply+mean | 16.809477| 17.0372265| 17.6539397| 17.1568260| 17.3722415| 31.208981|


|   |expr       |       min|         lq|       mean|     median|         uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|----------:|
|2  |.rowMeans  |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |rowMeans   |   1.06409|   1.065256|   1.077531|   1.080197|   1.091681|   1.100388|
|3  |apply+mean | 150.27514| 150.607314| 151.067731| 147.860971| 146.186075| 223.914514|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,10x1000,benchmark.png)
![](figures/rowMeans,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|     max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMeans | 119.027| 120.5055| 125.9215| 125.3390| 129.7315| 153.371|
|1  |colMeans | 117.430| 159.8390| 191.9758| 188.0955| 218.9040| 298.934|


|   |expr     |       min|       lq|     mean|   median|       uq|      max|
|:--|:--------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 0.9865829| 1.326404| 1.524567| 1.500694| 1.687362| 1.949091|
_Figure: Benchmarking of colMeans() and rowMeans() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 615987 32.9    1168576 62.5  1168576  62.5
Vcells 947788  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  615981 32.9    1168576 62.5  1168576  62.5
Vcells 1047831  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|        uq|       max|
|:--|:----------|---------:|----------:|----------:|----------:|---------:|---------:|
|2  |.colMeans  |  0.951876|  0.9594410|  0.9766858|  0.9669685|  0.992792|  1.069365|
|1  |colMeans   |  0.960190|  0.9693555|  0.9876773|  0.9770495|  1.003694|  1.081815|
|3  |apply+mean | 22.925121| 23.1911815| 24.5369013| 23.3092445| 23.860587| 31.975697|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans   |  1.008734|  1.010334|  1.011254|  1.010425|  1.010982|  1.011642|
|3  |apply+mean | 24.084146| 24.171556| 25.122614| 24.105485| 24.033822| 29.901574|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|       mean|     median|         uq|       max|
|:--|:----------|---------:|---------:|----------:|----------:|----------:|---------:|
|2  |.rowMeans  |  0.911022|  0.915330|  0.9288945|  0.9191815|  0.9467315|  0.987610|
|1  |rowMeans   |  0.919357|  0.923075|  0.9407226|  0.9335330|  0.9605290|  0.977801|
|3  |apply+mean | 23.096202| 23.328542| 24.9933571| 23.9649075| 24.9864145| 32.352727|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.rowMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|1  |rowMeans   |  1.009149|  1.008461|  1.012733|  1.015613|  1.014574|  0.9900679|
|3  |apply+mean | 25.351969| 25.486483| 26.906562| 26.072008| 26.392292| 32.7586061|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,100x1000,benchmark.png)
![](figures/rowMeans,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |     min|       lq|     mean|   median|       uq|      max|
|:--|:--------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 919.357| 923.0750| 940.7226| 933.5330|  960.529|  977.801|
|1  |colMeans | 960.190| 969.3555| 987.6773| 977.0495| 1003.694| 1081.815|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.044415| 1.050137| 1.049913| 1.046615| 1.044939| 1.106375|
_Figure: Benchmarking of colMeans() and rowMeans() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 616023 32.9    1168576 62.5  1168576  62.5
Vcells 947812  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMeans = colMeans(X, 
+     na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  616017 32.9    1168576 62.5  1168576  62.5
Vcells 1047855  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMeans = rowMeans(X, 
+     na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), n = ncol(X), 
+     na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1, FUN = mean, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |.colMeans  | 1.062835| 1.085803| 1.099528| 1.097389| 1.113295|   1.169623|
|1  |colMeans   | 1.069471| 1.096728| 1.109521| 1.109029| 1.120719|   1.200803|
|3  |apply+mean | 8.095477| 8.153165| 9.863085| 8.184267| 8.249083| 113.667440|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |.colMeans  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |colMeans   | 1.006244| 1.010061| 1.009088| 1.010608| 1.006668|  1.026658|
|3  |apply+mean | 7.616871| 7.508877| 8.970288| 7.457949| 7.409611| 97.182973|
_Table: Benchmarking of rowMeans(), .rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  | 0.912562| 0.9162765| 0.9237881| 0.9200040| 0.9279505|  0.986027|
|1  |rowMeans   | 0.919765| 0.9242460| 0.9324666| 0.9318975| 0.9370105|  0.972307|
|3  |apply+mean | 8.428537| 8.5154995| 9.2701649| 8.5515375| 8.6823480| 12.294329|


|   |expr       |      min|       lq|      mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|----------:|
|2  |.rowMeans  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.0000000|
|1  |rowMeans   | 1.007893| 1.008698|  1.009394| 1.012928| 1.009764|  0.9860856|
|3  |apply+mean | 9.236125| 9.293591| 10.034947| 9.295109| 9.356478| 12.4685521|
_Figure: Benchmarking of colMeans(), .colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans(), .rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans,double,1000x100,benchmark.png)
![](figures/rowMeans,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr     |      min|       lq|      mean|    median|        uq|      max|
|:--|:--------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |rowMeans |  919.765|  924.246|  932.4666|  931.8975|  937.0105|  972.307|
|1  |colMeans | 1069.471| 1096.727| 1109.5206| 1109.0290| 1120.7190| 1200.803|


|   |expr     |      min|       lq|     mean|   median|       uq|      max|
|:--|:--------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans | 1.162765| 1.186619| 1.189877| 1.190076| 1.196058| 1.235004|
_Figure: Benchmarking of colMeans() and rowMeans() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans_vs_rowMeans,double,1000x100,benchmark.png)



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
Total processing time was 43.93 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:39:16 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



