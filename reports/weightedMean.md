





[matrixStats]: Benchmark report

---------------------------------------


# weightedMean() benchmarks

This report benchmark the performance of weightedMean() against alternative methods.

## Alternative methods

* stats::weighted.mean()
* stats:::weighted.mean.default()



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

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689656 90.3    2637877 140.9  2637877 140.9
Vcells 2037429 15.6   13256799 101.2 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.016164| 0.0168405| 0.0193240| 0.0174445| 0.0177325| 0.198286|
|3  |stats:::weighted.mean.default | 0.076411| 0.0785520| 0.0835915| 0.0814090| 0.0875565| 0.101308|
|2  |stats::weighted.mean          | 0.085287| 0.0886260| 0.0941860| 0.0911110| 0.0995260| 0.129529|


|   |expr                          |      min|      lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|-------:|--------:|--------:|--------:|---------:|
|1  |weightedMean                  | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |stats:::weighted.mean.default | 4.727233| 4.66447| 4.325778| 4.666743| 4.937629| 0.5109186|
|2  |stats::weighted.mean          | 5.276355| 5.26267| 4.874038| 5.222907| 5.612632| 0.6532433|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689735 90.3    2637877 140.9  2637877 140.9
Vcells 2047085 15.7    6787480  51.8 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|    median|        uq|      max|
|:--|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |weightedMean                  | 0.101913| 0.1036565| 0.1055717| 0.1045750| 0.1056455| 0.142410|
|3  |stats:::weighted.mean.default | 0.682909| 0.8130790| 0.9345610| 0.8983285| 0.9711885| 5.529674|
|2  |stats::weighted.mean          | 0.846552| 0.9876960| 1.0262766| 1.0324315| 1.0717365| 1.145368|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|  1.00000|
|3  |stats:::weighted.mean.default | 6.700902| 7.843975| 8.852381| 8.590280|  9.19290| 38.82925|
|2  |stats::weighted.mean          | 8.306615| 9.528549| 9.721132| 9.872642| 10.14465|  8.04275|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689747 90.3    2637877 140.9  2637877 140.9
Vcells 2137605 16.4    6787480  51.8 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |weightedMean                  | 0.961068| 0.968776| 0.9886469| 0.988775| 1.006571|  1.036673|
|3  |stats:::weighted.mean.default | 7.207261| 7.277611| 7.8118096| 7.311059| 7.365300| 12.604184|
|2  |stats::weighted.mean          | 7.928872| 8.206237| 8.7465036| 8.289889| 8.977873| 13.841687|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 7.499221| 7.512171| 7.901516| 7.394058| 7.317219| 12.15830|
|2  |stats::weighted.mean          | 8.250063| 8.470727| 8.846944| 8.383999| 8.919265| 13.35203|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689759 90.3    2637877 140.9  2637877 140.9
Vcells 3037613 23.2    6787480  51.8 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|     mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |weightedMean                  | 10.20027| 10.21691| 10.23124| 10.22263| 10.22817|  10.46382|
|3  |stats:::weighted.mean.default | 76.13620| 79.54250| 79.62170| 79.63752| 79.69020|  80.28059|
|2  |stats::weighted.mean          | 87.56209| 88.24393| 94.04080| 88.44904| 88.70384| 368.15022|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 7.464132| 7.785375| 7.782214| 7.790318| 7.791250|  7.67221|
|2  |stats::weighted.mean          | 8.584288| 8.637045| 9.191535| 8.652280| 8.672507| 35.18317|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on integer+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,integer,n=1000000,benchmark.png)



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

## Results

### n=1000 vector

