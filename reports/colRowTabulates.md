





[matrixStats]: Benchmark report

---------------------------------------



# colTabulates() and rowTabulates() benchmarks

This report benchmark the performance of colTabulates() and rowTabulates() against alternative methods.

## Alternative methods

* ???


## Data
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
> data <- rmatrices(mode = "integer", range = c(-10, 10))
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805603 96.5    3205452 171.2  3205452 171.2
Vcells 3722055 28.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1804899 96.4    3205452 171.2  3205452 171.2
Vcells 3720654 28.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colTabulates | 0.116752| 0.1209425| 0.1298747| 0.1245605| 0.1293385| 0.519887|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates | 0.118245| 0.120088| 0.1290303| 0.1236445| 0.1267695| 0.515041|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x10,benchmark.png)
![](figures/rowTabulates,10x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowTabulates | 118.245| 120.0880| 129.0303| 123.6445| 126.7695| 515.041|
|1  |colTabulates | 116.752| 120.9425| 129.8747| 124.5605| 129.3385| 519.887|


|   |expr         |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowTabulates | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colTabulates | 0.9873737| 1.007116| 1.006544| 1.007408| 1.020265| 1.009409|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1803629 96.4    3205452 171.2  3205452 171.2
Vcells 3337532 25.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1803623 96.4    3205452 171.2  3205452 171.2
Vcells 3342575 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colTabulates | 0.474494| 0.514216| 0.5750406| 0.533155| 0.5517205| 4.533946|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowTabulates | 0.563542| 0.5872285| 0.6423235| 0.5967955| 0.614834| 4.058503|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x100,benchmark.png)
![](figures/rowTabulates,100x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 474.494| 514.2160| 575.0406| 533.1550| 551.7205| 4533.946|
|2  |rowTabulates | 563.542| 587.2285| 642.3235| 596.7955| 614.8340| 4058.503|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates | 1.187669| 1.141988| 1.117005| 1.119366| 1.114394| 0.895137|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805023 96.4    3205452 171.2  3205452 171.2
Vcells 3341218 25.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805017 96.4    3205452 171.2  3205452 171.2
Vcells 3346261 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colTabulates | 0.442863| 0.473003| 0.5341736| 0.4875545| 0.505012| 3.403151|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates | 0.501704| 0.5493815| 0.6147708| 0.5881695| 0.6101955| 3.457118|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x10,benchmark.png)
![](figures/rowTabulates,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 442.863| 473.0030| 534.1735| 487.5545| 505.0120| 3403.151|
|2  |rowTabulates | 501.704| 549.3815| 614.7708| 588.1695| 610.1955| 3457.118|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates | 1.132865| 1.161476| 1.150882| 1.206367| 1.208279| 1.015858|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805122 96.5    3205452 171.2  3205452 171.2
Vcells 3341738 25.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805125 96.5    3205452 171.2  3205452 171.2
Vcells 3346796 25.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|   median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |colTabulates | 0.612088| 0.6227515| 0.7503104| 0.641874| 0.660017| 3.863094|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|       uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowTabulates | 0.632005| 0.6409615| 0.7229873| 0.6478565| 0.666496| 3.863403|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x1000,benchmark.png)
![](figures/rowTabulates,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|      uq|      max|
|:--|:------------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colTabulates | 612.088| 622.7515| 750.3104| 641.8740| 660.017| 3863.094|
|2  |rowTabulates | 632.005| 640.9615| 722.9873| 647.8565| 666.496| 3863.403|


|   |expr         |      min|       lq|      mean|  median|       uq|     max|
|:--|:------------|--------:|--------:|---------:|-------:|--------:|-------:|
|1  |colTabulates | 1.000000| 1.000000| 1.0000000| 1.00000| 1.000000| 1.00000|
|2  |rowTabulates | 1.032539| 1.029241| 0.9635843| 1.00932| 1.009816| 1.00008|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805239 96.5    3205452 171.2  3205452 171.2
Vcells 3342124 25.5    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805233 96.5    3205452 171.2  3205452 171.2
Vcells 3392167 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.247786| 3.475523| 3.986283| 3.642686| 3.919026| 7.086424|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates | 3.633845| 3.805692| 4.348748| 3.923334| 4.256691| 7.350119|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x1000,benchmark.png)
![](figures/rowTabulates,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.247786| 3.475523| 3.986283| 3.642686| 3.919026| 7.086424|
|2  |rowTabulates | 3.633845| 3.805692| 4.348748| 3.923334| 4.256691| 7.350119|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates | 1.118868| 1.094998| 1.090928| 1.077044| 1.086161| 1.037211|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805347 96.5    3205452 171.2  3205452 171.2
Vcells 3342564 25.6    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1805341 96.5    3205452 171.2  3205452 171.2
Vcells 3392607 25.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 2.954549| 3.061931| 3.485048| 3.152732| 3.389047| 6.514153|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowTabulates | 3.770027| 3.854113| 4.35985| 3.956508| 4.377343| 7.293982|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x100,benchmark.png)
![](figures/rowTabulates,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 2.954549| 3.061931| 3.485048| 3.152732| 3.389047| 6.514153|
|2  |rowTabulates | 3.770027| 3.854113| 4.359850| 3.956508| 4.377343| 7.293982|


|   |expr         |      min|      lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates | 1.276008| 1.25872| 1.251016| 1.254946| 1.291615| 1.119713|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x100,benchmark.png)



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
 [1] Rcpp_0.12.13        compiler_3.4.2      plyr_1.8.4          highr_0.6.1         base64enc_0.1-4    
 [6] tools_3.4.2         digest_0.6.12       tibble_1.3.4        gtable_0.2.0        R.cache_0.12.0     
[11] lattice_0.20-35     rlang_0.1.2         Matrix_1.2-11       parallel_3.4.2      mvtnorm_1.0-6      
[16] R.rsp_0.41.0-9000   grid_3.4.2          prompt_1.0.0        Biobase_2.36.2      survival_2.41-3    
[21] multcomp_1.4-7      TH.data_1.0-8       BiocGenerics_0.22.1 scales_0.5.0        clisymbols_1.2.0   
[26] codetools_0.2-15    splines_3.4.2       MASS_7.3-47         mime_0.5.1          memuse_3.0-1       
[31] colorspace_1.3-2    labeling_0.3        sandwich_2.4-0      lazyeval_0.2.1      munsell_0.4.3      
[36] markdown_0.8.1      crayon_1.3.4        Cairo_1.5-9         zoo_1.8-0          
```
Total processing time was 9.01 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colTabulates')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:20:02 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



