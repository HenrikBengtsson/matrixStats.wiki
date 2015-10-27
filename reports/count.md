





[matrixStats]: Benchmark report

---------------------------------------



# count() benchmarks

This report benchmark the performance of count() against alternative methods.

## Alternative methods

* sum(x == value)


## Data type "integer"
### Data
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
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685365 90.1    2637877 140.9  2637877 140.9
Vcells 7031347 53.7   20707558 158.0 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|       lq|      mean|   median|       uq|      max|
|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|count           | 0.014808| 0.015179| 0.0186686| 0.015412| 0.015647| 0.331582|
|sum(x == value) | 0.035865| 0.037137| 0.0376610| 0.037447| 0.037759| 0.046114|


|expr            |      min|       lq|     mean|  median|       uq|       max|
|:---------------|--------:|--------:|--------:|-------:|--------:|---------:|
|count           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|sum(x == value) | 2.422002| 2.446604| 2.017346| 2.42973| 2.413178| 0.1390727|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685287 90.1    2637877 140.9  2637877 140.9
Vcells 7031641 53.7   20707558 158.0 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|   median|        uq|      max|
|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|count           | 0.052317| 0.0528255| 0.0540321| 0.053179| 0.0539805| 0.102014|
|sum(x == value) | 0.335844| 0.3478790| 0.3530920| 0.356130| 0.3578890| 0.370226|


|expr            |      min|       lq|     mean|   median|       uq|      max|
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|sum(x == value) | 6.419405| 6.585437| 6.534858| 6.696816| 6.629968| 3.629169|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685299 90.1    2637877 140.9  2637877 140.9
Vcells 7031649 53.7   20707558 158.0 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|     mean|   median|        uq|       max|
|:---------------|--------:|---------:|--------:|--------:|---------:|---------:|
|count           | 0.425575| 0.4272135| 0.436076| 0.432892| 0.4375815|  0.497729|
|sum(x == value) | 3.305914| 4.1161435| 4.202908| 4.228466| 4.2718540| 17.502171|


|expr            |      min|       lq|     mean|   median|       uq|      max|
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|sum(x == value) | 7.768111| 9.634863| 9.638017| 9.767946| 9.762419| 35.16406|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685311 90.1    2637877 140.9  2637877 140.9
Vcells 7032169 53.7   20707558 158.0 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|     mean|    median|        uq|        max|
|:---------------|--------:|---------:|--------:|---------:|---------:|----------:|
|count           |  4.20768|  4.222471|  4.35768|  4.448266|  4.475985|   4.537887|
|sum(x == value) | 35.81934| 38.810555| 42.97063| 39.988003| 40.555806| 321.309548|


|expr            |      min|       lq|     mean|  median|       uq|      max|
|:---------------|--------:|--------:|--------:|-------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|sum(x == value) | 8.512848| 9.191433| 9.860894| 8.98957| 9.060757| 70.80598|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1685323 90.1    2637877 140.9  2637877 140.9
Vcells 7032177 53.7   20707558 158.0 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |       min|        lq|      mean|    median|        uq|      max|
|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|count           |  43.65201|  43.84148|  44.60532|  44.88927|  44.94992|  49.1254|
|sum(x == value) | 358.98828| 363.73075| 375.34378| 364.79467| 377.16465| 659.3856|


|expr            |      min|       lq|     mean|   median|       uq|     max|
|:---------------|--------:|--------:|--------:|--------:|--------:|-------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000|
|sum(x == value) | 8.223866| 8.296499| 8.414776| 8.126544| 8.390774| 13.4225|
_Figure: Benchmarking of count() and sum(x == value)() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,integer,n=10000000,benchmark.png)



## Data type "double"
### Data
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
> data <- rvectors(mode = mode)
```

### Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1685335 90.1    2637877 140.9  2637877 140.9
Vcells 12587982 96.1   26708308 203.8 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|      max|
|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|count           | 0.017380| 0.0178885| 0.0187546| 0.0181525| 0.0184355| 0.064630|
|sum(x == value) | 0.021464| 0.0216895| 0.0221660| 0.0221735| 0.0224100| 0.028679|


|expr            |      min|       lq|     mean|   median|      uq|       max|
|:---------------|--------:|--------:|--------:|--------:|-------:|---------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000|
|sum(x == value) | 1.234983| 1.212483| 1.181895| 1.221512| 1.21559| 0.4437413|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1685347 90.1    2637877 140.9  2637877 140.9
Vcells 12587990 96.1   26708308 203.8 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|        lq|      mean|    median|        uq|      max|
|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|count           | 0.080116| 0.0804880| 0.0816663| 0.0807580| 0.0812290| 0.133116|
|sum(x == value) | 0.198769| 0.2009445| 0.2045892| 0.2047285| 0.2066125| 0.216334|


|expr            |      min|       lq|     mean|   median|       uq|      max|
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|sum(x == value) | 2.481015| 2.496577| 2.505185| 2.535086| 2.543581| 1.625154|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1685359 90.1    2637877 140.9  2637877 140.9
Vcells 12588275 96.1   26708308 203.8 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |      min|       lq|      mean|    median|       uq|      max|
|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|
|count           | 0.703653| 0.706560| 0.7109473| 0.7077875| 0.712381| 0.821388|
|sum(x == value) | 1.982343| 2.040513| 2.1900612| 2.2978145| 2.307729| 2.343696|


|expr            |      min|       lq|     mean|   median|       uq|      max|
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|sum(x == value) | 2.817217| 2.887954| 3.080483| 3.246475| 3.239458| 2.853336|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1685371 90.1    2637877 140.9  2637877 140.9
Vcells 12588603 96.1   26708308 203.8 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |       min|        lq|      mean|   median|        uq|       max|
|:---------------|---------:|---------:|---------:|--------:|---------:|---------:|
|count           |  7.089032|  7.290433|  7.437074|  7.55869|  7.605915|  7.676448|
|sum(x == value) | 22.136071| 22.481291| 22.919665| 22.54498| 22.605355| 34.576869|


|expr            |     min|      lq|     mean|   median|       uq|     max|
|:---------------|-------:|-------:|--------:|--------:|--------:|-------:|
|count           | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.00000|
|sum(x == value) | 3.12258| 3.08367| 3.081812| 2.982657| 2.972076| 4.50428|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1685383 90.1    2637877 140.9  2637877 140.9
Vcells 12588611 96.1   26708308 203.8 46816319 357.2
> stats <- microbenchmark(count = count(x, value), `sum(x == value)` = sum(x == 
+     value), unit = "ms")
```

_Table: Benchmarking of count() and sum(x == value)() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr            |       min|        lq|      mean|    median|        uq|       max|
|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|count           |  75.89981|  75.99207|  76.08352|  76.02566|  76.09191|  77.20867|
|sum(x == value) | 214.01514| 219.40026| 224.35991| 220.10438| 224.70212| 500.11901|


|expr            |      min|       lq|     mean|   median|       uq|      max|
|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|count           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|sum(x == value) | 2.819706| 2.887147| 2.948863| 2.895133| 2.953036| 6.477498|
_Figure: Benchmarking of count() and sum(x == value)() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/count,double,n=10000000,benchmark.png)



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
Total processing time was 1.61 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('count')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:01:08 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



