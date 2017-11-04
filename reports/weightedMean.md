





[matrixStats]: Benchmark report

---------------------------------------


# weightedMean() benchmarks

This report benchmark the performance of weightedMean() against alternative methods.

## Alternative methods

* stats::weighted.mean()
* stats:::weighted.mean.default()



## Data type "integer"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
> data <- data[1:4]
```

## Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2768668 147.9    4703850 251.3  4703850 251.3
Vcells 5911665  45.2   16231332 123.9 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.002423| 0.0027685| 0.0043808| 0.0029910| 0.0039880| 0.098449|
|3  |stats:::weighted.mean.default | 0.013074| 0.0136620| 0.0152971| 0.0139325| 0.0148150| 0.026929|
|2  |stats::weighted.mean          | 0.015397| 0.0161275| 0.0191242| 0.0167080| 0.0227515| 0.040980|


|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |stats:::weighted.mean.default | 5.395790| 4.934802| 3.491836| 4.658141| 3.714895| 0.2735325|
|2  |stats::weighted.mean          | 6.354519| 5.825357| 4.365440| 5.586092| 5.704990| 0.4162561|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766530 147.8    4703850 251.3  4703850 251.3
Vcells 3736292  28.6   10388052  79.3 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |weightedMean                  | 0.015506| 0.0162525| 0.0167752| 0.016538| 0.0170010| 0.026882|
|3  |stats:::weighted.mean.default | 0.108461| 0.1207730| 0.1780576| 0.174300| 0.1798715| 2.261213|
|2  |stats::weighted.mean          | 0.112948| 0.1324210| 0.1635007| 0.178145| 0.1823085| 0.193631|


|   |expr                          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.000000|  1.000000|  1.00000|  1.00000|  1.000000|
|3  |stats:::weighted.mean.default | 6.994776| 7.431041| 10.614330| 10.53936| 10.58005| 84.116249|
|2  |stats::weighted.mean          | 7.284148| 8.147731|  9.746566| 10.77186| 10.72340|  7.202998|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766566 147.8    4703850 251.3  4703850 251.3
Vcells 3826828  29.2   10388052  79.3 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|       uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |weightedMean                  | 0.122802| 0.1286255| 0.1367692| 0.1344810| 0.144963| 0.161332|
|3  |stats:::weighted.mean.default | 0.897270| 0.9364750| 1.1055149| 0.9746810| 1.041376| 3.134946|
|2  |stats::weighted.mean          | 0.903249| 0.9440320| 1.0998390| 0.9804345| 1.041848| 3.580292|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 7.306640| 7.280633| 8.083068| 7.247723| 7.183733| 19.43164|
|2  |stats::weighted.mean          | 7.355328| 7.339385| 8.041569| 7.290506| 7.186989| 22.19208|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766602 147.8    4703850 251.3  4703850 251.3
Vcells 4726852  36.1   10388052  79.3 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean                  | 1.240634|  1.287314|  1.381693|  1.360508|  1.497539|   1.740687|
|2  |stats::weighted.mean          | 9.227634| 10.076489| 15.543416| 11.771346| 12.787309| 210.033679|
|3  |stats:::weighted.mean.default | 9.209476| 11.410622| 19.552746| 12.162534| 12.798157| 208.049852|


|   |expr                          |      min|      lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.00000|  1.00000| 1.000000| 1.000000|   1.0000|
|2  |stats::weighted.mean          | 7.437837| 7.82753| 11.24954| 8.652170| 8.538885| 120.6614|
|3  |stats:::weighted.mean.default | 7.423201| 8.86390| 14.15129| 8.939701| 8.546129| 119.5217|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n = 1000000,benchmark.png)



## Data type "double"
### Data
```r
> rvector <- function(n, mode = c("logical", "double", "integer"), range = c(-100, +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     x
+ }
> rvectors <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rvector(n = scale * 100, ...)
+     data[[2]] <- rvector(n = scale * 1000, ...)
+     data[[3]] <- rvector(n = scale * 10000, ...)
+     data[[4]] <- rvector(n = scale * 1e+05, ...)
+     data[[5]] <- rvector(n = scale * 1e+06, ...)
+     names(data) <- sprintf("n = %d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = mode)
> data <- data[1:4]
```

## Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766638 147.8    4703850 251.3  4703850 251.3
Vcells 4283860  32.7   12335223  94.2 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.002449| 0.0028325| 0.0031145| 0.0030720| 0.0032915| 0.009241|
|3  |stats:::weighted.mean.default | 0.012153| 0.0127210| 0.0131369| 0.0129015| 0.0131905| 0.028684|
|2  |stats::weighted.mean          | 0.014724| 0.0152250| 0.0163334| 0.0154530| 0.0158985| 0.046465|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |stats:::weighted.mean.default | 4.962434| 4.491086| 4.218015| 4.199707| 4.007443| 3.103993|
|2  |stats::weighted.mean          | 6.012250| 5.375110| 5.244353| 5.030273| 4.830169| 5.028136|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766674 147.8    4703850 251.3  4703850 251.3
Vcells 4292884  32.8   12335223  94.2 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.015615| 0.0164070| 0.0191510| 0.0197645| 0.0203735| 0.033509|
|3  |stats:::weighted.mean.default | 0.098409| 0.1001535| 0.1054087| 0.1027340| 0.1041255| 0.154568|
|2  |stats::weighted.mean          | 0.101594| 0.1029500| 0.1074683| 0.1057890| 0.1068830| 0.151635|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |stats:::weighted.mean.default | 6.302209| 6.104315| 5.504082| 5.197905| 5.110830| 4.612731|
|2  |stats::weighted.mean          | 6.506180| 6.274761| 5.611628| 5.352475| 5.246178| 4.525202|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766710 147.8    4703850 251.3  4703850 251.3
Vcells 4383279  33.5   12335223  94.2 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |weightedMean                  | 0.119314| 0.1289845| 0.1515053| 0.155401| 0.1649445| 0.197384|
|3  |stats:::weighted.mean.default | 0.820514| 0.8581815| 1.0308568| 0.901142| 0.9776690| 2.951152|
|2  |stats::weighted.mean          | 0.827280| 0.8832850| 0.9918298| 0.909613| 0.9917340| 3.011604|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 6.876930| 6.653369| 6.804099| 5.798817| 5.927260| 14.95132|
|2  |stats::weighted.mean          | 6.933637| 6.847993| 6.546504| 5.853328| 6.012531| 15.25759|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2766746 147.8    4703850 251.3  4703850 251.3
Vcells 5283690  40.4   12335223  94.2 84272132 643.0
> stats <- microbenchmark(weightedMean = weightedMean(x, w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, w = w, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|--------:|--------:|---------:|---------:|---------:|----------:|
|1  |weightedMean                  | 1.276538| 1.367376|  1.483141|  1.464664|  1.591547|   1.933312|
|3  |stats:::weighted.mean.default | 9.241968| 9.552753| 10.713482| 10.288286| 11.733884|  13.611064|
|2  |stats::weighted.mean          | 9.213758| 9.658000| 12.932819| 11.518493| 11.857672| 203.258877|


|   |expr                          |      min|       lq|     mean|   median|       uq|        max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.000000|
|3  |stats:::weighted.mean.default | 7.239869| 6.986193| 7.223508| 7.024331| 7.372626|   7.040283|
|2  |stats::weighted.mean          | 7.217770| 7.063163| 8.719884| 7.864257| 7.450404| 105.135062|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n = 1000000,benchmark.png)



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
[31] markdown_0.8.1       AnnotationDbi_1.38.2 highr_0.6.1          TH.data_1.0-8        Rcpp_0.12.13        
[36] xtable_1.8-2         scales_0.5.0         S4Vectors_0.14.7     annotate_1.54.0      mime_0.5.1          
[41] R.rsp_0.41.0-9000    bit_1.1-12           digest_0.6.12        grid_3.4.2           tools_3.4.2         
[46] bitops_1.0-6         sandwich_2.4-0       lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4        
[51] RSQLite_2.0          crayon_1.3.4         MASS_7.3-47          Matrix_1.2-11        compiler_3.4.2      
```
Total processing time was 14.3 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMean')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:49:03 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



