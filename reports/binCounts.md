





[matrixStats]: Benchmark report

---------------------------------------



# binCounts() benchmarks

This report benchmark the performance of binCounts() against alternative methods.

## Alternative methods

* hist()

as below

```r
> hist <- graphics::hist
> binCounts_hist <- function(x, bx, right = FALSE, ...) {
+     hist(x, breaks = bx, right = right, include.lowest = TRUE, 
+         plot = FALSE)$counts
+ }
```


## Data type "integer"

### Non-sorted simulated data
```r
> set.seed(48879)
> nx <- 1e+05
> xmax <- 0.01 * nx
> x <- runif(nx, min = 0, max = xmax)
> storage.mode(x) <- mode
> str(x)
 int [1:100000] 722 285 591 3 349 509 216 91 150 383 ...
> nb <- 10000
> bx <- seq(from = 0, to = xmax, length.out = nb + 1)
> bx <- c(-1, bx, xmax + 1)
```

### Results


```r
> gc()
         used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 605211 32.4    1168576  62.5  1168576  62.5
Vcells 756925  5.8   16213776 123.8 46816319 357.2
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), 
+     hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|binCounts | 19.24327| 19.38050| 19.71904| 19.47438| 19.55167| 23.41102|
|hist      | 32.24074| 32.47171| 33.00446| 32.58628| 32.72777| 37.60600|


|expr      |     min|       lq|     mean|  median|       uq|      max|
|:---------|-------:|--------:|--------:|-------:|--------:|--------:|
|binCounts | 1.00000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|hist      | 1.67543| 1.675483| 1.673736| 1.67329| 1.673911| 1.606337|
_Figure: Benchmarking of binCounts() and hist() on integer+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,integer,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606245 32.4    1168576 62.5  1168576  62.5
Vcells 758756  5.8   10376816 79.2 46816319 357.2
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), 
+     hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on integer+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|binCounts | 13.14904| 13.27273| 13.72105| 13.36259| 13.44362| 18.21786|
|hist      | 21.43092| 21.65412| 22.07303| 21.76919| 21.90992| 26.16332|


|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|binCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|hist      | 1.629846| 1.631474| 1.608699| 1.629114| 1.629763| 1.436136|
_Figure: Benchmarking of binCounts() and hist() on integer+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,integer,sorted,benchmark.png)




## Data type "double"

### Non-sorted simulated data
```r
> set.seed(48879)
> nx <- 1e+05
> xmax <- 0.01 * nx
> x <- runif(nx, min = 0, max = xmax)
> storage.mode(x) <- mode
> str(x)
 num [1:100000] 722.11 285.54 591.33 3.42 349.14 ...
> nb <- 10000
> bx <- seq(from = 0, to = xmax, length.out = nb + 1)
> bx <- c(-1, bx, xmax + 1)
```

### Results


```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606257 32.4    1168576 62.5  1168576  62.5
Vcells 808764  6.2    6641161 50.7 46816319 357.2
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), 
+     hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+unsorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|      max|
|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|binCounts | 24.25512| 24.38544| 24.91862| 24.45305| 24.52323| 29.81286|
|hist      | 30.85763| 31.04594| 31.69487| 31.16901| 31.29731| 35.37683|


|expr      |      min|       lq|     mean|   median|       uq|     max|
|:---------|--------:|--------:|--------:|--------:|--------:|-------:|
|binCounts | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|hist      | 1.272211| 1.273134| 1.271935| 1.274647| 1.276231| 1.18663|
_Figure: Benchmarking of binCounts() and hist() on double+unsorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,double,unsorted,benchmark.png)



### Sorted simulated data
```r
> x <- sort(x)
```
```r
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 606272 32.4    1168576 62.5  1168576  62.5
Vcells 809286  6.2    4250342 32.5 46816319 357.2
> stats <- microbenchmark(binCounts = binCounts(x, bx = bx), 
+     hist = binCounts_hist(x, bx = bx), unit = "ms")
```

_Table: Benchmarking of binCounts() and hist() on double+sorted data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr      |      min|       lq|     mean|   median|       uq|       max|
|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|binCounts | 11.01164| 11.13234| 12.07158| 11.16639| 12.88168|  14.98718|
|hist      | 20.64133| 20.85055| 22.73852| 20.96957| 21.19093| 126.01049|


|expr      |    min|      lq|     mean|   median|       uq|      max|
|:---------|------:|-------:|--------:|--------:|--------:|--------:|
|binCounts | 1.0000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|hist      | 1.8745| 1.87297| 1.883642| 1.877919| 1.645044| 8.407884|
_Figure: Benchmarking of binCounts() and hist() on double+sorted data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/binCounts,double,sorted,benchmark.png)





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
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 20.99 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('binCounts')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:26:26 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



