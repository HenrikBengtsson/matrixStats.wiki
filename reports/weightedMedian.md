





[matrixStats]: Benchmark report

---------------------------------------




# weightedMedian() benchmarks

This report benchmark the performance of weightedMedian() against alternative methods.

## Alternative methods

* apply() + limma::weighted.median()
* apply() + cwhmisc::w.median()
* apply() + laeken::weightedMedian()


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
> data <- data[1:3]
```

## Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2803697 149.8    4703850 251.3  4703850 251.3
Vcells 7206913  55.0   22115520 168.8 84272132 643.0
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |weightedMedian         | 0.040639| 0.0500850| 0.0548098| 0.0538745| 0.0595715|  0.074121|
|2  |limma::weighted.median | 0.067690| 0.0731960| 0.1864980| 0.0775240| 0.0837660| 10.854910|
|3  |cwhmisc::w.median      | 0.089603| 0.0968665| 0.1863494| 0.1022970| 0.1082585|  8.309977|
|4  |laeken::weightedMedian | 0.090305| 0.0984735| 0.3376338| 0.1051210| 0.1130530| 22.804901|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|   1.0000|
|2  |limma::weighted.median | 1.665641| 1.461436| 3.402641| 1.438974| 1.406142| 146.4485|
|3  |cwhmisc::w.median      | 2.204852| 1.934042| 3.399930| 1.898802| 1.817287| 112.1137|
|4  |laeken::weightedMedian | 2.222126| 1.966128| 6.160101| 1.951220| 1.897770| 307.6713|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2801982 149.7    4703850 251.3  4703850 251.3
Vcells 3333620  25.5   14153932 108.0 84272132 643.0
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMedian         | 0.624022| 0.6444915| 0.6779513| 0.6522875| 0.6995730| 0.899693|
|2  |limma::weighted.median | 0.661656| 0.6685030| 0.7203816| 0.7014410| 0.7369430| 0.949186|
|4  |laeken::weightedMedian | 0.704288| 0.7120050| 0.8053179| 0.7489810| 0.8021265| 2.854843|
|3  |cwhmisc::w.median      | 0.789788| 0.8028745| 0.8933259| 0.8461115| 0.9349945| 3.028010|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 1.060309| 1.037257| 1.062586| 1.075356| 1.053418| 1.055011|
|4  |laeken::weightedMedian | 1.128627| 1.104755| 1.187870| 1.148238| 1.146594| 3.173130|
|3  |cwhmisc::w.median      | 1.265641| 1.245749| 1.317684| 1.297145| 1.336522| 3.365604|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2802018 149.7    4703850 251.3  4703850 251.3
Vcells 3424156  26.2   11323145  86.4 84272132 643.0
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |limma::weighted.median | 5.770841| 5.967794| 6.349965| 6.071537| 6.286791|  9.133590|
|4  |laeken::weightedMedian | 6.068407| 6.242438| 6.774256| 6.363868| 7.111988|  8.747717|
|3  |cwhmisc::w.median      | 7.058999| 7.213373| 7.888693| 7.479756| 8.113620| 11.115135|
|1  |weightedMedian         | 7.650038| 7.857011| 8.057872| 7.950431| 8.196587|  9.678195|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |limma::weighted.median | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |laeken::weightedMedian | 1.051564| 1.046021| 1.066818| 1.048148| 1.131259| 0.9577523|
|3  |cwhmisc::w.median      | 1.223218| 1.208717| 1.242321| 1.231938| 1.290582| 1.2169514|
|1  |weightedMedian         | 1.325637| 1.316569| 1.268963| 1.309459| 1.303779| 1.0596266|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 100000,benchmark.png)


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
 [6] lattice_0.20-35      colorspace_1.3-2     stats4_3.4.2         cwhmisc_6.5          base64enc_0.1-4     
[11] blob_1.1.0           XML_3.98-1.9         survival_2.41-3      rlang_0.1.2          DBI_0.7             
[16] BiocGenerics_0.22.1  bit64_0.9-7          multcomp_1.4-7       prompt_1.0.0         R.cache_0.12.0      
[21] plyr_1.8.4           munsell_0.4.3        gtable_0.2.0         mvtnorm_1.0-6        codetools_0.2-15    
[26] memoise_1.1.0        laeken_0.4.6         labeling_0.3         Biobase_2.36.2       IRanges_2.10.5      
[31] Cairo_1.5-9          parallel_3.4.2       markdown_0.8.1       AnnotationDbi_1.38.2 highr_0.6.1         
[36] TH.data_1.0-8        Rcpp_0.12.13         xtable_1.8-2         scales_0.5.0         limma_3.32.10       
[41] S4Vectors_0.14.7     annotate_1.54.0      mime_0.5.1           R.rsp_0.41.0-9000    bit_1.1-12          
[46] digest_0.6.12        grid_3.4.2           tools_3.4.2          bitops_1.0-6         sandwich_2.4-0      
[51] lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4         RSQLite_2.0          crayon_1.3.4        
[56] MASS_7.3-47          Matrix_1.2-11        boot_1.3-20          compiler_3.4.2      
```
Total processing time was 6.63 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMedian')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:49:29 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



