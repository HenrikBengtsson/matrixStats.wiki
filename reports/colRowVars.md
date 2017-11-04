





[matrixStats]: Benchmark report

---------------------------------------




# colVars() and rowVars() benchmarks

This report benchmark the performance of colVars() and rowVars() against alternative methods.

## Alternative methods

* apply() + var()
* colVarColMeans() and rowVarColMeans()
* genefilter::rowVars(t(.)) and genefilter::rowVars()

where

```r
> colVarColMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- colSums(!is.na(x))
+     }     else {
+         n <- nrow(x)
+     }
+     var <- colMeans(x * x, na.rm = na.rm) - (colMeans(x, na.rm = na.rm))^2
+     var * n/(n - 1)
+ }
```

and

```r
> rowVarRowMeans <- function(x, na.rm = TRUE) {
+     if (na.rm) {
+         n <- rowSums(!is.na(x))
+     }     else {
+         n <- ncol(x)
+     }
+     mu <- rowMeans(x, na.rm = na.rm)
+     var <- rowMeans(x * x, na.rm = na.rm) - mu^2
+     var * (n/(n - 1))
+ }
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

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2578752 137.8    3886542 207.6  3205452 171.2
Vcells 2834894  21.7    5203696  39.8  3734038  28.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2582313 138.0    3886542 207.6  3205452 171.2
Vcells 2843609  21.7    5203696  39.8  3734038  28.5
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.002010| 0.0026450| 0.0048928| 0.0031125| 0.0035345| 0.183388|
|2  |colVarColMeans            | 0.011208| 0.0122285| 0.0140952| 0.0136580| 0.0145670| 0.049683|
|4  |genefilter::rowVars(t(.)) | 0.034815| 0.0366170| 0.0456727| 0.0389800| 0.0411860| 0.661023|
|3  |apply+var                 | 0.177330| 0.1823135| 0.1891580| 0.1855790| 0.1888250| 0.417370|


|   |expr                      |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |colVarColMeans            |  5.576119|  4.623251|  2.880791|  4.388112|  4.121375| 0.2709174|
|4  |genefilter::rowVars(t(.)) | 17.320895| 13.843856|  9.334631| 12.523695| 11.652567| 3.6045052|
|3  |apply+var                 | 88.223881| 68.927599| 38.660329| 59.623775| 53.423398| 2.2758850|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.001788| 0.0021415| 0.0047695| 0.0027875| 0.0032770| 0.203815|
|2  |rowVarRowMeans      | 0.010820| 0.0117490| 0.0130763| 0.0128155| 0.0138950| 0.028081|
|4  |genefilter::rowVars | 0.029095| 0.0309370| 0.0340367| 0.0333580| 0.0354150| 0.089192|
|3  |apply+var           | 0.176299| 0.1826570| 0.1877903| 0.1858130| 0.1906085| 0.262391|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|2  |rowVarRowMeans      |  6.051454|  5.486341|  2.741669|  4.597489|  4.240159| 0.1377769|
|4  |genefilter::rowVars | 16.272371| 14.446416|  7.136378| 11.966995| 10.807141| 0.4376125|
|3  |apply+var           | 98.601230| 85.293953| 39.373497| 66.659372| 58.165548| 1.2873979|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x10,benchmark.png)
![](figures/rowVars,integer,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|     max|
|:--|:-------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowVars | 1.788| 2.1415| 4.76946| 2.7875| 3.2770| 203.815|
|1  |colVars | 2.010| 2.6450| 4.89282| 3.1125| 3.5345| 183.388|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 1.124161| 1.235116| 1.025865| 1.116592| 1.078578| 0.8997768|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2719326 145.3    4703850 251.3  3886542 207.6
Vcells 3076544  23.5    5203696  39.8  3734038  28.5
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2719329 145.3    4703850 251.3  3886542 207.6
Vcells 3081602  23.6    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.032585| 0.0341040| 0.0380954| 0.0364720| 0.0406595| 0.056714|
|2  |colVarColMeans            | 0.052916| 0.0565915| 0.0668607| 0.0639415| 0.0765430| 0.123611|
|4  |genefilter::rowVars(t(.)) | 0.151205| 0.1608190| 0.2225028| 0.1730045| 0.2368425| 2.914491|
|3  |apply+var                 | 1.460436| 1.5337545| 1.7093865| 1.6065015| 1.7558975| 4.895395|


|   |expr                      |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colVarColMeans            |  1.623937|  1.659380|  1.755087|  1.753167|  1.882537|  2.17955|
|4  |genefilter::rowVars(t(.)) |  4.640325|  4.715547|  5.840679|  4.743488|  5.825022| 51.38927|
|3  |apply+var                 | 44.819273| 44.972862| 44.871241| 44.047530| 43.185418| 86.31722|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.032529| 0.0350560| 0.0392115| 0.0372660| 0.0413585| 0.075774|
|2  |rowVarRowMeans      | 0.084404| 0.0893865| 0.0970908| 0.0938305| 0.1030350| 0.148960|
|4  |genefilter::rowVars | 0.137814| 0.1457590| 0.1884804| 0.1551265| 0.1711010| 2.846298|
|3  |apply+var           | 1.468229| 1.5371275| 1.6861985| 1.6045940| 1.7304295| 4.361739|


|   |expr                |       min|       lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  2.594731|  2.54982|  2.476082|  2.517858|  2.491265|  1.965846|
|4  |genefilter::rowVars |  4.236650|  4.15789|  4.806766|  4.162682|  4.137021| 37.562990|
|3  |apply+var           | 45.136002| 43.84777| 43.002674| 43.057854| 41.839755| 57.562475|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x100,benchmark.png)
![](figures/rowVars,integer,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colVars | 32.585| 34.104| 38.09537| 36.472| 40.6595| 56.714|
|2  |rowVars | 32.529| 35.056| 39.21148| 37.266| 41.3585| 75.774|


|   |expr    |       min|       lq|     mean|  median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|-------:|--------:|--------:|
|1  |colVars | 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowVars | 0.9982814| 1.027915| 1.029298| 1.02177| 1.017192| 1.336072|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720736 145.4    4703850 251.3  4703850 251.3
Vcells 3081005  23.6    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720730 145.4    4703850 251.3  4703850 251.3
Vcells 3086048  23.6    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.035775| 0.0387940| 0.0411187| 0.0412695| 0.0426560| 0.052991|
|2  |colVarColMeans            | 0.058661| 0.0645845| 0.0692128| 0.0679675| 0.0704930| 0.117199|
|4  |genefilter::rowVars(t(.)) | 0.163730| 0.1812115| 0.2366266| 0.1886845| 0.1970055| 2.437081|
|3  |apply+var                 | 0.297917| 0.3135035| 0.3586671| 0.3363040| 0.3557865| 2.572839|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.639720| 1.664806| 1.683243| 1.646918| 1.652593|  2.211677|
|4  |genefilter::rowVars(t(.)) | 4.576660| 4.671122| 5.754717| 4.572008| 4.618471| 45.990470|
|3  |apply+var                 | 8.327519| 8.081237| 8.722723| 8.148972| 8.340831| 48.552377|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.035554| 0.0398915| 0.0413905| 0.0414465| 0.0425220| 0.057188|
|2  |rowVarRowMeans      | 0.088505| 0.0975995| 0.1025305| 0.1031045| 0.1058965| 0.127585|
|4  |genefilter::rowVars | 0.143982| 0.1612170| 0.2132324| 0.1676735| 0.1760555| 2.397017|
|3  |apply+var           | 0.279431| 0.3123225| 0.3241703| 0.3214545| 0.3314390| 0.432094|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 2.489312| 2.446624| 2.477147| 2.487653| 2.490393|  2.230975|
|4  |genefilter::rowVars | 4.049671| 4.041387| 5.151717| 4.045541| 4.140339| 41.914685|
|3  |apply+var           | 7.859341| 7.829300| 7.831990| 7.755890| 7.794530|  7.555676|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x10,benchmark.png)
![](figures/rowVars,integer,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colVars | 35.775| 38.7940| 41.11871| 41.2695| 42.656| 52.991|
|2  |rowVars | 35.554| 39.8915| 41.39054| 41.4465| 42.522| 57.188|


|   |expr    |       min|      lq|     mean|   median|        uq|      max|
|:--|:-------|---------:|-------:|--------:|--------:|---------:|--------:|
|1  |colVars | 1.0000000| 1.00000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowVars | 0.9938225| 1.02829| 1.006611| 1.004289| 0.9968586| 1.079202|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720853 145.4    4703850 251.3  4703850 251.3
Vcells 3081885  23.6    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720841 145.4    4703850 251.3  4703850 251.3
Vcells 3086918  23.6    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|    median|         uq|       max|
|:--|:-------------------------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |colVars                   |  0.027697|  0.0304210|  0.0355818|  0.033512|  0.0396850|  0.076706|
|2  |colVarColMeans            |  0.054894|  0.0602955|  0.0721499|  0.071782|  0.0795385|  0.120102|
|4  |genefilter::rowVars(t(.)) |  0.158303|  0.1818070|  0.2118326|  0.212908|  0.2325920|  0.333707|
|3  |apply+var                 | 13.703176| 14.3244710| 15.6030154| 15.482437| 16.4156190| 20.366213|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.981947|   1.982035|   2.027720|   2.141979|   2.004246|   1.565745|
|4  |genefilter::rowVars(t(.)) |   5.715529|   5.976365|   5.953403|   6.353187|   5.860955|   4.350468|
|3  |apply+var                 | 494.753078| 470.874429| 438.511503| 461.996792| 413.647953| 265.510038|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|    median|         uq|       max|
|:--|:-------------------|---------:|----------:|----------:|---------:|----------:|---------:|
|1  |rowVars             |  0.027716|  0.0306255|  0.0347973|  0.032312|  0.0388125|  0.050252|
|2  |rowVarRowMeans      |  0.090740|  0.0998845|  0.1083113|  0.106761|  0.1144960|  0.137526|
|4  |genefilter::rowVars |  0.146838|  0.1620205|  0.1814832|  0.180485|  0.1976020|  0.263908|
|3  |apply+var           | 13.778949| 14.4296845| 15.5761152| 15.468794| 16.3129550| 18.942302|


|   |expr                |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |rowVarRowMeans      |   3.273921|   3.261481|   3.112638|   3.304067|   2.949978|   2.736727|
|4  |genefilter::rowVars |   5.297951|   5.290379|   5.215442|   5.585696|   5.091195|   5.251691|
|3  |apply+var           | 497.147821| 471.165679| 447.624632| 478.732189| 420.301578| 376.946231|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,10x1000,benchmark.png)
![](figures/rowVars,integer,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowVars | 27.716| 30.6255| 34.79727| 32.312| 38.8125| 50.252|
|1  |colVars | 27.697| 30.4210| 35.58177| 33.512| 39.6850| 76.706|


|   |expr    |       min|        lq|     mean|   median|      uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|-------:|--------:|
|2  |rowVars | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.00000| 1.000000|
|1  |colVars | 0.9993145| 0.9933226| 1.022545| 1.037138| 1.02248| 1.526427|
_Figure: Benchmarking of colVars() and rowVars() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720952 145.4    4703850 251.3  4703850 251.3
Vcells 3082469  23.6    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2720946 145.4    4703850 251.3  4703850 251.3
Vcells 3132512  23.9    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|    median|         uq|        max|
|:--|:-------------------------|---------:|----------:|----------:|---------:|----------:|----------:|
|1  |colVars                   |  0.312079|  0.3335485|  0.3562665|  0.347946|  0.3725340|   0.609203|
|2  |colVarColMeans            |  0.438109|  0.4706655|  0.6283221|  0.497236|  0.5253745|   3.895632|
|4  |genefilter::rowVars(t(.)) |  1.303078|  1.4160955|  2.1879857|  1.525934|  3.7457850|   4.738513|
|3  |apply+var                 | 14.913068| 15.5291065| 18.7042932| 16.412007| 17.5502405| 217.691492|


|   |expr                      |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colVars                   |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |colVarColMeans            |  1.403840|  1.411086|  1.763629|  1.429061|  1.410273|   6.394637|
|4  |genefilter::rowVars(t(.)) |  4.175475|  4.245546|  6.141430|  4.385548| 10.054881|   7.778217|
|3  |apply+var                 | 47.786195| 46.557267| 52.500846| 47.168257| 47.110440| 357.338181|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|        uq|        max|
|:--|:-------------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowVars             |  0.318542|  0.3536335|  0.3830132|  0.3787885|  0.403075|   0.631591|
|2  |rowVarRowMeans      |  0.746989|  0.7989530|  0.9285222|  0.8422565|  0.895123|   3.764536|
|4  |genefilter::rowVars |  1.183684|  1.2732845|  3.8618557|  1.3384630|  1.439612| 199.121195|
|3  |apply+var           | 14.984334| 15.6679395| 16.9391983| 16.6434615| 17.900036|  21.174485|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  2.345025|  2.259268|  2.424256|  2.223553|  2.220736|   5.960402|
|4  |genefilter::rowVars |  3.715943|  3.600577| 10.082826|  3.533536|  3.571575| 315.269209|
|3  |apply+var           | 47.040371| 44.305586| 44.226146| 43.938666| 44.408699|  33.525628|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,100x1000,benchmark.png)
![](figures/rowVars,integer,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars | 312.079| 333.5485| 356.2665| 347.9460| 372.534| 609.203|
|2  |rowVars | 318.542| 353.6335| 383.0132| 378.7885| 403.075| 631.591|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowVars | 1.020709| 1.060216| 1.075075| 1.088642| 1.081982| 1.03675|
_Figure: Benchmarking of colVars() and rowVars() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721067 145.4    4703850 251.3  4703850 251.3
Vcells 3083176  23.6    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721055 145.4    4703850 251.3  4703850 251.3
Vcells 3133209  24.0    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colVars                   | 0.342983| 0.3678465| 0.4275276| 0.377867| 0.3843625| 3.141841|
|2  |colVarColMeans            | 0.485398| 0.5394430| 0.6474100| 0.550781| 0.5668580| 3.340349|
|4  |genefilter::rowVars(t(.)) | 1.382916| 1.5509205| 2.0435327| 1.585911| 2.0767920| 4.434686|
|3  |apply+var                 | 2.747817| 3.0111700| 3.3878251| 3.081169| 3.2121675| 5.878806|


|   |expr                      |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |colVarColMeans            | 1.415225| 1.466489| 1.514311| 1.457606| 1.474800| 1.063182|
|4  |genefilter::rowVars(t(.)) | 4.032025| 4.216216| 4.779885| 4.197008| 5.403212| 1.411493|
|3  |apply+var                 | 8.011525| 8.185942| 7.924225| 8.154110| 8.357130| 1.871134|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|      mean|    median|        uq|        max|
|:--|:-------------------|--------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowVars             | 0.348100| 0.380967| 0.3983423| 0.4020015| 0.4115920|   0.483667|
|2  |rowVarRowMeans      | 0.801372| 0.858857| 0.9549660| 0.8934070| 0.9218435|   3.015552|
|4  |genefilter::rowVars | 1.237385| 1.354950| 3.7218385| 1.4161235| 1.5704535| 198.386178|
|3  |apply+var           | 2.720278| 2.952262| 3.4030361| 3.0486750| 3.2395215|   5.541037|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|2  |rowVarRowMeans      | 2.302132| 2.254413| 2.397350| 2.222397| 2.239702|   6.234769|
|4  |genefilter::rowVars | 3.554683| 3.556607| 9.343317| 3.522682| 3.815559| 410.171002|
|3  |apply+var           | 7.814645| 7.749389| 8.542994| 7.583740| 7.870711|  11.456306|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on integer+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,integer,1000x100,benchmark.png)
![](figures/rowVars,integer,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 342.983| 367.8465| 427.5276| 377.8670| 384.3625| 3141.841|
|2  |rowVars | 348.100| 380.9670| 398.3423| 402.0015| 411.5920|  483.667|


|   |expr    |      min|       lq|      mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|---------:|-------:|--------:|---------:|
|1  |colVars | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.0000000|
|2  |rowVars | 1.014919| 1.035668| 0.9317347| 1.06387| 1.070843| 0.1539438|
_Figure: Benchmarking of colVars() and rowVars() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,integer,1000x100,benchmark.png)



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
Ncells 2721190 145.4    4703850 251.3  4703850 251.3
Vcells 3199065  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721169 145.4    4703850 251.3  4703850 251.3
Vcells 3199183  24.5    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.001924| 0.0028590| 0.0031909| 0.0031825| 0.0034925| 0.011354|
|2  |colVarColMeans            | 0.011102| 0.0123290| 0.0138479| 0.0134570| 0.0145115| 0.031364|
|4  |genefilter::rowVars(t(.)) | 0.034746| 0.0369215| 0.0407412| 0.0396385| 0.0419445| 0.103726|
|3  |apply+var                 | 0.176951| 0.1846050| 0.1905771| 0.1877185| 0.1920360| 0.316864|


|   |expr                      |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colVars                   |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |colVarColMeans            |  5.77027|  4.312347|  4.339834|  4.228437|  4.155047|  2.762374|
|4  |genefilter::rowVars(t(.)) | 18.05925| 12.914131| 12.768004| 12.455145| 12.009878|  9.135635|
|3  |apply+var                 | 91.97037| 64.569780| 59.725568| 58.984603| 54.985254| 27.907698|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.001847| 0.0021190| 0.0033626| 0.0029510| 0.0035150| 0.024877|
|2  |rowVarRowMeans      | 0.010471| 0.0117565| 0.0137064| 0.0127155| 0.0141480| 0.030041|
|4  |genefilter::rowVars | 0.029914| 0.0321285| 0.0368829| 0.0343790| 0.0366265| 0.105689|
|3  |apply+var           | 0.175521| 0.1837180| 0.1975096| 0.1881845| 0.1981655| 0.327713|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |rowVarRowMeans      |  5.669193|  5.548136|  4.076132|  4.308878|  4.025036|  1.207581|
|4  |genefilter::rowVars | 16.195994| 15.162105| 10.968607| 11.649949| 10.420057|  4.248462|
|3  |apply+var           | 95.030319| 86.700330| 58.737357| 63.769739| 56.377098| 13.173333|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x10,benchmark.png)
![](figures/rowVars,double,10x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|    lq|    mean| median|     uq|    max|
|:--|:-------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowVars | 1.847| 2.119| 3.36259| 2.9510| 3.5150| 24.877|
|1  |colVars | 1.924| 2.859| 3.19088| 3.1825| 3.4925| 11.354|


|   |expr    |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowVars | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colVars | 1.041689| 1.349221| 0.9489352| 1.078448| 0.9935989| 0.4564055|
_Figure: Benchmarking of colVars() and rowVars() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721284 145.4    4703850 251.3  4703850 251.3
Vcells 3200017  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721272 145.4    4703850 251.3  4703850 251.3
Vcells 3210050  24.5    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.033088| 0.0350640| 0.0386474| 0.0370490| 0.0408485| 0.068226|
|2  |colVarColMeans            | 0.030704| 0.0342030| 0.0681260| 0.0377605| 0.0457215| 2.685441|
|4  |genefilter::rowVars(t(.)) | 0.151986| 0.1642875| 0.2768320| 0.1802435| 0.2030735| 3.770609|
|3  |apply+var                 | 1.468137| 1.5213660| 1.6464308| 1.6139475| 1.7235350| 2.885510|


|   |expr                      |        min|         lq|      mean|    median|        uq|      max|
|:--|:-------------------------|----------:|----------:|---------:|---------:|---------:|--------:|
|1  |colVars                   |  1.0000000|  1.0000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |colVarColMeans            |  0.9279497|  0.9754449|  1.762759|  1.019204|  1.119295| 39.36096|
|4  |genefilter::rowVars(t(.)) |  4.5933873|  4.6853611|  7.163017|  4.865003|  4.971382| 55.26645|
|3  |apply+var                 | 44.3706782| 43.3882615| 42.601333| 43.562512| 42.193349| 42.29341|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.032903| 0.0349190| 0.0384155| 0.0367675| 0.0413645| 0.054176|
|2  |rowVarRowMeans      | 0.065887| 0.0701405| 0.1030011| 0.0739265| 0.0815140| 2.691106|
|4  |genefilter::rowVars | 0.136463| 0.1486155| 0.1877574| 0.1547295| 0.1699650| 2.898352|
|3  |apply+var           | 1.482065| 1.5645860| 1.6899857| 1.6188950| 1.7575465| 4.309291|


|   |expr                |       min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |rowVarRowMeans      |  2.002462|  2.008663|  2.681240|  2.010648|  1.970627| 49.67340|
|4  |genefilter::rowVars |  4.147433|  4.256007|  4.887544|  4.208323|  4.108958| 53.49882|
|3  |apply+var           | 45.043461| 44.806151| 43.992309| 44.030598| 42.489248| 79.54244|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x100,benchmark.png)
![](figures/rowVars,double,100x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|2  |rowVars | 32.903| 34.919| 38.41548| 36.7675| 41.3645| 54.176|
|1  |colVars | 33.088| 35.064| 38.64740| 37.0490| 40.8485| 68.226|


|   |expr    |      min|       lq|     mean|   median|        uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|-------:|
|2  |rowVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.00000|
|1  |colVars | 1.005623| 1.004153| 1.006037| 1.007656| 0.9875255| 1.25934|
_Figure: Benchmarking of colVars() and rowVars() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721387 145.4    4703850 251.3  4703850 251.3
Vcells 3201162  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721381 145.4    4703850 251.3  4703850 251.3
Vcells 3211205  24.5    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colVars                   | 0.039970| 0.0413910| 0.0431382| 0.0421985| 0.0438660| 0.058737|
|2  |colVarColMeans            | 0.041211| 0.0440375| 0.0482305| 0.0457495| 0.0480580| 0.118957|
|4  |genefilter::rowVars(t(.)) | 0.177381| 0.1811280| 0.2345076| 0.1881235| 0.1970195| 2.343449|
|3  |apply+var                 | 0.308004| 0.3165540| 0.3510668| 0.3212425| 0.3277345| 2.482181|


|   |expr                      |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colVars                   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |colVarColMeans            | 1.031048| 1.063939| 1.118047| 1.084150| 1.095564|  2.025248|
|4  |genefilter::rowVars(t(.)) | 4.437853| 4.376024| 5.436198| 4.458061| 4.491394| 39.897322|
|3  |apply+var                 | 7.705879| 7.647894| 8.138196| 7.612652| 7.471265| 42.259240|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowVars             | 0.041114| 0.0438780| 0.0459248| 0.0449505| 0.0464690| 0.067658|
|2  |rowVarRowMeans      | 0.074791| 0.0791620| 0.0829853| 0.0813535| 0.0848615| 0.102858|
|4  |genefilter::rowVars | 0.154314| 0.1643790| 0.1953320| 0.1681080| 0.1737990| 2.321099|
|3  |apply+var           | 0.296845| 0.3158065| 0.3686358| 0.3224020| 0.3291600| 2.488931|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |rowVarRowMeans      | 1.819113| 1.804139| 1.806983| 1.809846| 1.826196|  1.520264|
|4  |genefilter::rowVars | 3.753320| 3.746274| 4.253303| 3.739847| 3.740106| 34.306350|
|3  |apply+var           | 7.220047| 7.197377| 8.026946| 7.172378| 7.083432| 36.786943|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x10 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x10,benchmark.png)
![](figures/rowVars,double,1000x10,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colVars | 39.970| 41.391| 43.13816| 42.1985| 43.866| 58.737|
|2  |rowVars | 41.114| 43.878| 45.92479| 44.9505| 46.469| 67.658|


|   |expr    |      min|       lq|     mean|   median|      uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|-------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|2  |rowVars | 1.028622| 1.060086| 1.064598| 1.065216| 1.05934| 1.15188|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721504 145.4    4703850 251.3  4703850 251.3
Vcells 3201247  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721492 145.4    4703850 251.3  4703850 251.3
Vcells 3211280  24.6    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|         lq|       mean|     median|         uq|       max|
|:--|:-------------------------|---------:|----------:|----------:|----------:|----------:|---------:|
|1  |colVars                   |  0.025678|  0.0282885|  0.0329039|  0.0318530|  0.0374230|  0.053159|
|2  |colVarColMeans            |  0.032875|  0.0376115|  0.0483271|  0.0447545|  0.0564430|  0.107509|
|4  |genefilter::rowVars(t(.)) |  0.156613|  0.1790715|  0.2062368|  0.2012525|  0.2288105|  0.394842|
|3  |apply+var                 | 13.723994| 14.7751470| 15.9018370| 15.7758200| 16.4003580| 19.888247|


|   |expr                      |        min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |colVars                   |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |colVarColMeans            |   1.280279|   1.329569|   1.468734|   1.405032|   1.508244|   2.022404|
|4  |genefilter::rowVars(t(.)) |   6.099112|   6.330187|   6.267850|   6.318165|   6.114168|   7.427566|
|3  |apply+var                 | 534.465067| 522.302243| 483.280928| 495.269519| 438.242738| 374.127561|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|         uq|        max|
|:--|:-------------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowVars             |  0.026045|  0.0290350|  0.0331717|  0.0314120|  0.0363095|   0.060445|
|2  |rowVarRowMeans      |  0.071383|  0.0799855|  0.0886640|  0.0870540|  0.0974055|   0.119869|
|4  |genefilter::rowVars |  0.145674|  0.1579570|  0.1804505|  0.1790145|  0.1953695|   0.255509|
|3  |apply+var           | 13.795326| 14.6456170| 17.8758557| 15.5121325| 16.1976725| 225.661927|


|   |expr                |        min|         lq|       mean|     median|         uq|         max|
|:--|:-------------------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |rowVars             |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|    1.000000|
|2  |rowVarRowMeans      |   2.740756|   2.754796|   2.672881|   2.771361|   2.682645|    1.983109|
|4  |genefilter::rowVars |   5.593166|   5.440227|   5.439890|   5.698921|   5.380672|    4.227132|
|3  |apply+var           | 529.672720| 504.412502| 538.888580| 493.828234| 446.100125| 3733.343155|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+10x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,10x1000,benchmark.png)
![](figures/rowVars,double,10x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowVars | 26.045| 29.0350| 33.17171| 31.412| 36.3095| 60.445|
|1  |colVars | 25.678| 28.2885| 32.90392| 31.853| 37.4230| 53.159|


|   |expr    |      min|        lq|      mean|   median|       uq|       max|
|:--|:-------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |rowVars | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colVars | 0.985909| 0.9742897| 0.9919272| 1.014039| 1.030667| 0.8794607|
_Figure: Benchmarking of colVars() and rowVars() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721603 145.4    4703850 251.3  4703850 251.3
Vcells 3202609  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721597 145.4    4703850 251.3  4703850 251.3
Vcells 3302652  25.2    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |       min|        lq|       mean|    median|         uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|----------:|----------:|
|2  |colVarColMeans            |  0.239735|  0.283894|  0.4289918|  0.310518|  0.3402915|   3.584865|
|1  |colVars                   |  0.322473|  0.359191|  0.3888122|  0.389499|  0.4026785|   0.610167|
|4  |genefilter::rowVars(t(.)) |  1.323128|  1.548399|  2.3598568|  1.612616|  3.7939455|   5.592870|
|3  |apply+var                 | 15.101800| 16.213137| 20.1299179| 17.863961| 19.2185950| 242.659370|


|   |expr                      |       min|        lq|       mean|    median|        uq|        max|
|:--|:-------------------------|---------:|---------:|----------:|---------:|---------:|----------:|
|2  |colVarColMeans            |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000|  1.0000000|
|1  |colVars                   |  1.345123|  1.265229|  0.9063394|  1.254352|  1.183334|  0.1702064|
|4  |genefilter::rowVars(t(.)) |  5.519127|  5.454147|  5.5009364|  5.193311| 11.149104|  1.5601341|
|3  |apply+var                 | 62.993722| 57.109826| 46.9237782| 57.529551| 56.476859| 67.6899604|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |       min|         lq|       mean|     median|        uq|        max|
|:--|:-------------------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |rowVars             |  0.334359|  0.3812135|  0.4110277|  0.4072000|  0.428703|   0.633572|
|2  |rowVarRowMeans      |  0.593596|  0.6492040|  0.8236964|  0.6818485|  0.711298|   3.272771|
|4  |genefilter::rowVars |  1.207655|  1.2964115|  1.9335376|  1.3718270|  1.897677|   4.368813|
|3  |apply+var           | 15.300366| 16.0226255| 21.5913353| 17.1289405| 19.045821| 218.449263|


|   |expr                |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |rowVarRowMeans      |  1.775325|  1.702993|  2.003992|  1.674481|  1.659186|   5.165586|
|4  |genefilter::rowVars |  3.611851|  3.400749|  4.704154|  3.368927|  4.426554|   6.895527|
|3  |apply+var           | 45.760294| 42.030583| 52.530125| 42.065178| 44.426609| 344.789958|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+100x1000 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,100x1000,benchmark.png)
![](figures/rowVars,double,100x1000,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|  median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colVars | 322.473| 359.1910| 388.8122| 389.499| 402.6785| 610.167|
|2  |rowVars | 334.359| 381.2135| 411.0277| 407.200| 428.7030| 633.572|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.036859| 1.061311| 1.057137| 1.045446| 1.064628| 1.038358|
_Figure: Benchmarking of colVars() and rowVars() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721718 145.4    4703850 251.3  4703850 251.3
Vcells 3202692  24.5    5203696  39.8  5203696  39.8
> colStats <- microbenchmark(colVars = colVars(X, na.rm = FALSE), colVarColMeans = colVarColMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 2L, FUN = var, na.rm = FALSE), `genefilter::rowVars(t(.))` = genefilter_colVars(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2721706 145.4    4703850 251.3  4703850 251.3
Vcells 3302725  25.2    5203696  39.8  5203696  39.8
> rowStats <- microbenchmark(rowVars = rowVars(X, na.rm = FALSE), rowVarRowMeans = rowVarRowMeans(X, 
+     na.rm = FALSE), `apply+var` = apply(X, MARGIN = 1L, FUN = var, na.rm = FALSE), `genefilter::rowVars` = genefilter_rowVars(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                      |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|2  |colVarColMeans            | 0.311445| 0.3282435| 0.4160734| 0.3550085| 0.3744195|   2.542524|
|1  |colVars                   | 0.371758| 0.3798640| 0.3943291| 0.3890805| 0.3980770|   0.595988|
|4  |genefilter::rowVars(t(.)) | 1.532578| 1.6106885| 4.4578440| 1.6760205| 3.6149640| 213.983181|
|3  |apply+var                 | 2.936187| 2.9868485| 3.5429675| 3.0706880| 3.5574480|   5.639806|


|   |expr                      |      min|       lq|       mean|   median|       uq|       max|
|:--|:-------------------------|--------:|--------:|----------:|--------:|--------:|---------:|
|2  |colVarColMeans            | 1.000000| 1.000000|  1.0000000| 1.000000| 1.000000|  1.000000|
|1  |colVars                   | 1.193655| 1.157263|  0.9477394| 1.095975| 1.063184|  0.234408|
|4  |genefilter::rowVars(t(.)) | 4.920862| 4.906993| 10.7140816| 4.721071| 9.654850| 84.161715|
|3  |apply+var                 | 9.427626| 9.099490|  8.5152469| 8.649618| 9.501236|  2.218192|
_Table: Benchmarking of rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|        max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowVars             | 0.410352| 0.4209965| 0.4533205| 0.4355975| 0.4556215|   0.749843|
|2  |rowVarRowMeans      | 0.686800| 0.7008440| 2.8191868| 0.7119390| 0.7316510| 205.572351|
|4  |genefilter::rowVars | 1.362551| 1.4001480| 3.8484413| 1.4251855| 1.6988490| 201.442767|
|3  |apply+var           | 2.973087| 3.0570860| 3.6383870| 3.1410795| 3.9409480|   5.825208|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowVars             | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.00000|
|2  |rowVarRowMeans      | 1.673685| 1.664726| 6.218970| 1.634396| 1.605831| 274.15386|
|4  |genefilter::rowVars | 3.320444| 3.325795| 8.489449| 3.271794| 3.728641| 268.64659|
|3  |apply+var           | 7.245211| 7.261547| 8.026081| 7.210968| 8.649609|   7.76857|
_Figure: Benchmarking of colVars(), colVarColMeans(), apply+var() and genefilter::rowVars(t(.))() on double+1000x100 data  as well as rowVars(), rowVarRowMeans(), apply+var() and genefilter::rowVars() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colVars,double,1000x100,benchmark.png)
![](figures/rowVars,double,1000x100,benchmark.png)
_Table: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colVars | 371.758| 379.8640| 394.3291| 389.0805| 398.0770| 595.988|
|2  |rowVars | 410.352| 420.9965| 453.3205| 435.5975| 455.6215| 749.843|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colVars | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowVars | 1.103815| 1.108282| 1.149599| 1.119556| 1.144556| 1.258151|
_Figure: Benchmarking of colVars() and rowVars() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colVars_vs_rowVars,double,1000x100,benchmark.png)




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
 [1] genefilter_1.58.1    zoo_1.8-0            clisymbols_1.2.0     memuse_3.0-1         splines_3.4.2       
 [6] lattice_0.20-35      colorspace_1.3-2     stats4_3.4.2         base64enc_0.1-4      blob_1.1.0          
[11] XML_3.98-1.9         survival_2.41-3      rlang_0.1.2          DBI_0.7              BiocGenerics_0.22.1 
[16] bit64_0.9-7          multcomp_1.4-7       prompt_1.0.0         R.cache_0.12.0       plyr_1.8.4          
[21] munsell_0.4.3        gtable_0.2.0         mvtnorm_1.0-6        codetools_0.2-15     memoise_1.1.0       
[26] labeling_0.3         Biobase_2.36.2       IRanges_2.10.5       Cairo_1.5-9          parallel_3.4.2      
[31] AnnotationDbi_1.38.2 highr_0.6.1          TH.data_1.0-8        Rcpp_0.12.13         xtable_1.8-2        
[36] scales_0.5.0         S4Vectors_0.14.7     annotate_1.54.0      R.rsp_0.41.0-9000    bit_1.1-12          
[41] digest_0.6.12        grid_3.4.2           tools_3.4.2          bitops_1.0-6         sandwich_2.4-0      
[46] lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4         RSQLite_2.0          crayon_1.3.4        
[51] MASS_7.3-47          Matrix_1.2-11        compiler_3.4.2      
```
Total processing time was 43.56 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colVars')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:28:25 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



