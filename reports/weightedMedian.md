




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
Ncells 3121862 166.8    5723390 305.7  5723390 305.7
Vcells 5629137  43.0   20159658 153.9 86252176 658.1
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMedian         | 0.042104| 0.0490340| 0.0513820| 0.0514995| 0.0539160| 0.062296|
|2  |limma::weighted.median | 0.060346| 0.0658370| 0.0716061| 0.0702150| 0.0737595| 0.150746|
|3  |cwhmisc::w.median      | 0.082788| 0.0940235| 0.0997016| 0.0988630| 0.1036510| 0.125715|
|4  |laeken::weightedMedian | 0.128774| 0.1396115| 0.1530933| 0.1464060| 0.1548150| 0.386035|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 1.433261| 1.342681| 1.393604| 1.363411| 1.368045| 2.419834|
|3  |cwhmisc::w.median      | 1.966274| 1.917516| 1.940400| 1.919688| 1.922453| 2.018027|
|4  |laeken::weightedMedian | 3.058474| 2.847239| 2.979514| 2.842863| 2.871411| 6.196786|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3120234 166.7    5723390 305.7  5723390 305.7
Vcells 5230156  40.0   20159658 153.9 86252176 658.1
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |limma::weighted.median | 0.558608| 0.6249280| 0.6930410| 0.6512240| 0.7083430| 1.545773|
|1  |weightedMedian         | 0.573575| 0.6490630| 0.6726006| 0.6677740| 0.6826965| 0.825119|
|3  |cwhmisc::w.median      | 0.678256| 0.7564620| 0.8925034| 0.7824260| 0.8813585| 5.470882|
|4  |laeken::weightedMedian | 0.688680| 0.7489725| 0.8371529| 0.7897645| 0.8687720| 1.860459|


|   |expr                   |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |limma::weighted.median | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |weightedMedian         | 1.026793| 1.038620| 0.9705062| 1.025414| 0.9637937| 0.5337905|
|3  |cwhmisc::w.median      | 1.214190| 1.210479| 1.2878076| 1.201470| 1.2442538| 3.5392532|
|4  |laeken::weightedMedian | 1.232850| 1.198494| 1.2079415| 1.212739| 1.2264849| 1.2035784|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> w <- runif(length(x))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3120315 166.7    5723390 305.7  5723390 305.7
Vcells 5320722  40.6   20159658 153.9 86252176 658.1
> stats <- microbenchmark(weightedMedian = weightedMedian(x, w = w, ties = "mean", na.rm = FALSE), 
+     `limma::weighted.median` = limma_weighted.median(x, w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+         w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |limma::weighted.median | 5.014825| 5.673988| 6.377136| 6.102516| 6.672288| 10.98295|
|4  |laeken::weightedMedian | 5.476849| 6.025556| 6.995030| 6.528480| 7.384015| 12.36536|
|3  |cwhmisc::w.median      | 6.231865| 6.905922| 7.893853| 7.553833| 8.151454| 15.45652|
|1  |weightedMedian         | 6.798887| 7.859996| 8.348278| 8.141828| 8.892105| 10.27855|


|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |limma::weighted.median | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |laeken::weightedMedian | 1.092132| 1.061961| 1.096892| 1.069801| 1.106669| 1.1258691|
|3  |cwhmisc::w.median      | 1.242688| 1.217120| 1.237837| 1.237823| 1.221688| 1.4073198|
|1  |weightedMedian         | 1.355758| 1.385268| 1.309095| 1.334176| 1.332692| 0.9358644|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n = 100000,benchmark.png)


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
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[4] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[7] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] network_1.15         assertthat_0.2.1     highr_0.8           
 [7] stats4_3.6.1         blob_1.2.0           robustbase_0.93-5   
[10] pillar_1.4.2         RSQLite_2.1.2        backports_1.1.4     
[13] lattice_0.20-38      limma_3.40.6         glue_1.3.1          
[16] digest_0.6.20        colorspace_1.4-1     sandwich_2.5-1      
[19] Matrix_1.2-17        XML_3.98-1.20        lpSolve_5.6.13.3    
[22] pkgconfig_2.0.2      genefilter_1.66.0    purrr_0.3.2         
[25] ergm_3.10.4          xtable_1.8-4         mvtnorm_1.0-11      
[28] scales_1.0.0         tibble_2.1.3         annotate_1.62.0     
[31] IRanges_2.18.2       TH.data_1.0-10       withr_2.1.2         
[34] BiocGenerics_0.30.0  lazyeval_0.2.2       mime_0.7            
[37] survival_2.44-1.1    magrittr_1.5         crayon_1.3.4        
[40] statnet.common_4.3.0 memoise_1.1.0        laeken_0.5.0        
[43] R.cache_0.13.0       MASS_7.3-51.4        R.rsp_0.43.1        
[46] tools_3.6.1          multcomp_1.4-10      S4Vectors_0.22.1    
[49] trust_0.1-7          munsell_0.5.0        AnnotationDbi_1.46.1
[52] compiler_3.6.1       rlang_0.4.0          grid_3.6.1          
[55] RCurl_1.95-4.12      cwhmisc_6.6          rappdirs_0.3.1      
[58] labeling_0.3         bitops_1.0-6         base64enc_0.1-3     
[61] boot_1.3-23          gtable_0.3.0         codetools_0.2-16    
[64] DBI_1.0.0            markdown_1.1         R6_2.4.0            
[67] zoo_1.8-6            dplyr_0.8.3          bit_1.1-14          
[70] zeallot_0.1.0        parallel_3.6.1       Rcpp_1.0.2          
[73] vctrs_0.2.0          DEoptimR_1.0-8       tidyselect_0.2.5    
[76] xfun_0.9             coda_0.19-3         
```
Total processing time was 7.75 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 18:55:45 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



