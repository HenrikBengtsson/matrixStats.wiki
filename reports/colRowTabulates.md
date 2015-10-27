





[matrixStats]: Benchmark report

---------------------------------------



# colTabulates() and rowTabulates() benchmarks

This report benchmark the performance of colTabulates() and rowTabulates() against alternative methods.

## Alternative methods

* ???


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
> data <- rmatrices(mode = "integer", range = c(-10, 
+     10))
```

## Results

### 10x10 matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 774061 41.4    1442291 77.1  1442291  77.1
Vcells 986668  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772582 41.3    1442291 77.1  1442291  77.1
Vcells 982090  7.5    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|      mean|   median|        uq|      max|
|:------------|-------:|--------:|---------:|--------:|---------:|--------:|
|colTabulates | 0.46642| 0.471599| 0.4844382| 0.475424| 0.4801585| 1.286629|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|        lq|      mean|   median|       uq|     max|
|:------------|--------:|---------:|---------:|--------:|--------:|-------:|
|rowTabulates | 0.472362| 0.4790405| 0.4891546| 0.482574| 0.486663| 1.05393|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x10,benchmark.png)
![](figures/rowTabulates,10x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|  median|       uq|      max|
|:------------|-------:|--------:|--------:|-------:|--------:|--------:|
|colTabulates | 466.420| 471.5990| 484.4382| 475.424| 480.1585| 1286.629|
|rowTabulates | 472.362| 479.0405| 489.1546| 482.574| 486.6630| 1053.930|


|expr         |     min|       lq|     mean|   median|       uq|       max|
|:------------|-------:|--------:|--------:|--------:|--------:|---------:|
|colTabulates | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|rowTabulates | 1.01274| 1.015779| 1.009736| 1.015039| 1.013547| 0.8191406|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x10,benchmark.png)

### 100x100 matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772710 41.3    1442291 77.1  1442291  77.1
Vcells 983068  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772704 41.3    1442291 77.1  1442291  77.1
Vcells 988111  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|    mean|   median|       uq|      max|
|:------------|--------:|--------:|-------:|--------:|--------:|--------:|
|colTabulates | 2.119848| 2.144066| 2.21218| 2.158606| 2.175376| 6.850422|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowTabulates | 2.498148| 2.526736| 2.588697| 2.538508| 2.552694| 7.210632|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x100,benchmark.png)
![](figures/rowTabulates,100x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colTabulates | 2.119848| 2.144066| 2.212180| 2.158606| 2.175376| 6.850422|
|rowTabulates | 2.498148| 2.526736| 2.588697| 2.538508| 2.552694| 7.210632|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowTabulates | 1.178456| 1.178479| 1.170202| 1.175994| 1.17345| 1.052582|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x100,benchmark.png)

### 1000x10 matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772746 41.3    1442291 77.1  1442291  77.1
Vcells 983092  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772740 41.3    1442291 77.1  1442291  77.1
Vcells 988135  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|      lq|     mean|   median|      uq|      max|
|:------------|--------:|-------:|--------:|--------:|-------:|--------:|
|colTabulates | 2.006775| 2.03026| 2.088125| 2.041686| 2.05358| 6.347411|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowTabulates | 2.567536| 2.590799| 2.650453| 2.601869| 2.616363| 6.888917|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x10 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x10,benchmark.png)
![](figures/rowTabulates,1000x10,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colTabulates | 2.006775| 2.030260| 2.088125| 2.041686| 2.053580| 6.347411|
|rowTabulates | 2.567536| 2.590799| 2.650453| 2.601869| 2.616363| 6.888917|


|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowTabulates | 1.279434| 1.276092| 1.269298| 1.274373| 1.27405| 1.085311|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x10,benchmark.png)

### 10x1000 matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772782 41.3    1442291 77.1  1442291  77.1
Vcells 983582  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772776 41.3    1442291 77.1  1442291  77.1
Vcells 988625  7.6    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|    mean|   median|      uq|      max|
|:------------|--------:|--------:|-------:|--------:|-------:|--------:|
|colTabulates | 3.176516| 3.221191| 3.41563| 3.238594| 3.25853| 7.671385|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|rowTabulates | 3.388787| 3.420434| 3.618977| 3.440427| 3.459024| 7.873537|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 10x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,10x1000,benchmark.png)
![](figures/rowTabulates,10x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colTabulates | 3.176516| 3.221191| 3.415630| 3.238594| 3.258530| 7.671385|
|rowTabulates | 3.388787| 3.420434| 3.618977| 3.440427| 3.459024| 7.873537|


|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowTabulates | 1.066825| 1.061854| 1.059534| 1.062321| 1.061529| 1.026351|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,10x1000,benchmark.png)

### 100x1000 matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772818 41.3    1442291 77.1  1442291  77.1
Vcells 983906  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772812 41.3    1442291 77.1  1442291  77.1
Vcells 1033949  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|      max|
|:------------|--------:|--------:|--------:|--------:|--------:|--------:|
|colTabulates | 16.91673| 17.07276| 18.09549| 17.13041| 17.56492| 21.46753|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |     min|       lq|     mean|   median|       uq|      max|
|:------------|-------:|--------:|--------:|--------:|--------:|--------:|
|rowTabulates | 20.4372| 20.57657| 22.79875| 20.67565| 20.82642| 154.5673|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 100x1000 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,100x1000,benchmark.png)
![](figures/rowTabulates,100x1000,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|       uq|       max|
|:------------|--------:|--------:|--------:|--------:|--------:|---------:|
|colTabulates | 16.91673| 17.07276| 18.09549| 17.13041| 17.56492|  21.46753|
|rowTabulates | 20.43720| 20.57657| 22.79875| 20.67565| 20.82642| 154.56731|


|expr         |      min|       lq|     mean|   median|       uq|     max|
|:------------|--------:|--------:|--------:|--------:|--------:|-------:|
|colTabulates | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|rowTabulates | 1.208106| 1.205229| 1.259913| 1.206956| 1.185682| 7.20005|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,100x1000,benchmark.png)

### 1000x100 matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 772854 41.3    1442291 77.1  1442291  77.1
Vcells 984291  7.6    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colTabulates = colTabulates(X, 
+     na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  772848 41.3    1442291 77.1  1442291  77.1
Vcells 1034334  7.9    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowTabulates = rowTabulates(X, 
+     na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colTabulates() on 1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colTabulates | 15.76361| 15.92545| 16.72788| 16.02438| 16.0867| 20.50874|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|colTabulates |   1|  1|    1|      1|  1|   1|
_Table: Benchmarking of rowTabulates() on 1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|rowTabulates | 19.73377| 19.86509| 20.49876| 19.92859| 20.0032| 24.31418|


|expr         | min| lq| mean| median| uq| max|
|:------------|---:|--:|----:|------:|--:|---:|
|rowTabulates |   1|  1|    1|      1|  1|   1|
_Figure: Benchmarking of colTabulates() on 1000x100 data  as well as rowTabulates() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colTabulates,1000x100,benchmark.png)
![](figures/rowTabulates,1000x100,benchmark.png)
_Table: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr         |      min|       lq|     mean|   median|      uq|      max|
|:------------|--------:|--------:|--------:|--------:|-------:|--------:|
|colTabulates | 15.76361| 15.92545| 16.72788| 16.02438| 16.0867| 20.50874|
|rowTabulates | 19.73377| 19.86509| 20.49876| 19.92859| 20.0032| 24.31418|


|expr         |      min|      lq|     mean|   median|       uq|      max|
|:------------|--------:|-------:|--------:|--------:|--------:|--------:|
|colTabulates | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowTabulates | 1.251856| 1.24738| 1.225424| 1.243642| 1.243462| 1.185552|
_Figure: Benchmarking of colTabulates() and rowTabulates() on 1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colTabulates_vs_rowTabulates,1000x100,benchmark.png)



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
 [1] Rcpp_0.12.1         magrittr_1.5        BiocGenerics_0.16.0
 [4] MASS_7.3-44         munsell_0.4.2       colorspace_1.2-6   
 [7] R.cache_0.11.0      stringr_1.0.0       highr_0.5.1        
[10] plyr_1.8.3          tools_3.2.2         parallel_3.2.2     
[13] grid_3.2.2          Biobase_2.30.0      gtable_0.1.2       
[16] digest_0.6.8        R.rsp_0.20.0        reshape2_1.4.1     
[19] base64enc_0.1-3     mime_0.4            labeling_0.3       
[22] stringi_1.0-1       scales_0.3.0        proto_0.3-10       
```
Total processing time was 19.94 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:54:49 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



