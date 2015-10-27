





[matrixStats]: Benchmark report

---------------------------------------



# anyMissing() benchmarks

This report benchmark the performance of anyMissing() against alternative methods.

## Alternative methods

* anyNA()
* any() + is.na()

as below

```r
> any_is.na <- function(x) {
+     any(is.na(x))
+ }
```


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
Ncells  605745 32.4    1168576  62.5  1168576  62.5
Vcells 6254366 47.8   32882847 250.9 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |anyNA      | 0.003955| 0.004110| 0.0043156| 0.004266| 0.004325| 0.012039|
|1  |anyMissing | 0.007786| 0.007951| 0.0098966| 0.008047| 0.008171| 0.185839|
|3  |any_is.na  | 0.013034| 0.016760| 0.0169797| 0.016969| 0.017173| 0.025923|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |anyMissing | 1.968647| 1.934550| 2.293222| 1.886310| 1.889249| 15.436415|
|3  |any_is.na  | 3.295575| 4.077859| 3.934518| 3.977731| 3.970636|  2.153252|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  604768 32.3    1168576  62.5  1168576  62.5
Vcells 6251629 47.7   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |anyNA      | 0.037536| 0.0378275| 0.0382259| 0.0379080| 0.038029| 0.050297|
|1  |anyMissing | 0.040525| 0.0408670| 0.0415596| 0.0410485| 0.041320| 0.075470|
|3  |any_is.na  | 0.140502| 0.1434280| 0.1442805| 0.1438930| 0.144755| 0.148079|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.079630| 1.080352| 1.087210| 1.082845| 1.086539| 1.500487|
|3  |any_is.na  | 3.743127| 3.791633| 3.774412| 3.795848| 3.806437| 2.944092|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  604780 32.3    1168576  62.5  1168576  62.5
Vcells 6252149 47.8   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|   median|        uq|      max|
|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|anyMissing | 0.367681| 0.3690505| 0.3715563| 0.371083| 0.3725190| 0.395545|
|anyNA      | 0.372359| 0.3731850| 0.3747536| 0.373556| 0.3759945| 0.389617|
|any_is.na  | 1.406103| 1.4195635| 1.5640468| 1.629817| 1.6373045| 1.659347|


|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|anyNA      | 1.012723| 1.011203| 1.008605| 1.006664| 1.009330| 0.9850131|
|any_is.na  | 3.824247| 3.846529| 4.209447| 4.392054| 4.395224| 4.1950903|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  604792 32.3    1168576  62.5  1168576  62.5
Vcells 6252157 47.8   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|anyMissing |  3.685303|  3.697773|  3.749637|  3.712810|  3.834513|  3.918167|
|anyNA      |  3.762735|  3.769678|  3.825880|  3.774405|  3.915920|  4.225814|
|any_is.na  | 14.238888| 15.889860| 16.049299| 15.943616| 15.986978| 21.888400|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|anyNA      | 1.021011| 1.019446| 1.020334| 1.016590| 1.021230| 1.078518|
|any_is.na  | 3.863695| 4.297142| 4.280228| 4.294218| 4.169233| 5.586388|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  604804 32.4    1168576  62.5  1168576  62.5
Vcells 6252165 47.8   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|anyMissing |  38.69411|  38.73624|  38.78004|  38.75000|  38.78068|  39.09473|
|anyNA      |  39.62130|  39.67109|  39.71705|  39.69595|  39.71658|  40.06478|
|any_is.na  | 131.91327| 153.20187| 154.26577| 153.86117| 156.60135| 157.27403|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|anyNA      | 1.023962| 1.024134| 1.024162| 1.024411| 1.024133| 1.024813|
|any_is.na  | 3.409131| 3.955001| 3.977968| 3.970610| 4.038128| 4.022896|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n=10000000,benchmark.png)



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
Ncells   604825 32.4    1168576  62.5  1168576  62.5
Vcells 11807894 90.1   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.006097| 0.0062535| 0.0064727| 0.0063555| 0.0064125| 0.013731|
|1  |anyMissing | 0.009460| 0.0096720| 0.0101638| 0.0097935| 0.0099720| 0.038860|
|3  |any_is.na  | 0.014496| 0.0150095| 0.0152652| 0.0152215| 0.0154010| 0.019758|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.551583| 1.546654| 1.570248| 1.540949| 1.555088| 2.830093|
|3  |any_is.na  | 2.377563| 2.400176| 2.358388| 2.395012| 2.401715| 1.438934|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   604828 32.4    1168576  62.5  1168576  62.5
Vcells 11808167 90.1   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.056362| 0.0565790| 0.0569307| 0.0567005| 0.0568255| 0.060048|
|1  |anyMissing | 0.056719| 0.0571775| 0.0579683| 0.0574965| 0.0576945| 0.098933|
|3  |any_is.na  | 0.125405| 0.1370995| 0.1389188| 0.1399465| 0.1417000| 0.148246|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.006334| 1.010578| 1.018225| 1.014039| 1.015292| 1.647565|
|3  |any_is.na  | 2.224992| 2.423152| 2.440138| 2.468170| 2.493599| 2.468792|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   604840 32.4    1168576  62.5  1168576  62.5
Vcells 11808479 90.1   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |      min|        lq|      mean|    median|        uq|      max|
|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|anyMissing | 0.529370| 0.5327775| 0.5364827| 0.5345030| 0.5376430| 0.561196|
|anyNA      | 0.559918| 0.5611640| 0.5642842| 0.5637275| 0.5644015| 0.577524|
|any_is.na  | 1.313502| 1.4327490| 1.5195126| 1.5562680| 1.5866445| 1.642839|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|anyNA      | 1.057706| 1.053280| 1.051822| 1.054676| 1.049770| 1.029095|
|any_is.na  | 2.481255| 2.689207| 2.832361| 2.911617| 2.951112| 2.927389|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   604852 32.4    1168576  62.5  1168576  62.5
Vcells 11808487 90.1   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|anyMissing |  5.382111|  5.489374|  5.683715|  5.665377|  5.843126|  9.830611|
|anyNA      |  5.708863|  5.764746|  5.933208|  5.921566|  6.130256|  6.169823|
|any_is.na  | 14.283415| 15.580914| 15.855705| 15.683110| 15.751363| 19.963178|


|expr       |      min|       lq|     mean|   median|       uq|       max|
|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|anyNA      | 1.060711| 1.050165| 1.043896| 1.045220| 1.049140| 0.6276134|
|any_is.na  | 2.653869| 2.838377| 2.789673| 2.768238| 2.695708| 2.0307159|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=1000000,benchmark.png)

### n=10000000 vector

```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells   604864 32.4    1168576  62.5  1168576  62.5
Vcells 11808871 90.1   21045021 160.6 46816319 357.2
> stats <- microbenchmark(anyMissing = anyMissing(x), 
+     anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr       |       min|        lq|      mean|    median|        uq|       max|
|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|anyMissing |  57.97288|  58.26630|  58.40863|  58.30013|  58.34887|  60.32199|
|anyNA      |  61.02927|  61.36717|  61.48146|  61.39509|  61.46187|  63.31510|
|any_is.na  | 149.59811| 149.99572| 153.53697| 153.38062| 153.77889| 252.66181|


|expr       |      min|       lq|     mean|   median|       uq|      max|
|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|anyNA      | 1.052721| 1.053219| 1.052609| 1.053087| 1.053351| 1.049619|
|any_is.na  | 2.580484| 2.574314| 2.628669| 2.630879| 2.635508| 4.188552|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n=10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n=10000000,benchmark.png)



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
Total processing time was 1.09 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('anyMissing')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:26:02 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



