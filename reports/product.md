





[matrixStats]: Benchmark report

---------------------------------------



# product() benchmarks

This report benchmark the performance of product() against alternative methods.

## Alternative methods

* product_R()
* prod()

where

```r
> product_R <- function(x, na.rm = FALSE, ...) {
+     if (length(x) == 0) 
+         return(0)
+     if (na.rm) {
+         x <- x[!is.na(x)]
+     }
+     if (is.integer(x) && any(x == 0)) 
+         return(0)
+     sign <- if (sum(x < 0)%%2 == 0) 
+         +1
+     else -1
+     x <- abs(x)
+     x <- log(x)
+     x <- sum(x, na.rm = FALSE)
+     x <- exp(x)
+     y <- sign * x
+     y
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
Ncells 1687859 90.2    2637877 140.9  2637877 140.9
Vcells 2590169 19.8   22725282 173.4 46816319 357.2
> stats <- microbenchmark(product = product(x, na.rm = FALSE), 
+     product_R = product_R(x, na.rm = FALSE), prod = prod(x, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|--------:|---------:|--------:|
|3  |prod      | 0.010247| 0.0104245| 0.0121634| 0.010606| 0.0116100| 0.022967|
|1  |product   | 0.092345| 0.0926960| 0.0939307| 0.093114| 0.0936195| 0.153113|
|2  |product_R | 0.136229| 0.1375660| 0.1410304| 0.138096| 0.1414505| 0.201783|


|   |expr      |       min|        lq|      mean|   median|        uq|      max|
|:--|:---------|---------:|---------:|---------:|--------:|---------:|--------:|
|3  |prod      |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000| 1.000000|
|1  |product   |  9.011906|  8.892129|  7.722428|  8.77937|  8.063695| 6.666652|
|2  |product_R | 13.294525| 13.196412| 11.594695| 13.02055| 12.183506| 8.785780|
_Figure: Benchmarking of product(), product_R() and prod() on n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687881 90.2    2637877 140.9  2637877 140.9
Vcells 2590542 19.8   11635344  88.8 46816319 357.2
> stats <- microbenchmark(product = product(x, na.rm = FALSE), 
+     product_R = product_R(x, na.rm = FALSE), prod = prod(x, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |prod      | 0.187703| 0.2230805| 0.2354544| 0.2327160| 0.2435945| 0.296682|
|1  |product   | 0.864035| 0.8671355| 0.8697765| 0.8683385| 0.8704815| 0.927015|
|2  |product_R | 1.247402| 1.2634200| 1.3642457| 1.3933860| 1.4316770| 1.458355|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |prod      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |product   | 4.603203| 3.887097| 3.694033| 3.731323| 3.573486| 3.124608|
|2  |product_R | 6.645616| 5.663516| 5.794096| 5.987495| 5.877296| 4.915549|
_Figure: Benchmarking of product(), product_R() and prod() on n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687893 90.2    2637877 140.9  2637877 140.9
Vcells 2591062 19.8    7446620  56.9 46816319 357.2
> stats <- microbenchmark(product = product(x, na.rm = FALSE), 
+     product_R = product_R(x, na.rm = FALSE), prod = prod(x, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |prod      |  1.317354|  1.461766|  2.117439|  2.425632|  2.537736|  2.638321|
|1  |product   |  8.652843|  8.677850|  8.692695|  8.686117|  8.708424|  8.784269|
|2  |product_R | 12.528198| 12.798035| 13.301005| 12.903412| 13.230385| 18.422173|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|3  |prod      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |product   | 6.568351| 5.936554| 4.105288| 3.580971| 3.431573| 3.329492|
|2  |product_R | 9.510123| 8.755191| 6.281649| 5.319609| 5.213461| 6.982537|
_Figure: Benchmarking of product(), product_R() and prod() on n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687905 90.2    2637877 140.9  2637877 140.9
Vcells 2591070 19.8    7446620  56.9 46816319 357.2
> stats <- microbenchmark(product = product(x, na.rm = FALSE), 
+     product_R = product_R(x, na.rm = FALSE), prod = prod(x, na.rm = FALSE), 
+     unit = "ms")
```

_Table: Benchmarking of product(), product_R() and prod() on n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------|---------:|---------:|---------:|---------:|---------:|---------:|
|3  |prod      |  13.12690|  13.27012|  13.38779|  13.37497|  13.49725|  13.69557|
|1  |product   |  86.46083|  86.58712|  86.73613|  86.72391|  86.84702|  87.17526|
|2  |product_R | 129.95070| 134.91249| 140.74270| 135.25429| 135.85634| 416.02123|


|   |expr      |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------|--------:|---------:|---------:|---------:|---------:|---------:|
|3  |prod      | 1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |product   | 6.586540|  6.524968|  6.478749|  6.484047|  6.434423|  6.365215|
|2  |product_R | 9.899576| 10.166635| 10.512766| 10.112496| 10.065482| 30.376331|
_Figure: Benchmarking of product(), product_R() and prod() on n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/product,n=1000000,benchmark.png)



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
Total processing time was 34.33 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('product')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:15:06 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



