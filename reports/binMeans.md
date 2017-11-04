





[matrixStats]: Benchmark report

---------------------------------------



# binMeans() benchmarks

This report benchmark the performance of binMeans() against alternative methods.

## Alternative methods

* binMeans_R()

which is defined as

```r
> binMeans_R <- function(y, x, bx, na.rm = FALSE, count = TRUE, right = FALSE) {
+     B <- length(bx) - 1L
+     res <- double(B)
+     counts <- integer(B)
+     for (kk in seq_len(B)) {
+         if (right) {
+             idxs <- which(bx[kk] < x & x <= bx[kk + 1L])
+         }         else {
+             idxs <- which(bx[kk] <= x & x < bx[kk + 1L])
+         }
+         yKK <- y[idxs]
+         muKK <- mean(yKK)
+         res[kk] <- muKK
+         counts[kk] <- length(idxs)
+     }
+     if (count) 
+         attr(res, "count") <- counts
+     res
+ }
```

## Results

### Non-sorted simulated data
```r
> nx <- 10000
> set.seed(48879)
> x <- runif(nx, min = 0, max = 1)
> y <- runif(nx, min = 0, max = 1)
> nb <- 1000
> bx <- seq(from = 0, to = 1, length.out = nb + 1L)
> bx <- c(-1, bx, 2)
```


```r
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1533846 82.0    2637877 140.9  2637877 140.9
Vcells 2161705 16.5    7483161  57.1 55745682 425.4
> stats <- microbenchmark(binMeans = binMeans(x = x, y = y, bx = bx, count = TRUE), binMeans_R = binMeans_R(x = x, 
+     y = y, bx = bx, count = TRUE), unit = "ms")
```

_Table: Benchmarking of binMeans() and binMeans_R() on unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|     median|         uq|        max|
|:--|:----------|---------:|---------:|---------:|----------:|----------:|----------:|
|1  |binMeans   |  0.755861|  0.783764|  0.828601|  0.8117115|  0.8486675|   1.170453|
|2  |binMeans_R | 89.718878| 91.811441| 98.859555| 93.7833535| 96.2878365| 222.976706|


|   |expr       |      min|       lq|    mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |binMeans   |   1.0000|   1.0000|   1.000|   1.0000|   1.0000|   1.0000|
|2  |binMeans_R | 118.6976| 117.1417| 119.309| 115.5378| 113.4577| 190.5046|
_Figure: Benchmarking of binMeans() and binMeans_R() on unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binMeans,unsorted,benchmark.png)


### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1531554 81.8    2637877 140.9  2637877 140.9
Vcells 2015294 15.4    5986528  45.7 55745682 425.4
> stats <- microbenchmark(binMeans = binMeans(x = x, y = y, bx = bx, count = TRUE), binMeans_R = binMeans_R(x = x, 
+     y = y, bx = bx, count = TRUE), unit = "ms")
```

_Table: Benchmarking of binMeans() and binMeans_R() on sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|         lq|       mean|     median|        uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|---------:|----------:|
|1  |binMeans   |  0.276972|  0.3058765|  0.3382116|  0.3348505|  0.353638|   0.626125|
|2  |binMeans_R | 73.834999| 75.8282050| 82.2084040| 77.2662020| 79.176213| 195.199863|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |binMeans   |   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|   1.0000|
|2  |binMeans_R | 266.5793| 247.9046| 243.0679| 230.7484| 223.8906| 311.7586|
_Figure: Benchmarking of binMeans() and binMeans_R() on sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binMeans,sorted,benchmark.png)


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
 [1] Rcpp_0.12.13      compiler_3.4.2    plyr_1.8.4        highr_0.6.1       base64enc_0.1-4   tools_3.4.2      
 [7] digest_0.6.12     tibble_1.3.4      gtable_0.2.0      R.cache_0.12.0    lattice_0.20-35   rlang_0.1.2      
[13] Matrix_1.2-11     mvtnorm_1.0-6     R.rsp_0.41.0-9000 grid_3.4.2        prompt_1.0.0      survival_2.41-3  
[19] multcomp_1.4-7    TH.data_1.0-8     scales_0.5.0      clisymbols_1.2.0  codetools_0.2-15  splines_3.4.2    
[25] MASS_7.3-47       mime_0.5.1        memuse_3.0-1      colorspace_1.3-2  labeling_0.3      sandwich_2.4-0   
[31] lazyeval_0.2.1    munsell_0.4.3     markdown_0.8.1    crayon_1.3.4      Cairo_1.5-9       zoo_1.8-0        
```
Total processing time was 19.12 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('binMeans')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:04:38 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



