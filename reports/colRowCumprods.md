





[matrixStats]: Benchmark report

---------------------------------------



# colCumprods() and rowCumprods() benchmarks

This report benchmark the performance of colCumprods() and rowCumprods() against alternative methods.

## Alternative methods

* apply() + cumprod()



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 integer matrix

```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 613376 32.8    1168576 62.5  1168576  62.5
Vcells 825299  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611867 32.7    1168576 62.5  1168576  62.5
Vcells 821148  6.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCumprods   | 0.007664| 0.0083615| 0.0110814| 0.0093250| 0.0098370| 0.141851|
|apply+cumprod | 0.115756| 0.1179010| 0.1239593| 0.1195515| 0.1213385| 0.250885|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumprod | 15.10386| 14.10046| 11.18629| 12.82054| 12.33491| 1.768652|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max|
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|rowCumprods   | 0.008298| 0.008975| 0.0112148| 0.0098720| 0.010390| 0.140091|
|apply+cumprod | 0.115230| 0.117570| 0.1216308| 0.1191225| 0.120992| 0.221520|


|expr          |      min|       lq|    mean|  median|       uq|      max|
|:-------------|--------:|--------:|-------:|-------:|--------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.0000|  1.0000|  1.00000| 1.000000|
|apply+cumprod | 13.88648| 13.09972| 10.8456| 12.0667| 11.64504| 1.581258|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x10,benchmark.png)
![](figures/rowCumprods,integer,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|     lq|     mean| median|     uq|     max|
|:-----------|-----:|------:|--------:|------:|------:|-------:|
|colCumprods | 7.664| 8.3615| 11.08136|  9.325|  9.837| 141.851|
|rowCumprods | 8.298| 8.9750| 11.21476|  9.872| 10.390| 140.091|


|expr        |      min|       lq|     mean|  median|       uq|       max|
|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|rowCumprods | 1.082724| 1.073372| 1.012038| 1.05866| 1.056216| 0.9875926|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611962 32.7    1168576 62.5  1168576  62.5
Vcells 822231  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611956 32.7    1168576 62.5  1168576  62.5
Vcells 827274  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max|
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|
|colCumprods   | 0.128168| 0.134342| 0.1382472| 0.137504| 0.140640| 0.171782|
|apply+cumprod | 1.467693| 1.483252| 1.6593352| 1.493065| 1.506085| 7.009634|


|expr          |      min|       lq|     mean|   median|       uq|     max|
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|
|apply+cumprod | 11.45132| 11.04087| 12.00267| 10.85834| 10.70879| 40.8054|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max|
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|rowCumprods   | 0.205128| 0.207500| 0.2668637| 0.2101425| 0.213891| 5.583584|
|apply+cumprod | 1.466098| 1.493607| 1.6147180| 1.5008810| 1.510378| 7.082164|


|expr          |      min|       lq|     mean|   median|       uq|     max|
|:-------------|--------:|--------:|--------:|--------:|--------:|-------:|
|rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|apply+cumprod | 7.147235| 7.198106| 6.050721| 7.142206| 7.061438| 1.26839|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x100,benchmark.png)
![](figures/rowCumprods,integer,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|      lq|     mean|   median|      uq|      max|
|:-----------|-------:|-------:|--------:|--------:|-------:|--------:|
|colCumprods | 128.168| 134.342| 138.2472| 137.5040| 140.640|  171.782|
|rowCumprods | 205.128| 207.500| 266.8637| 210.1425| 213.891| 5583.584|


|expr        |      min|       lq|     mean|   median|      uq|      max|
|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|  1.00000|
|rowCumprods | 1.600462| 1.544565| 1.930338| 1.528265| 1.52084| 32.50389|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611996 32.7    1168576 62.5  1168576  62.5
Vcells 822465  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 611990 32.7    1168576 62.5  1168576  62.5
Vcells 827508  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max|
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|colCumprods   | 0.126410| 0.131142| 0.1712193| 0.1356235| 0.139462| 3.644843|
|apply+cumprod | 1.093739| 1.115069| 1.1933279| 1.1223525| 1.128543| 4.599745|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|apply+cumprod | 8.652314| 8.502764| 6.969586| 8.275502| 8.092122| 1.261987|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max|
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|rowCumprods   | 0.205813| 0.2093835| 0.2129955| 0.210571| 0.2140745| 0.251905|
|apply+cumprod | 1.118414| 1.1406630| 1.2552018| 1.150432| 1.1580925| 4.664763|


|expr          |      min|       lq|    mean|   median|       uq|      max|
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowCumprods   | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|  1.00000|
|apply+cumprod | 5.434127| 5.447722| 5.89309| 5.463392| 5.409764| 18.51795|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x10,benchmark.png)
![](figures/rowCumprods,integer,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|       uq|      max|
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 126.410| 131.1420| 171.2193| 135.6235| 139.4620| 3644.843|
|rowCumprods | 205.813| 209.3835| 212.9955| 210.5710| 214.0745|  251.905|


|expr        |      min|       lq|     mean|   median|       uq|       max|
|:-----------|--------:|--------:|--------:|--------:|--------:|---------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowCumprods | 1.628139| 1.596617| 1.243992| 1.552614| 1.535002| 0.0691127|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612033 32.7    1168576 62.5  1168576  62.5
Vcells 823047  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612027 32.7    1168576 62.5  1168576  62.5
Vcells 828090  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|       uq|      max|
|:-------------|--------:|---------:|---------:|---------:|--------:|--------:|
|colCumprods   | 0.140865| 0.1467785| 0.1514935| 0.1494025| 0.153867| 0.176690|
|apply+cumprod | 4.432575| 4.4881400| 4.7016766| 4.5143555| 4.690116| 8.071621|


|expr          |      min|       lq|    mean|   median|       uq|      max|
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 31.46683| 30.57764| 31.0355| 30.21606| 30.48162| 45.68239|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|        uq|      max|
|:-------------|--------:|--------:|---------:|--------:|---------:|--------:|
|rowCumprods   | 0.193779| 0.199060| 0.2047852| 0.202249| 0.2090865| 0.228791|
|apply+cumprod | 4.416466| 4.505532| 4.7105630| 4.538837| 4.6805650| 7.965629|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 22.79125| 22.63404| 23.00246| 22.44182| 22.38578| 34.81618|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,10x1000,benchmark.png)
![](figures/rowCumprods,integer,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|       uq|     max|
|:-----------|-------:|--------:|--------:|--------:|--------:|-------:|
|colCumprods | 140.865| 146.7785| 151.4935| 149.4025| 153.8670| 176.690|
|rowCumprods | 193.779| 199.0600| 204.7852| 202.2490| 209.0865| 228.791|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumprods | 1.375636| 1.356193| 1.351775| 1.353719| 1.358878| 1.294872|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612071 32.7    1168576 62.5  1168576  62.5
Vcells 823437  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612065 32.7    1168576 62.5  1168576  62.5
Vcells 873480  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|       lq|      mean|    median|        uq|        max|
|:-------------|---------:|--------:|---------:|---------:|---------:|----------:|
|colCumprods   |  1.231319|  1.26633|  1.567224|  1.301848|  1.324021|   5.991637|
|apply+cumprod | 14.229417| 14.35176| 17.465683| 14.457892| 18.982961| 121.626214|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 11.55624| 11.33335| 11.14435| 11.10567| 14.33735| 20.29933|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|     mean|    median|        uq|        max|
|:-------------|---------:|---------:|--------:|---------:|---------:|----------:|
|rowCumprods   |  2.002533|  2.082457|  2.19562|  2.114307|  2.149397|   6.157063|
|apply+cumprod | 14.181015| 14.528146| 19.02321| 15.202117| 19.310973| 123.081899|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumprod | 7.081539| 6.976443| 8.664163| 7.190116| 8.984368| 19.99036|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,100x1000,benchmark.png)
![](figures/rowCumprods,integer,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 1.231319| 1.266330| 1.567224| 1.301848| 1.324021| 5.991637|
|rowCumprods | 2.002533| 2.082457| 2.195620| 2.114307| 2.149397| 6.157063|


|expr        |      min|       lq|     mean|   median|       uq|     max|
|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowCumprods | 1.626332| 1.644483| 1.400962| 1.624082| 1.623385| 1.02761|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612104 32.7    1168576 62.5  1168576  62.5
Vcells 823897  6.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612098 32.7    1168576 62.5  1168576  62.5
Vcells 873940  6.7    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|      mean|    median|        uq|        max|
|:-------------|---------:|---------:|---------:|---------:|---------:|----------:|
|colCumprods   |  1.215183|  1.269092|  1.351615|  1.286486|  1.304906|   4.616621|
|apply+cumprod | 10.368409| 10.603089| 13.124071| 10.681897| 13.887016| 115.641124|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|
|apply+cumprod | 8.532385| 8.354859| 9.709917| 8.303158| 10.64215| 25.04887|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|      mean|    median|        uq|        max|
|:-------------|---------:|---------:|---------:|---------:|---------:|----------:|
|rowCumprods   |  2.026237|  2.064757|  2.314517|  2.080602|  2.103592|   5.533402|
|apply+cumprod | 10.409684| 10.659344| 13.108558| 10.877682| 13.949027| 115.717261|


|expr          |      min|       lq|     mean|  median|       uq|     max|
|:-------------|--------:|--------:|--------:|-------:|--------:|-------:|
|rowCumprods   | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.0000|
|apply+cumprod | 5.137446| 5.162517| 5.663626| 5.22814| 6.631051| 20.9125|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on integer+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,integer,1000x100,benchmark.png)
![](figures/rowCumprods,integer,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 1.215183| 1.269092| 1.351615| 1.286486| 1.304906| 4.616621|
|rowCumprods | 2.026237| 2.064757| 2.314517| 2.080602| 2.103592| 5.533402|


|expr        |      min|       lq|     mean|   median|       uq|      max|
|:-----------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowCumprods | 1.667434| 1.626955| 1.712408| 1.617276| 1.612063| 1.198583|
_Figure: Benchmarking of colCumprods() and rowCumprods() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,integer,1000x100,benchmark.png)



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
> data <- rmatrices(mode = mode, range = c(-1, 1))
```

