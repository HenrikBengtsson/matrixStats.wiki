





[matrixStats]: Benchmark report

---------------------------------------



# colAnys() and rowAnys() benchmarks

This report benchmark the performance of colAnys() and rowAnys() against alternative methods.

## Alternative methods

* apply() + any()
* colSums() > 0 or rowSums() > 0


## Data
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
> data <- rmatrices(mode = "logical")
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 610594 32.7    1168576 62.5  1168576  62.5
Vcells 820965  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609724 32.6    1168576 62.5  1168576  62.5
Vcells 818898  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys     | 0.008208| 0.0090690| 0.0120606| 0.009882| 0.0102740| 0.206140|
|3  |colSums > 0 | 0.015540| 0.0167820| 0.0177762| 0.017436| 0.0180060| 0.055064|
|2  |apply+any   | 0.087022| 0.0894615| 0.0916286| 0.090435| 0.0917285| 0.154080|


|   |expr        |       min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys     |  1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |colSums > 0 |  1.893275| 1.850480| 1.473900| 1.764420| 1.752579| 0.2671194|
|2  |apply+any   | 10.602096| 9.864539| 7.597337| 9.151488| 8.928217| 0.7474532|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.008791| 0.009655| 0.0105664| 0.0104280| 0.0108615| 0.039264|
|3  |rowSums > 0 | 0.014404| 0.015599| 0.0166445| 0.0161830| 0.0166025| 0.045436|
|2  |apply+any   | 0.087036| 0.089011| 0.0912206| 0.0899235| 0.0915885| 0.152251|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 | 1.638494| 1.615640| 1.575231| 1.551880| 1.528564| 1.157192|
|2  |apply+any   | 9.900580| 9.219161| 8.633100| 8.623274| 8.432399| 3.877623|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x10,benchmark.png)
![](figures/rowAnys,10x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|     mean| median|      uq|     max|
|:-------|-----:|-----:|--------:|------:|-------:|-------:|
|colAnys | 8.208| 9.069| 12.06062|  9.882| 10.2740| 206.140|
|rowAnys | 8.791| 9.655| 10.56638| 10.428| 10.8615|  39.264|


|expr    |      min|       lq|      mean|   median|       uq|       max|
|:-------|--------:|--------:|---------:|--------:|--------:|---------:|
|colAnys | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|rowAnys | 1.071028| 1.064616| 0.8761059| 1.055252| 1.057183| 0.1904725|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609789 32.6    1168576 62.5  1168576  62.5
Vcells 820082  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609783 32.6    1168576 62.5  1168576  62.5
Vcells 825125  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.010646| 0.011967| 0.0131456| 0.0128855| 0.0134210| 0.049936|
|3  |colSums > 0 | 0.112903| 0.115132| 0.1174871| 0.1172060| 0.1192135| 0.134544|
|2  |apply+any   | 0.887763| 0.898928| 0.9085086| 0.9036710| 0.9122040| 1.036561|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colSums > 0 | 10.60520|  9.620791|  8.937395|  9.095961|  8.882609|  2.694329|
|2  |apply+any   | 83.38935| 75.117239| 69.111445| 70.130845| 67.968408| 20.757790|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.058655| 0.0607500| 0.0621512| 0.0617115| 0.0628420| 0.089887|
|3  |rowSums > 0 | 0.121065| 0.1224970| 0.1237856| 0.1232760| 0.1238615| 0.139921|
|2  |apply+any   | 0.891839| 0.9035435| 0.9117492| 0.9093680| 0.9158905| 1.059919|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  2.064018|  2.016411|  1.991685|  1.997618|  1.970999|  1.556632|
|2  |apply+any   | 15.204825| 14.873144| 14.669859| 14.735795| 14.574496| 11.791683|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x100,benchmark.png)
![](figures/rowAnys,100x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|     lq|     mean|  median|     uq|    max|
|:-------|------:|------:|--------:|-------:|------:|------:|
|colAnys | 10.646| 11.967| 13.14556| 12.8855| 13.421| 49.936|
|rowAnys | 58.655| 60.750| 62.15119| 61.7115| 62.842| 89.887|


|expr    |      min|      lq|     mean|  median|       uq|      max|
|:-------|--------:|-------:|--------:|-------:|--------:|--------:|
|colAnys | 1.000000| 1.00000| 1.000000| 1.00000| 1.000000| 1.000000|
|rowAnys | 5.509581| 5.07646| 4.727923| 4.78922| 4.682364| 1.800044|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609821 32.6    1168576 62.5  1168576  62.5
Vcells 820310  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609815 32.6    1168576 62.5  1168576  62.5
Vcells 825353  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.007864| 0.0088885| 0.0101290| 0.0097590| 0.0106975| 0.038813|
|3  |colSums > 0 | 0.109446| 0.1118260| 0.1163172| 0.1159315| 0.1197210| 0.139366|
|2  |apply+any   | 0.531568| 0.5370945| 0.5431753| 0.5398720| 0.5433965| 0.679800|


|   |expr        |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colAnys     |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|3  |colSums > 0 | 13.91734| 12.58098| 11.48355| 11.87944| 11.19149|  3.590704|
|2  |apply+any   | 67.59512| 60.42577| 53.62565| 55.32042| 50.79659| 17.514750|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowAnys     | 0.065329| 0.0666380| 0.0692869| 0.0678795| 0.069798| 0.103910|
|3  |rowSums > 0 | 0.119654| 0.1211655| 0.1235471| 0.1221015| 0.122901| 0.147685|
|2  |apply+any   | 0.545011| 0.5617175| 0.5700558| 0.5662290| 0.573261| 0.691141|


|   |expr        |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowAnys     | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |rowSums > 0 | 1.831560| 1.818264| 1.783124| 1.798798| 1.760810| 1.421278|
|2  |apply+any   | 8.342558| 8.429387| 8.227469| 8.341679| 8.213144| 6.651343|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x10 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x10,benchmark.png)
![](figures/rowAnys,1000x10,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|     max|
|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|colAnys |  7.864|  8.8885| 10.12902|  9.7590| 10.6975|  38.813|
|rowAnys | 65.329| 66.6380| 69.28690| 67.8795| 69.7980| 103.910|


|expr    |     min|       lq|     mean|   median|       uq|      max|
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|colAnys | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowAnys | 8.30735| 7.497103| 6.840435| 6.955579| 6.524702| 2.677196|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609860 32.6    1168576 62.5  1168576  62.5
Vcells 820930  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609854 32.6    1168576 62.5  1168576  62.5
Vcells 825973  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colAnys     | 0.039006| 0.0411150| 0.0440303| 0.0424855| 0.0455625| 0.070887|
|3  |colSums > 0 | 0.131860| 0.1337025| 0.1367339| 0.1353715| 0.1378785| 0.155815|
|2  |apply+any   | 4.068318| 4.1340610| 4.3218052| 4.2165515| 4.3184480| 7.357807|


|   |expr        |        min|         lq|      mean|    median|       uq|        max|
|:--|:-----------|----------:|----------:|---------:|---------:|--------:|----------:|
|1  |colAnys     |   1.000000|   1.000000|  1.000000|  1.000000|  1.00000|   1.000000|
|3  |colSums > 0 |   3.380506|   3.251915|  3.105452|  3.186299|  3.02614|   2.198076|
|2  |apply+any   | 104.299800| 100.548729| 98.155318| 99.246837| 94.78075| 103.796281|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowAnys     | 0.092508| 0.0946965| 0.0978185| 0.0960280| 0.0981950| 0.137121|
|3  |rowSums > 0 | 0.141432| 0.1428935| 0.1451014| 0.1438815| 0.1462375| 0.172133|
|2  |apply+any   | 4.040057| 4.1275185| 4.3054893| 4.1923300| 4.3044870| 7.447980|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |rowSums > 0 |  1.528862|  1.508963|  1.483375|  1.498329|  1.489256|  1.255337|
|2  |apply+any   | 43.672515| 43.586812| 44.015100| 43.657371| 43.836112| 54.316844|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 10x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,10x1000,benchmark.png)
![](figures/rowAnys,10x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|     max|
|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|colAnys | 39.006| 41.1150| 44.03027| 42.4855| 45.5625|  70.887|
|rowAnys | 92.508| 94.6965| 97.81846| 96.0280| 98.1950| 137.121|


|expr    |      min|       lq|     mean|   median|       uq|     max|
|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|colAnys | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowAnys | 2.371635| 2.303211| 2.221618| 2.260254| 2.155171| 1.93436|
_Figure: Benchmarking of colAnys() and rowAnys() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609894 32.6    1168576 62.5  1168576  62.5
Vcells 821323  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609888 32.6    1168576 62.5  1168576  62.5
Vcells 871366  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|---------:|
|1  |colAnys     | 0.039851| 0.0416155| 0.0476044| 0.043174| 0.0507645|  0.086145|
|3  |colSums > 0 | 0.998985| 1.0116925| 1.0195948| 1.016805| 1.0271710|  1.053715|
|2  |apply+any   | 8.411276| 8.5289245| 9.0729662| 8.564016| 8.6145920| 14.420546|


|   |expr        |      min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |   1.0000|   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|
|3  |colSums > 0 |  25.0680|  24.31047|  21.41808|  23.55132|  20.23404|  12.23188|
|2  |apply+any   | 211.0681| 204.94586| 190.59096| 198.36051| 169.69717| 167.39853|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|       mean|   median|       uq|        max|
|:--|:-----------|--------:|---------:|----------:|--------:|--------:|----------:|
|1  |rowAnys     | 0.521678| 0.5349515|  0.5524578| 0.548217| 0.566695|   0.625422|
|3  |rowSums > 0 | 1.076895| 1.0798260|  1.0909369| 1.087271| 1.095307|   1.286463|
|2  |apply+any   | 8.533464| 8.6245940| 10.2099466| 8.676155| 8.749274| 114.973244|


|   |expr        |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |rowSums > 0 |  2.064291|  2.018549|  1.974697|  1.983287|  1.932798|   2.056952|
|2  |apply+any   | 16.357723| 16.122198| 18.480954| 15.826133| 15.439123| 183.833066|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 100x1000 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,100x1000,benchmark.png)
![](figures/rowAnys,100x1000,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|      mean|  median|       uq|     max|
|:-------|-------:|--------:|---------:|-------:|--------:|-------:|
|colAnys |  39.851|  41.6155|  47.60439|  43.174|  50.7645|  86.145|
|rowAnys | 521.678| 534.9515| 552.45776| 548.217| 566.6950| 625.422|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|rowAnys | 13.09071| 12.85462| 11.60519| 12.69785| 11.16321| 7.260108|
_Figure: Benchmarking of colAnys() and rowAnys() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609930 32.6    1168576 62.5  1168576  62.5
Vcells 821859  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colAnys = colAnys(X), `apply+any` = apply(X, 
+     MARGIN = 2, FUN = any), `colSums > 0` = (colSums(X) > 0), 
+     unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 609924 32.6    1168576 62.5  1168576  62.5
Vcells 871902  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowAnys = rowAnys(X), `apply+any` = apply(X, 
+     MARGIN = 1, FUN = any), `rowSums > 0` = (rowSums(X) > 0), 
+     unit = "ms")
```

_Table: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colAnys     | 0.011281| 0.0128980| 0.0177683| 0.015574| 0.0191975| 0.044873|
|3  |colSums > 0 | 0.963761| 0.9742825| 1.0047728| 0.996334| 1.0276500| 1.125532|
|2  |apply+any   | 4.893679| 4.9315610| 5.2398953| 4.945896| 4.9852920| 8.665429|


|   |expr        |       min|        lq|      mean|    median|        uq|       max|
|:--|:-----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colAnys     |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|
|3  |colSums > 0 |  85.43223|  75.53749|  56.54874|  63.97419|  53.53041|  25.08261|
|2  |apply+any   | 433.79833| 382.35083| 294.90199| 317.57391| 259.68444| 193.11009|
_Table: Benchmarking of rowAnys(), apply+any() and rowSums > 0() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowAnys     | 0.475031| 0.490464| 0.5001486| 0.498712| 0.5065605| 0.536498|
|3  |rowSums > 0 | 1.067013| 1.069440| 1.0745742| 1.072851| 1.0777070| 1.113528|
|2  |apply+any   | 4.964915| 5.008239| 5.3207266| 5.024013| 5.0461920| 8.677256|


|   |expr        |       min|        lq|     mean|    median|       uq|       max|
|:--|:-----------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |rowAnys     |  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|  1.000000|
|3  |rowSums > 0 |  2.246197|  2.180465|  2.14851|  2.151244| 2.127499|  2.075549|
|2  |apply+any   | 10.451771| 10.211225| 10.63829| 10.073977| 9.961677| 16.173883|
_Figure: Benchmarking of colAnys(), apply+any() and colSums > 0() on 1000x100 data  as well as rowAnys(), apply+any() and rowSums > 0() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colAnys,1000x100,benchmark.png)
![](figures/rowAnys,1000x100,benchmark.png)
_Table: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|      lq|      mean|  median|       uq|     max|
|:-------|-------:|-------:|---------:|-------:|--------:|-------:|
|colAnys |  11.281|  12.898|  17.76826|  15.574|  19.1975|  44.873|
|rowAnys | 475.031| 490.464| 500.14855| 498.712| 506.5605| 536.498|


|expr    |      min|       lq|     mean|   median|      uq|      max|
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|colAnys |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|rowAnys | 42.10894| 38.02636| 28.14843| 32.02209| 26.3868| 11.95592|
_Figure: Benchmarking of colAnys() and rowAnys() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colAnys_vs_rowAnys,1000x100,benchmark.png)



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
Total processing time was 14.8 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colAnys')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:29:55 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



