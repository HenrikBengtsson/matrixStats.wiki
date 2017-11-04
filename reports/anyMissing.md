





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
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1529981  81.8    2637877 140.9  2637877 140.9
Vcells 18622747 142.1   41025809 313.1 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.000882| 0.0009010| 0.0009968| 0.0009095| 0.0009160| 0.008640|
|1  |anyMissing | 0.000928| 0.0009800| 0.0278376| 0.0010500| 0.0011830| 2.665663|
|3  |any_is.na  | 0.002725| 0.0029025| 0.0031614| 0.0030025| 0.0031305| 0.013688|


|   |expr       |      min|       lq|      mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|----------:|
|2  |anyNA      | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|   1.000000|
|1  |anyMissing | 1.052154| 1.087680| 27.926976| 1.154481| 1.291485| 308.525810|
|3  |any_is.na  | 3.089569| 3.221421|  3.171599| 3.301264| 3.417576|   1.584259|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1527245 81.6    2637877 140.9  2637877 140.9
Vcells 7504806 57.3   32820647 250.5 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing | 0.004425| 0.0047385| 0.0060584| 0.0049030| 0.0060565| 0.012806|
|2  |anyNA      | 0.007658| 0.0079655| 0.0098948| 0.0082935| 0.0116355| 0.021249|
|3  |any_is.na  | 0.020354| 0.0214460| 0.0287390| 0.0257210| 0.0369165| 0.050695|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyNA      | 1.730622| 1.681017| 1.633241| 1.691515| 1.921159| 1.659300|
|3  |any_is.na  | 4.599774| 4.525905| 4.743693| 5.245972| 6.095352| 3.958691|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1527281 81.6    2637877 140.9  2637877 140.9
Vcells 7505342 57.3   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |anyMissing | 0.035572| 0.0372610| 0.0388413| 0.0383420| 0.039446| 0.054098|
|2  |anyNA      | 0.069399| 0.0719295| 0.0738430| 0.0721590| 0.074707| 0.088569|
|3  |any_is.na  | 0.202868| 0.2784200| 0.2807060| 0.2841995| 0.289032| 0.317507|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyNA      | 1.950945| 1.930423| 1.901148| 1.881983| 1.893906| 1.637196|
|3  |any_is.na  | 5.703025| 7.472156| 7.227003| 7.412224| 7.327283| 5.869108|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1527317 81.6    2637877 140.9  2637877 140.9
Vcells 7505366 57.3   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |anyMissing | 0.312375| 0.3642695| 0.3915494| 0.3897515| 0.409143| 0.722287|
|2  |anyNA      | 0.593295| 0.6269335| 0.6833237| 0.6585495| 0.699614| 1.184700|
|3  |any_is.na  | 2.042917| 2.0980380| 2.3596899| 2.1760875| 2.375150| 6.380867|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyNA      | 1.899304| 1.721070| 1.745179| 1.689665| 1.709950| 1.640207|
|3  |any_is.na  | 6.539950| 5.759576| 6.026545| 5.583269| 5.805182| 8.834254|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1527353 81.6    2637877 140.9  2637877 140.9
Vcells 7505390 57.3   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |anyMissing |  3.557065|  3.728149|  3.970643|  3.858694|  4.093835|   5.625953|
|2  |anyNA      |  6.095310|  6.294793|  6.807676|  6.631347|  7.305679|   9.878486|
|3  |any_is.na  | 20.151918| 22.526863| 28.677643| 31.576833| 32.295414| 139.103421|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |anyMissing | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |anyNA      | 1.713578| 1.688450| 1.714502| 1.718547| 1.784556|  1.755878|
|3  |any_is.na  | 5.665322| 6.042371| 7.222418| 8.183297| 7.888791| 24.725308|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on integer+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,integer,n = 10000000,benchmark.png)



