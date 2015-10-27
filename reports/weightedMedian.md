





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
> data <- data[1:3]
```

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1731933 92.5    2637877 140.9  2637877 140.9
Vcells 1633709 12.5    9874584  75.4 46816319 357.2
> stats <- microbenchmark(weightedMedian = weightedMedian(x, 
+     w = w, ties = "mean", na.rm = FALSE), `limma::weighted.median` = limma_weighted.median(x, 
+     w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+     w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, 
+     w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |weightedMedian         | 0.173879| 0.180097| 0.1854896| 0.1847885| 0.1886830| 0.242507|
|2  |limma::weighted.median | 0.429171| 0.443393| 0.4545752| 0.4527640| 0.4629145| 0.501896|
|4  |laeken::weightedMedian | 0.518342| 0.528354| 0.5433332| 0.5375785| 0.5489160| 0.964018|
|3  |cwhmisc::w.median      | 0.579867| 0.600550| 0.6124186| 0.6068405| 0.6211715| 0.711036|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 2.468216| 2.461968| 2.450678| 2.450174| 2.453398| 2.069615|
|4  |laeken::weightedMedian | 2.981050| 2.933719| 2.929184| 2.909156| 2.909197| 3.975217|
|3  |cwhmisc::w.median      | 3.334888| 3.334592| 3.301633| 3.283973| 3.292143| 2.932023|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732327 92.6    2637877 140.9  2637877 140.9
Vcells 1643652 12.6    5055786  38.6 46816319 357.2
> stats <- microbenchmark(weightedMedian = weightedMedian(x, 
+     w = w, ties = "mean", na.rm = FALSE), `limma::weighted.median` = limma_weighted.median(x, 
+     w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+     w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, 
+     w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMedian         | 2.006333| 2.037622| 2.078825| 2.086224| 2.101395|  2.183880|
|2  |limma::weighted.median | 5.382811| 5.490274| 5.789874| 5.581945| 5.690455| 10.984878|
|4  |laeken::weightedMedian | 5.566529| 5.680535| 5.771195| 5.763954| 5.841874|  6.092645|
|3  |cwhmisc::w.median      | 6.313816| 6.413558| 6.792545| 6.647205| 6.845430| 12.090929|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |limma::weighted.median | 2.682910| 2.694452| 2.785166| 2.675621| 2.707942| 5.029982|
|4  |laeken::weightedMedian | 2.774479| 2.787826| 2.776181| 2.762864| 2.779998| 2.789826|
|3  |cwhmisc::w.median      | 3.146943| 3.147571| 3.267492| 3.186237| 3.257565| 5.536444|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1732339 92.6    2637877 140.9  2637877 140.9
Vcells 1734172 13.3    5055786  38.6 46816319 357.2
> stats <- microbenchmark(weightedMedian = weightedMedian(x, 
+     w = w, ties = "mean", na.rm = FALSE), `limma::weighted.median` = limma_weighted.median(x, 
+     w = w, na.rm = FALSE), `cwhmisc::w.median` = cwhmisc_w.median(x, 
+     w = w), `laeken::weightedMedian` = laeken_weightedMedian(x, 
+     w = w), unit = "ms")
```

_Table: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                   |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMedian         | 24.08052| 24.49294| 24.65599| 24.66211| 24.85527|  25.26352|
|2  |limma::weighted.median | 69.03430| 70.30955| 75.07504| 70.85959| 75.50816| 368.08924|
|4  |laeken::weightedMedian | 70.43609| 71.01619| 76.45773| 71.93079| 76.46030| 369.93133|
|3  |cwhmisc::w.median      | 77.63607| 83.04242| 91.27516| 85.41794| 87.95338| 374.49865|


|   |expr                   |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMedian         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |limma::weighted.median | 2.866811| 2.870604| 3.044900| 2.873217| 3.037913| 14.56999|
|4  |laeken::weightedMedian | 2.925024| 2.899455| 3.100980| 2.916652| 3.076221| 14.64291|
|3  |cwhmisc::w.median      | 3.224020| 3.390463| 3.701946| 3.463529| 3.538621| 14.82369|
_Figure: Benchmarking of weightedMedian(), limma::weighted.median(), cwhmisc::w.median() and laeken::weightedMedian() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMedian,n=100000,benchmark.png)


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
 [4] cwhmisc_6.0          base64enc_0.1-3      tools_3.2.2         
 [7] boot_1.3-17          digest_0.6.8         lattice_0.20-33     
[10] annotate_1.48.0      RSQLite_1.0.0        gtable_0.1.2        
[13] R.cache_0.11.0       DBI_0.3.1            parallel_3.2.2      
[16] proto_0.3-10         R.rsp_0.20.0         genefilter_1.52.0   
[19] stringr_1.0.0        S4Vectors_0.8.0      IRanges_2.4.1       
[22] stats4_3.2.2         grid_3.2.2           Biobase_2.30.0      
[25] AnnotationDbi_1.32.0 survival_2.38-3      XML_3.98-1.3        
[28] laeken_0.4.6         limma_3.26.0         reshape2_1.4.1      
[31] magrittr_1.5         splines_3.2.2        scales_0.3.0        
[34] MASS_7.3-44          BiocGenerics_0.16.0  mime_0.4            
[37] colorspace_1.2-6     xtable_1.7-4         labeling_0.3        
[40] stringi_1.0-1        munsell_0.4.2       
```
Total processing time was 57.06 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:23:48 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