### Results

#### 10x10 double matrix

```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612149 32.7    1168576 62.5  1168576  62.5
Vcells 939514  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612134 32.7    1168576 62.5  1168576  62.5
Vcells 939642  7.2    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCumprods   | 0.007173| 0.0077515| 0.0086980| 0.0085110| 0.0091035| 0.036890|
|apply+cumprod | 0.111331| 0.1145645| 0.1178802| 0.1157675| 0.1170225| 0.222943|


|expr          |      min|       lq|     mean|  median|       uq|      max|
|:-------------|--------:|--------:|--------:|-------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.0000|  1.00000| 1.000000|
|apply+cumprod | 15.52084| 14.77966| 13.55263| 13.6021| 12.85467| 6.043454|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCumprods   | 0.007118| 0.0076735| 0.0087105| 0.0085470| 0.0089730| 0.034781|
|apply+cumprod | 0.112303| 0.1142560| 0.1175176| 0.1156585| 0.1172095| 0.228855|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000| 1.000000|
|apply+cumprod | 15.77733| 14.88969| 13.49153| 13.53206| 13.06247| 6.579886|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x10,benchmark.png)
![](figures/rowCumprods,double,10x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |   min|     lq|    mean| median|     uq|    max|
|:-----------|-----:|------:|-------:|------:|------:|------:|
|colCumprods | 7.173| 7.7515| 8.69796|  8.511| 9.1035| 36.890|
|rowCumprods | 7.118| 7.6735| 8.71047|  8.547| 8.9730| 34.781|


|expr        |       min|        lq|     mean|  median|        uq|     max|
|:-----------|---------:|---------:|--------:|-------:|---------:|-------:|
|colCumprods | 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000| 1.00000|
|rowCumprods | 0.9923324| 0.9899374| 1.001438| 1.00423| 0.9856649| 0.94283|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612178 32.7    1168576 62.5  1168576  62.5
Vcells 940207  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612172 32.7    1168576 62.5  1168576  62.5
Vcells 950250  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|   median|       uq|      max|
|:-------------|--------:|--------:|---------:|--------:|--------:|--------:|
|colCumprods   | 0.089700| 0.091202| 0.0941625| 0.092438| 0.093780| 0.129759|
|apply+cumprod | 1.248913| 1.271934| 1.4289661| 1.279978| 1.289921| 6.107765|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 13.92322| 13.94634| 15.17553| 13.84688| 13.75475| 47.07007|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCumprods   | 0.073656| 0.0790895| 0.0955251| 0.1029325| 0.1074955| 0.114746|
|apply+cumprod | 1.253829| 1.2786340| 1.4348680| 1.2875065| 1.2967305| 6.120179|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 17.02277| 16.16692| 15.02085| 12.50826| 12.06311| 53.33675|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x100,benchmark.png)
![](figures/rowCumprods,double,100x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |    min|      lq|     mean|   median|       uq|     max|
|:-----------|------:|-------:|--------:|--------:|--------:|-------:|
|colCumprods | 89.700| 91.2020| 94.16253|  92.4380|  93.7800| 129.759|
|rowCumprods | 73.656| 79.0895| 95.52508| 102.9325| 107.4955| 114.746|


|expr        |       min|        lq|    mean|  median|       uq|       max|
|:-----------|---------:|---------:|-------:|-------:|--------:|---------:|
|colCumprods | 1.0000000| 1.0000000| 1.00000| 1.00000| 1.000000| 1.0000000|
|rowCumprods | 0.8211371| 0.8671904| 1.01447| 1.11353| 1.146252| 0.8843009|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612212 32.7    1168576 62.5  1168576  62.5
Vcells 940998  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612206 32.7    1168576 62.5  1168576  62.5
Vcells 951041  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|colCumprods   | 0.156003| 0.1578455| 0.1613808| 0.1589655| 0.1611970| 0.196015|
|apply+cumprod | 0.904915| 0.9145710| 1.0285938| 0.9210155| 0.9274245| 4.360735|


|expr          |      min|      lq|     mean|   median|       uq|      max|
|:-------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colCumprods   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumprod | 5.800626| 5.79409| 6.373705| 5.793807| 5.753361| 22.24695|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|    median|        uq|      max|
|:-------------|--------:|---------:|---------:|---------:|---------:|--------:|
|rowCumprods   | 0.139848| 0.1438045| 0.1965874| 0.1658755| 0.1804715| 3.508821|
|apply+cumprod | 0.908982| 0.9180215| 0.9979773| 0.9235275| 0.9294680| 4.347731|


|expr          |      min|       lq|     mean|   median|      uq|      max|
|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|apply+cumprod | 6.499785| 6.383816| 5.076506| 5.567594| 5.15022| 1.239086|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x10 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x10,benchmark.png)
![](figures/rowCumprods,double,1000x10,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|       lq|     mean|   median|       uq|      max|
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods | 156.003| 157.8455| 161.3808| 158.9655| 161.1970|  196.015|
|rowCumprods | 139.848| 143.8045| 196.5874| 165.8755| 180.4715| 3508.821|


|expr        |       min|        lq|     mean|   median|       uq|      max|
|:-----------|---------:|---------:|--------:|--------:|--------:|--------:|
|colCumprods | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.00000|
|rowCumprods | 0.8964443| 0.9110459| 1.218159| 1.043469| 1.119571| 17.90078|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612240 32.7    1168576 62.5  1168576  62.5
Vcells 941008  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612243 32.7    1168576 62.5  1168576  62.5
Vcells 951066  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|        lq|      mean|   median|        uq|      max|
|:-------------|--------:|---------:|---------:|--------:|---------:|--------:|
|colCumprods   | 0.083631| 0.0871835| 0.0928333| 0.089980| 0.0940575| 0.126911|
|apply+cumprod | 4.110457| 4.1743870| 4.3702781| 4.229576| 4.3266100| 7.480853|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 49.14992| 47.88047| 47.07661| 47.00573| 45.99963| 58.94566|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|       uq|      max|
|:-------------|--------:|--------:|---------:|---------:|--------:|--------:|
|rowCumprods   | 0.070774| 0.075056| 0.0880382| 0.0839655| 0.102409| 0.116750|
|apply+cumprod | 4.123232| 4.189849| 4.3921477| 4.2299795| 4.360248| 7.571887|


|expr          |      min|       lq|     mean|   median|      uq|      max|
|:-------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.00000|  1.00000|  1.0000|  1.00000|
|apply+cumprod | 58.25913| 55.82297| 49.88909| 50.37759| 42.5768| 64.85556|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+10x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,10x1000,benchmark.png)
![](figures/rowCumprods,double,10x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr        |    min|      lq|     mean|  median|       uq|     max|
|:--|:-----------|------:|-------:|--------:|-------:|--------:|-------:|
|2  |rowCumprods | 70.774| 75.0560| 88.03824| 83.9655| 102.4090| 116.750|
|1  |colCumprods | 83.631| 87.1835| 92.83332| 89.9800|  94.0575| 126.911|


|   |expr        |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowCumprods | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colCumprods | 1.181663| 1.161579| 1.054466| 1.071631| 0.9184496| 1.087032|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612287 32.7    1168576 62.5  1168576  62.5
Vcells 941972  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612281 32.7    1168576 62.5  1168576  62.5
Vcells 1042015  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|         lq|      mean|    median|        uq|        max|
|:-------------|---------:|----------:|---------:|---------:|---------:|----------:|
|colCumprods   |  0.845783|  0.9034635|  1.291082|  0.967167|  1.050017|   5.892903|
|apply+cumprod | 12.167431| 12.3219695| 15.372658| 12.577742| 16.407272| 119.616421|


|expr          |    min|       lq|    mean|   median|       uq|      max|
|:-------------|------:|--------:|-------:|--------:|--------:|--------:|
|colCumprods   |  1.000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 14.386| 13.63859| 11.9068| 13.00473| 15.62572| 20.29839|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |       min|        lq|     mean|    median|        uq|        max|
|:-------------|---------:|---------:|--------:|---------:|---------:|----------:|
|rowCumprods   |  0.909235|  1.020335|  1.44745|  1.040914|  1.118771|   5.424182|
|apply+cumprod | 12.840860| 13.094603| 17.65614| 16.574363| 17.791518| 121.016373|


|expr          |      min|       lq|    mean|   median|       uq|      max|
|:-------------|--------:|--------:|-------:|--------:|--------:|--------:|
|rowCumprods   |  1.00000|  1.00000|  1.0000|  1.00000|  1.00000|  1.00000|
|apply+cumprod | 14.12271| 12.83363| 12.1981| 15.92289| 15.90273| 22.31053|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+100x1000 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,100x1000,benchmark.png)
![](figures/rowCumprods,double,100x1000,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |     min|        lq|     mean|   median|       uq|      max|
|:-----------|-------:|---------:|--------:|--------:|--------:|--------:|
|colCumprods | 845.783|  903.4635| 1291.082|  967.167| 1050.017| 5892.903|
|rowCumprods | 909.235| 1020.3350| 1447.450| 1040.914| 1118.771| 5424.182|


|expr        |      min|       lq|     mean|  median|       uq|       max|
|:-----------|--------:|--------:|--------:|-------:|--------:|---------:|
|colCumprods | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|rowCumprods | 1.075022| 1.129359| 1.121114| 1.07625| 1.065479| 0.9204601|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 612320 32.8    1168576 62.5  1168576  62.5
Vcells 941993  7.2    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colCumprods = colCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 2, FUN = cumprod), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  612314 32.8    1168576 62.5  1168576  62.5
Vcells 1042036  8.0    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowCumprods = rowCumprods(X), 
+     `apply+cumprod` = apply(X, MARGIN = 1, FUN = cumprod), unit = "ms")
```

