





[matrixStats]: Benchmark report

---------------------------------------



# logSumExp() benchmarks

This report benchmark the performance of logSumExp() against alternative methods.

## Alternative methods

* logSumExp_R()

where

```r
> logSumExp_R <- function(lx, ...) {
+     iMax <- which.max(lx)
+     log1p(sum(exp(lx[-iMax] - lx[iMax]))) + lx[iMax]
+ }
```


## Data
```r
> rvector <- function(n, mode = c("logical", "double", 
+     "integer"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (naProb > 0) 
+         x[sample(n, size = naProb * n)] <- NA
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
+     names(data) <- sprintf("n=%d", sapply(data, FUN = length))
+     data
+ }
> data <- rvectors(mode = "double")
> data <- data[1:4]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1686420 90.1    2637877 140.9  2637877 140.9
Vcells 2588447 19.8    9840803  75.1 46816319 357.2
> stats <- microbenchmark(logSumExp = logSumExp(x), 
+     logSumExp_R = logSumExp_R(x), unit = "ms")
```

_Table: Benchmarking of logSumExp() and logSumExp_R() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|       lq|      mean|   median|       uq|      max|
|:-----------|--------:|--------:|---------:|--------:|--------:|--------:|
|logSumExp   | 0.056368| 0.056786| 0.0581084| 0.057238| 0.057472| 0.117814|
|logSumExp_R | 0.104896| 0.106968| 0.1126868| 0.110290| 0.117278| 0.139791|


|expr        |      min|       lq|     mean|   median|       uq|     max|
|:-----------|--------:|--------:|--------:|--------:|--------:|-------:|
|logSumExp   | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|logSumExp_R | 1.860914| 1.883704| 1.939249| 1.926867| 2.040611| 1.18654|
_Figure: Benchmarking of logSumExp() and logSumExp_R() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1686440 90.1    2637877 140.9  2637877 140.9
Vcells 2588718 19.8    7872642  60.1 46816319 357.2
> stats <- microbenchmark(logSumExp = logSumExp(x), 
+     logSumExp_R = logSumExp_R(x), unit = "ms")
```

_Table: Benchmarking of logSumExp() and logSumExp_R() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|   median|       uq|      max|
|:-----------|--------:|---------:|---------:|--------:|--------:|--------:|
|logSumExp   | 0.507513| 0.5086285| 0.5112964| 0.510510| 0.511658| 0.575305|
|logSumExp_R | 0.998138| 1.0182585| 1.1015187| 1.134659| 1.153600| 1.207382|


|expr        |      min|       lq|     mean|   median|      uq|      max|
|:-----------|--------:|--------:|--------:|--------:|-------:|--------:|
|logSumExp   | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|logSumExp_R | 1.966724| 2.001969| 2.154364| 2.222599| 2.25463| 2.098682|
_Figure: Benchmarking of logSumExp() and logSumExp_R() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1686452 90.1    2637877 140.9  2637877 140.9
Vcells 2588726 19.8    7872642  60.1 46816319 357.2
> stats <- microbenchmark(logSumExp = logSumExp(x), 
+     logSumExp_R = logSumExp_R(x), unit = "ms")
```

_Table: Benchmarking of logSumExp() and logSumExp_R() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |      min|        lq|      mean|    median|        uq|       max|
|:-----------|--------:|---------:|---------:|---------:|---------:|---------:|
|logSumExp   | 4.985855|  5.017047|  5.031565|  5.025967|  5.042575|  5.231034|
|logSumExp_R | 9.973726| 10.342744| 10.889475| 10.589631| 11.176092| 15.476313|


|expr        |      min|      lq|     mean|   median|       uq|      max|
|:-----------|--------:|-------:|--------:|--------:|--------:|--------:|
|logSumExp   | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|logSumExp_R | 2.000404| 2.06152| 2.164232| 2.106984| 2.216346| 2.958557|
_Figure: Benchmarking of logSumExp() and logSumExp_R() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1686464 90.1    2637877 140.9  2637877 140.9
Vcells 2589246 19.8    7872642  60.1 46816319 357.2
> stats <- microbenchmark(logSumExp = logSumExp(x), 
+     logSumExp_R = logSumExp_R(x), unit = "ms")
```

_Table: Benchmarking of logSumExp() and logSumExp_R() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr        |       min|        lq|     mean|    median|        uq|       max|
|:-----------|---------:|---------:|--------:|---------:|---------:|---------:|
|logSumExp   |  50.53651|  50.64977|  50.8208|  50.89315|  50.93329|  51.22094|
|logSumExp_R | 102.02161| 106.47338| 114.1380| 109.02726| 110.32834| 390.29603|


|expr        |     min|       lq|     mean|   median|       uq|      max|
|:-----------|-------:|--------:|--------:|--------:|--------:|--------:|
|logSumExp   | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|logSumExp_R | 2.01877| 2.102149| 2.245892| 2.142278| 2.166134| 7.619853|
_Figure: Benchmarking of logSumExp() and logSumExp_R() on n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/logSumExp,n=1000000,benchmark.png)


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
 [1] Rcpp_0.12.1          plyr_1.8.3           highr_0.5.1         
 [4] base64enc_0.1-3      tools_3.2.2          digest_0.6.8        
 [7] annotate_1.48.0      RSQLite_1.0.0        gtable_0.1.2        
[10] R.cache_0.11.0       DBI_0.3.1            parallel_3.2.2      
[13] proto_0.3-10         R.rsp_0.20.0         genefilter_1.52.0   
[16] stringr_1.0.0        S4Vectors_0.8.0      IRanges_2.4.1       
[19] stats4_3.2.2         grid_3.2.2           Biobase_2.30.0      
[22] AnnotationDbi_1.32.0 survival_2.38-3      XML_3.98-1.3        
[25] reshape2_1.4.1       magrittr_1.5         splines_3.2.2       
[28] scales_0.3.0         MASS_7.3-44          BiocGenerics_0.16.0 
[31] mime_0.4             colorspace_1.2-6     xtable_1.7-4        
[34] labeling_0.3         stringi_1.0-1        munsell_0.4.2       
```
Total processing time was 25.01 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('logSumExp')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:02:09 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



