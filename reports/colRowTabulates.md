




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3237483 173.0    4823098 257.6  4823098 257.6
Vcells 6478058  49.5   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3235396 172.8    4823098 257.6  4823098 257.6
Vcells 6471695  49.4   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|  median|        uq|   max|
|:--|:------------|--------:|---------:|---------:|-------:|---------:|-----:|
|1  |colTabulates | 0.120169| 0.1231865| 0.1286256| 0.12508| 0.1293305| 0.325|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|      lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|-------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates | 0.119667| 0.12348| 0.1474552| 0.1244195| 0.1293865| 0.464835|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x10,benchmark.png)
![](figures/rowTabulates,10x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowTabulates | 119.667| 123.4800| 147.4552| 124.4195| 129.3865| 464.835|
|1  |colTabulates | 120.169| 123.1865| 128.6256| 125.0800| 129.3305| 325.000|


|   |expr         |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |rowTabulates | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colTabulates | 1.004195| 0.9976231| 0.8723026| 1.005309| 0.9995672| 0.6991728|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3233967 172.8    4823098 257.6  4823098 257.6
Vcells 6277290  47.9   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3233961 172.8    4823098 257.6  4823098 257.6
Vcells 6282333  48.0   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |colTabulates | 0.524244| 0.553974| 0.5991097| 0.571028| 0.6079745| 0.945711|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |rowTabulates | 0.645678| 0.673704| 0.7343375| 0.700918| 0.7478535| 1.105555|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x100,benchmark.png)
![](figures/rowTabulates,100x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|      lq|     mean|  median|       uq|      max|
|:--|:------------|-------:|-------:|--------:|-------:|--------:|--------:|
|1  |colTabulates | 524.244| 553.974| 599.1097| 571.028| 607.9745|  945.711|
|2  |rowTabulates | 645.678| 673.704| 734.3375| 700.918| 747.8535| 1105.555|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowTabulates | 1.231636| 1.216129| 1.225715| 1.227467| 1.230074| 1.16902|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3234677 172.8    4823098 257.6  4823098 257.6
Vcells 6280579  48.0   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3234671 172.8    4823098 257.6  4823098 257.6
Vcells 6285622  48.0   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|      mean| median|        uq|      max|
|:--|:------------|--------:|--------:|---------:|------:|---------:|--------:|
|1  |colTabulates | 0.446106| 0.464168| 0.4889207| 0.4949| 0.5012845| 0.647801|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates | 0.569125| 0.5857505| 0.5961267| 0.5919895| 0.6019695| 0.761879|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x10,benchmark.png)
![](figures/rowTabulates,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colTabulates | 446.106| 464.1680| 488.9207| 494.9000| 501.2845| 647.801|
|2  |rowTabulates | 569.125| 585.7505| 596.1267| 591.9895| 601.9695| 761.879|


|   |expr         |      min|       lq|     mean|  median|       uq|    max|
|:--|:------------|--------:|--------:|--------:|-------:|--------:|------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000|
|2  |rowTabulates | 1.275762| 1.261936| 1.219271| 1.19618| 1.200854| 1.1761|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3234848 172.8    4823098 257.6  4823098 257.6
Vcells 6281154  48.0   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3234842 172.8    4823098 257.6  4823098 257.6
Vcells 6286197  48.0   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|        lq|      mean|   median|        uq|      max|
|:--|:------------|-------:|---------:|---------:|--------:|---------:|--------:|
|1  |colTabulates | 0.55972| 0.5716315| 0.5885885| 0.576264| 0.5903735| 0.904049|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowTabulates | 0.589535| 0.6095055| 0.6172752| 0.6157115| 0.6212005| 0.793618|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x1000,benchmark.png)
![](figures/rowTabulates,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |     min|       lq|     mean|   median|       uq|     max|
|:--|:------------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colTabulates | 559.720| 571.6315| 588.5885| 576.2640| 590.3735| 904.049|
|2  |rowTabulates | 589.535| 609.5055| 617.2752| 615.7115| 621.2005| 793.618|


|   |expr         |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowTabulates | 1.053268| 1.066256| 1.048738| 1.068454| 1.052216| 0.8778484|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3235019 172.8    4823098 257.6  4823098 257.6
Vcells 6281566  48.0   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3235013 172.8    4823098 257.6  4823098 257.6
Vcells 6331609  48.4   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.533293| 3.676068| 3.893993| 3.700321| 3.793441| 10.27142|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|    mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |rowTabulates | 4.046038| 4.265288| 4.48072| 4.347918| 4.398564| 10.64962|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x1000,benchmark.png)
![](figures/rowTabulates,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.533293| 3.676068| 3.893993| 3.700321| 3.793441| 10.27142|
|2  |rowTabulates | 4.046038| 4.265288| 4.480720| 4.347918| 4.398564| 10.64962|


|   |expr         |      min|       lq|     mean|   median|       uq|     max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowTabulates | 1.145118| 1.160285| 1.150675| 1.175011| 1.159518| 1.03682|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3235196 172.8    4823098 257.6  4823098 257.6
Vcells 6282048  48.0   18745586 143.1 61159414 466.7
> colStats <- microbenchmark(colTabulates = colTabulates(X, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3235184 172.8    4823098 257.6  4823098 257.6
Vcells 6332081  48.4   18745586 143.1 61159414 466.7
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.256644| 3.409399| 3.516192| 3.432708| 3.491797| 10.18804|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowTabulates | 4.504867| 4.552677| 4.747822| 4.657211| 4.708309| 11.83355|


|   |expr         | min| lq| mean| median| uq| max|
|:--|:------------|---:|--:|----:|------:|--:|---:|
|1  |rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x100,benchmark.png)
![](figures/rowTabulates,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 3.256644| 3.409399| 3.516192| 3.432708| 3.491797| 10.18804|
|2  |rowTabulates | 4.504867| 4.552677| 4.747822| 4.657211| 4.708309| 11.83355|


|   |expr         |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowTabulates | 1.383285| 1.335331| 1.350274| 1.356716| 1.348391| 1.161514|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x100,benchmark.png)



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
Total processing time was 13.67 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:18:56 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