_Table: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|     mean|   median|        uq|      max|
|:-------------|--------:|--------:|--------:|--------:|---------:|--------:|
|colCumprods   | 1.548258| 1.573014|  2.89781| 1.610757|  1.658924| 107.3261|
|apply+cumprod | 8.589062| 8.646378| 11.27474| 9.729548| 11.905317| 113.9760|


|expr          |      min|       lq|     mean|   median|      uq|     max|
|:-------------|--------:|--------:|--------:|--------:|-------:|-------:|
|colCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.00000|
|apply+cumprod | 5.547565| 5.496697| 3.890779| 6.040357| 7.17653| 1.06196|
_Table: Benchmarking of rowCumprods() and apply+cumprod() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr          |      min|       lq|      mean|    median|        uq|        max|
|:-------------|--------:|--------:|---------:|---------:|---------:|----------:|
|rowCumprods   | 1.601456| 1.719166|  2.014279|  1.752587|  1.832564|   5.047112|
|apply+cumprod | 9.086166| 9.189775| 13.076028| 12.111726| 12.479394| 114.896196|


|expr          |      min|       lq|     mean|   median|       uq|      max|
|:-------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowCumprods   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|apply+cumprod | 5.673691| 5.345484| 6.491667| 6.910768| 6.809798| 22.76474|
_Figure: Benchmarking of colCumprods() and apply+cumprod() on double+1000x100 data  as well as rowCumprods() and apply+cumprod() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colCumprods,double,1000x100,benchmark.png)
![](figures/rowCumprods,double,1000x100,benchmark.png)
_Table: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|     mean|   median|       uq|        max|
|:-----------|--------:|--------:|--------:|--------:|--------:|----------:|
|colCumprods | 1.548258| 1.573014| 2.897810| 1.610757| 1.658924| 107.326124|
|rowCumprods | 1.601456| 1.719166| 2.014279| 1.752587| 1.832564|   5.047112|


|expr        |     min|       lq|      mean|   median|       uq|       max|
|:-----------|-------:|--------:|---------:|--------:|--------:|---------:|
|colCumprods | 1.00000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|rowCumprods | 1.03436| 1.092912| 0.6951039| 1.088052| 1.104671| 0.0470259|
_Figure: Benchmarking of colCumprods() and rowCumprods() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colCumprods_vs_rowCumprods,double,1000x100,benchmark.png)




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
Total processing time was 36.47 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:32:12 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