## Data type "double"
### Data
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
> data <- rvectors(mode = mode)
```

### Results

### n = 1000 vector

```r
> x <- data[["n = 1000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1527398 81.6    2637877 140.9  2637877 140.9
Vcells 13061389 99.7   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.000956| 0.0009805| 0.0010182| 0.0009965| 0.0010270| 0.002532|
|1  |anyMissing | 0.001415| 0.0014905| 0.0016454| 0.0015535| 0.0016150| 0.009405|
|3  |any_is.na  | 0.002916| 0.0030480| 0.0032145| 0.0031120| 0.0032635| 0.007521|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.480125| 1.520143| 1.615966| 1.558956| 1.572541| 3.714455|
|3  |any_is.na  | 3.050209| 3.108618| 3.157024| 3.122930| 3.177702| 2.970379|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1527425 81.6    2637877 140.9  2637877 140.9
Vcells 13061398 99.7   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.007908| 0.0082055| 0.0083444| 0.0082885| 0.0085605| 0.012004|
|1  |anyMissing | 0.008434| 0.0087890| 0.0090429| 0.0089115| 0.0091405| 0.016760|
|3  |any_is.na  | 0.020449| 0.0212205| 0.0222123| 0.0215080| 0.0225690| 0.034730|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |anyMissing | 1.066515| 1.071111| 1.083712| 1.075164| 1.067753| 1.396201|
|3  |any_is.na  | 2.585862| 2.586131| 2.661941| 2.594921| 2.636411| 2.893202|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1527461 81.6    2637877 140.9  2637877 140.9
Vcells 13061726 99.7   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.071883| 0.0720180| 0.0795329| 0.0744880| 0.0766620| 0.214100|
|1  |anyMissing | 0.072647| 0.0735205| 0.0811717| 0.0762645| 0.0808100| 0.177888|
|3  |any_is.na  | 0.197191| 0.2797265| 0.2837340| 0.2869585| 0.2914355| 0.405188|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |anyMissing | 1.010628| 1.020863| 1.020605| 1.023850| 1.054108| 0.8308641|
|3  |any_is.na  | 2.743222| 3.884119| 3.567505| 3.852412| 3.801564| 1.8925175|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1527497 81.6    2637877 140.9  2637877 140.9
Vcells 13062110 99.7   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |anyNA      | 0.758294| 0.776732| 0.8047122| 0.7823405| 0.8007775| 1.301500|
|1  |anyMissing | 0.768094| 0.784083| 0.7977837| 0.7900625| 0.7981300| 0.971913|
|3  |any_is.na  | 2.240154| 4.040665| 4.0915730| 4.0773565| 4.1441370| 7.087883|


|   |expr       |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|1  |anyMissing | 1.012924| 1.009464| 0.991390| 1.009870| 0.9966938| 0.7467637|
|3  |any_is.na  | 2.954203| 5.202135| 5.084517| 5.211742| 5.1751417| 5.4459339|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1527533 81.6    2637877 140.9  2637877 140.9
Vcells 13062134 99.7   21005213 160.3 53044221 404.7
> stats <- microbenchmark(anyMissing = anyMissing(x), anyNA = anyNA(x), any_is.na = any_is.na(x), unit = "ms")
```

_Table: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |anyNA      |  6.743067|  7.521997|  7.765805|  7.784420|  7.942620|   9.895887|
|1  |anyMissing |  6.888724|  7.824491|  7.896485|  7.890821|  7.989178|   9.706346|
|3  |any_is.na  | 48.491791| 50.684041| 55.187501| 54.992310| 56.836981| 175.861262|


|   |expr       |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |anyNA      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |anyMissing | 1.021601| 1.040215| 1.016828| 1.013669| 1.005862|  0.9808465|
|3  |any_is.na  | 7.191355| 6.738110| 7.106475| 7.064407| 7.155949| 17.7711469|
_Figure: Benchmarking of anyMissing(), anyNA() and any_is.na() on double+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing,double,n = 10000000,benchmark.png)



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
 [1] Rcpp_0.12.13      compiler_3.4.2    plyr_1.8.4        highr_0.6.1       base64enc_0.1-4   tools_3.4.2      
 [7] digest_0.6.12     tibble_1.3.4      gtable_0.2.0      R.cache_0.12.0    lattice_0.20-35   rlang_0.1.2      
[13] Matrix_1.2-11     mvtnorm_1.0-6     R.rsp_0.41.0-9000 grid_3.4.2        prompt_1.0.0      survival_2.41-3  
[19] multcomp_1.4-7    TH.data_1.0-8     scales_0.5.0      clisymbols_1.2.0  codetools_0.2-15  splines_3.4.2    
[25] MASS_7.3-47       mime_0.5.1        memuse_3.0-1      colorspace_1.3-2  labeling_0.3      sandwich_2.4-0   
[31] lazyeval_0.2.1    munsell_0.4.3     markdown_0.8.1    crayon_1.3.4      Cairo_1.5-9       zoo_1.8-0        
```
Total processing time was 17.29 secs.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:02:38 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



