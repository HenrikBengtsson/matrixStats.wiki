





[matrixStats]: Benchmark report

---------------------------------------



# varDiff() benchmarks

This report benchmark the performance of varDiff() against alternative methods.

## Alternative methods

* N/A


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
> data <- data[1:4]
```

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |diff    | 0.090459| 0.0948755| 0.0979592| 0.0968585| 0.0988090| 0.136820|
|2  |var     | 0.101142| 0.1031165| 0.1050502| 0.1039745| 0.1052300| 0.131306|
|1  |varDiff | 0.129536| 0.1313525| 0.1377579| 0.1327810| 0.1343845| 0.536568|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |var     | 1.118098| 1.086861| 1.072387| 1.073468| 1.064984| 0.9596989|
|1  |varDiff | 1.431986| 1.384472| 1.406278| 1.370876| 1.360043| 3.9217074|
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |diff    | 0.758572| 0.8284970| 0.8742402| 0.8410855| 0.9661790| 1.005226|
|1  |varDiff | 0.667430| 0.7998350| 0.8508989| 0.8649650| 0.8988485| 1.010107|
|2  |var     | 0.882915| 0.9506385| 0.9844318| 0.9851195| 1.0189595| 1.102715|


|   |expr    |       min|        lq|     mean|   median|        uq|      max|
|:--|:-------|---------:|---------:|--------:|--------:|---------:|--------:|
|3  |diff    | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |varDiff | 0.8798506| 0.9654048| 0.973301| 1.028391| 0.9303126| 1.004856|
|2  |var     | 1.1639172| 1.1474254| 1.126043| 1.171248| 1.0546281| 1.096982|
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |varDiff | 6.163695| 6.399348| 7.527654| 7.329861|  8.077143| 13.02712|
|3  |diff    | 7.359053| 7.804513| 8.222739| 7.935641|  8.247901| 13.12025|
|2  |var     | 6.140097| 6.518941| 9.058903| 9.996984| 10.145910| 14.41489|


|   |expr    |       min|       lq|     mean|   median|       uq|      max|
|:--|:-------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |diff    | 1.1939353| 1.219579| 1.092337| 1.082645| 1.021141| 1.007149|
|2  |var     | 0.9961715| 1.018688| 1.203416| 1.363871| 1.256126| 1.106529|
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|varDiff | 62.63641| 66.85156| 81.45533| 70.51809| 74.50279| 355.4862|
|var     | 63.17717| 70.02744| 79.99642| 77.40661| 81.77495| 370.9408|
|diff    | 74.19517| 79.56866| 87.19001| 81.51985| 83.70326| 362.9392|


|expr    |      min|       lq|      mean|   median|       uq|      max|
|:-------|--------:|--------:|---------:|--------:|--------:|--------:|
|varDiff | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|
|var     | 1.008633| 1.047506| 0.9820894| 1.097684| 1.097609| 1.043475|
|diff    | 1.184537| 1.190229| 1.0704028| 1.156013| 1.123492| 1.020966|
_Figure: Benchmarking of varDiff(), var() and diff() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,integer,n=1000000,benchmark.png)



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
> data <- data[1:4]
```

### Results

### n=1000 vector

#### All elements
```r
> x <- data[["n=1000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |diff    | 0.075611| 0.0803420| 0.0825628| 0.0820310| 0.0834650| 0.123424|
|2  |var     | 0.086439| 0.0875645| 0.0886440| 0.0882435| 0.0895275| 0.093613|
|1  |varDiff | 0.106699| 0.1084685| 0.1112156| 0.1097430| 0.1110070| 0.212163|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|3  |diff    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |var     | 1.143207| 1.089897| 1.073655| 1.075734| 1.072635| 0.7584667|
|1  |varDiff | 1.411157| 1.350085| 1.347042| 1.337824| 1.329983| 1.7189769|
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=1000,benchmark.png)

### n=10000 vector

#### All elements
```r
> x <- data[["n=10000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |varDiff | 0.495276| 0.5955410| 0.6417067| 0.6402245| 0.7025370| 0.799809|
|3  |diff    | 0.610111| 0.6690595| 0.6762016| 0.6785685| 0.6868250| 0.725172|
|2  |var     | 0.719840| 0.7864280| 0.8271823| 0.8288205| 0.8567645| 0.943904|


|   |expr    |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |varDiff | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|3  |diff    | 1.231861| 1.123448| 1.053755| 1.059891| 0.9776353| 0.9066815|
|2  |var     | 1.453412| 1.320527| 1.289035| 1.294578| 1.2195294| 1.1801618|
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=10000,benchmark.png)

### n=100000 vector

#### All elements
```r
> x <- data[["n=100000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |varDiff | 4.524096| 4.699252| 5.646903| 5.642353| 6.284700| 11.01792|
|3  |diff    | 5.978306| 6.419454| 6.909220| 6.566156| 6.847103| 11.45841|
|2  |var     | 8.283884| 8.630169| 8.731304| 8.752463| 8.823827|  9.00639|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |varDiff | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |diff    | 1.321437| 1.366059| 1.223541| 1.163727| 1.089488| 1.0399800|
|2  |var     | 1.831058| 1.836498| 1.546211| 1.551208| 1.404017| 0.8174314|
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=100000,benchmark.png)

### n=1000000 vector

#### All elements
```r
> x <- data[["n=1000000"]]
> stats <- microbenchmark(varDiff = varDiff(x), var = var(x), 
+     diff = diff(x), unit = "ms")
```

_Table: Benchmarking of varDiff(), var() and diff() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|     mean|   median|       uq|       max|
|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|varDiff | 46.36143| 49.82919| 67.23849| 52.75229| 57.48116| 341.34102|
|var     | 57.83120| 62.76966| 63.13541| 63.38159| 63.70811|  65.17006|
|diff    | 61.75373| 68.69362| 90.56887| 70.98807| 74.20941| 356.33992|


|expr    |      min|       lq|      mean|   median|       uq|       max|
|:-------|--------:|--------:|---------:|--------:|--------:|---------:|
|varDiff | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|var     | 1.247399| 1.259697| 0.9389772| 1.201494| 1.108330| 0.1909236|
|diff    | 1.332007| 1.378582| 1.3469795| 1.345687| 1.291022| 1.0439411|
_Figure: Benchmarking of varDiff(), var() and diff() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/varDiff,double,n=1000000,benchmark.png)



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
Total processing time was 1.06 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('varDiff')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:21:48 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



