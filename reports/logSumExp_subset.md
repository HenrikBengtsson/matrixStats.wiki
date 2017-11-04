





[matrixStats]: Benchmark report

---------------------------------------



# logSumExp() benchmarks on subsetted computation

This report benchmark the performance of logSumExp() on subsetted computation.


## Data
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
> data <- rvectors(mode = "double")
> data <- data[1:4]
```

## Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2756853 147.3    4703850 251.3  4703850 251.3
Vcells 5401932  41.3   14999673 114.5 59754670 455.9
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x, idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |logSumExp_x_S      | 0.016205| 0.0172530| 0.0181000| 0.018038| 0.0188490| 0.024723|
|2  |logSumExp(x, idxs) | 0.018258| 0.0191035| 0.0207076| 0.020002| 0.0211840| 0.035965|
|3  |logSumExp(x[idxs]) | 0.020492| 0.0221975| 0.0232103| 0.022857| 0.0238825| 0.039321|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |logSumExp(x, idxs) | 1.126689| 1.107257| 1.144066| 1.108881| 1.123879| 1.454718|
|3  |logSumExp(x[idxs]) | 1.264548| 1.286588| 1.282337| 1.267158| 1.267043| 1.590462|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2754578 147.2    4703850 251.3  4703850 251.3
Vcells 4276848  32.7   11999738  91.6 59754670 455.9
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x, idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |logSumExp_x_S      | 0.143302| 0.1461195| 0.1537896| 0.1514640| 0.1574635| 0.187246|
|2  |logSumExp(x, idxs) | 0.166886| 0.1675775| 0.1770090| 0.1735535| 0.1828880| 0.219743|
|3  |logSumExp(x[idxs]) | 0.175623| 0.1857100| 0.1910906| 0.1886850| 0.1930055| 0.248859|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |logSumExp(x, idxs) | 1.164575| 1.146852| 1.150982| 1.145840| 1.161463| 1.173552|
|3  |logSumExp(x[idxs]) | 1.225545| 1.270946| 1.242546| 1.245742| 1.225716| 1.329048|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2754614 147.2    4703850 251.3  4703850 251.3
Vcells 4371884  33.4   11999738  91.6 59754670 455.9
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x, idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.177646| 1.198716| 1.329670| 1.244142| 1.352164| 2.427985|
|3  |logSumExp(x[idxs]) | 1.453615| 1.486746| 1.631251| 1.570322| 1.668892| 3.654689|
|2  |logSumExp(x, idxs) | 1.710128| 1.716230| 1.880701| 1.780885| 1.921801| 3.433914|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |logSumExp(x[idxs]) | 1.234339| 1.240281| 1.226809| 1.262173| 1.234238| 1.505235|
|2  |logSumExp(x, idxs) | 1.452158| 1.431723| 1.414411| 1.431416| 1.421278| 1.414306|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2754650 147.2    4703850 251.3  4703850 251.3
Vcells 5316908  40.6   11999738  91.6 59754670 455.9
> stats <- microbenchmark(logSumExp_x_S = logSumExp(x_S), `logSumExp(x, idxs)` = logSumExp(x, idxs = idxs), 
+     `logSumExp(x[idxs])` = logSumExp(x[idxs]), unit = "ms")
```

_Table: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |logSumExp_x_S      | 12.29799| 14.76356| 16.56171| 15.40083| 19.24559|  23.55778|
|3  |logSumExp(x[idxs]) | 26.77184| 29.48388| 34.47532| 31.70252| 35.43794| 242.30671|
|2  |logSumExp(x, idxs) | 69.37455| 75.88331| 79.42264| 79.53402| 82.64598|  98.01661|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |logSumExp_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|3  |logSumExp(x[idxs]) | 2.176928| 1.997071| 2.081628| 2.058495| 1.841354| 10.285633|
|2  |logSumExp(x, idxs) | 5.641128| 5.139905| 4.795558| 5.164269| 4.294280|  4.160689|
_Figure: Benchmarking of logSumExp_x_S(), logSumExp(x, idxs)() and logSumExp(x[idxs])() on n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp_x_S,n = 1000000,benchmark.png)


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
Total processing time was 16.73 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('logSumExp_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:32:17 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