```r
> x <- data[["n=1000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689771 90.3    2637877 140.9  2637877 140.9
Vcells 2594598 19.8   11038516  84.3 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr                          |      min|        lq|      mean|    median|        uq|      max|
|:-----------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|weightedMean                  | 0.015180| 0.0159495| 0.0166693| 0.0164380| 0.0166800| 0.044945|
|stats::weighted.mean          | 0.078432| 0.0805590| 0.0860432| 0.0820615| 0.0918995| 0.127128|
|stats:::weighted.mean.default | 0.068875| 0.0768270| 0.0827281| 0.0835050| 0.0878975| 0.106061|


|expr                          |      min|       lq|     mean|   median|       uq|      max|
|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|stats::weighted.mean          | 5.166798| 5.050879| 5.161790| 4.992183| 5.509562| 2.828524|
|stats:::weighted.mean.default | 4.537220| 4.816891| 4.962911| 5.079998| 5.269634| 2.359795|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000,benchmark.png)

### n=10000 vector

```r
> x <- data[["n=10000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689783 90.3    2637877 140.9  2637877 140.9
Vcells 2603606 19.9    8830812  67.4 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|       lq|      mean|   median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |weightedMean                  | 0.093309| 0.094231| 0.0964111| 0.094835| 0.0963815| 0.137800|
|3  |stats:::weighted.mean.default | 0.627373| 0.741498| 0.8379534| 0.786113| 0.8509140| 5.469795|
|2  |stats::weighted.mean          | 0.807336| 0.881211| 0.9316205| 0.922191| 0.9876770| 1.068978|


|   |expr                          |      min|       lq|     mean|   median|        uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 6.723606| 7.868939| 8.691465| 8.289271|  8.828603| 39.69372|
|2  |stats::weighted.mean          | 8.652284| 9.351604| 9.663005| 9.724163| 10.247579|  7.75746|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=10000,benchmark.png)

### n=100000 vector

```r
> x <- data[["n=100000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689795 90.3    2637877 140.9  2637877 140.9
Vcells 2693977 20.6    8830812  67.4 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |      min|        lq|      mean|   median|       uq|       max|
|:--|:-----------------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|1  |weightedMean                  | 0.880979| 0.8851415| 0.9031979| 0.899778| 0.916265|  0.956261|
|3  |stats:::weighted.mean.default | 6.739258| 6.9717165| 7.5368157| 7.127504| 7.514329| 12.229168|
|2  |stats::weighted.mean          | 7.584610| 7.8317465| 8.4077904| 7.999123| 8.535576| 13.697407|


|   |expr                          |      min|       lq|     mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 7.649737| 7.876386| 8.344590| 7.921402| 8.201043| 12.78853|
|2  |stats::weighted.mean          | 8.609297| 8.848016| 9.308913| 8.890108| 9.315620| 14.32392|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=100000,benchmark.png)

### n=1000000 vector

```r
> x <- data[["n=1000000"]]
> w <- runif(length(x))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1689807 90.3    2637877 140.9  2637877 140.9
Vcells 3594370 27.5    8830812  67.4 46816319 357.2
> stats <- microbenchmark(weightedMean = weightedMean(x, 
+     w = w, na.rm = FALSE), `stats::weighted.mean` = weighted.mean(x, 
+     w = w, na.rm = FALSE), `stats:::weighted.mean.default` = weighted.mean.default(x, 
+     w = w, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                          |       min|        lq|      mean|    median|        uq|        max|
|:--|:-----------------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |weightedMean                  |  9.530552|  9.562152|  9.578138|  9.575102|  9.587905|   9.653876|
|3  |stats:::weighted.mean.default | 71.208549| 75.286961| 97.924101| 75.712964| 76.175022| 355.375163|
|2  |stats::weighted.mean          | 82.631178| 83.687389| 95.296976| 84.236327| 84.563371| 363.779281|


|   |expr                          |      min|       lq|      mean|   median|       uq|      max|
|:--|:-----------------------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |weightedMean                  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.00000|
|3  |stats:::weighted.mean.default | 7.471608| 7.873433| 10.223710| 7.907275| 7.944908| 36.81166|
|2  |stats::weighted.mean          | 8.670136| 8.751941|  9.949426| 8.797433| 8.819797| 37.68220|
_Figure: Benchmarking of weightedMean(), stats::weighted.mean() and stats:::weighted.mean.default() on double+n=1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/weightedMean,double,n=1000000,benchmark.png)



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
Total processing time was 56.63 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('weightedMean')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:22:48 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



