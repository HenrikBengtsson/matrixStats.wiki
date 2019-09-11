




[matrixStats]: Benchmark report

---------------------------------------



# anyMissing() benchmarks on subsetted computation

This report benchmark the performance of anyMissing() on subsetted computation.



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  855707 45.7    1673117  89.4  1673117  89.4
Vcells 6986095 53.3   22474402 171.5 16995259 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.000785| 0.0008020| 0.0008403| 0.0008130| 0.0008325| 0.001387|
|2  |anyMissing(x, idxs) | 0.001398| 0.0014265| 0.0014804| 0.0014450| 0.0014710| 0.002197|
|3  |anyMissing(x[idxs]) | 0.002159| 0.0022560| 0.0025638| 0.0023125| 0.0023965| 0.024788|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |anyMissing(x, idxs) | 1.780892| 1.778678| 1.761656| 1.777368| 1.766967|  1.583994|
|3  |anyMissing(x[idxs]) | 2.750319| 2.812968| 3.050848| 2.844403| 2.878679| 17.871665|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1233753 65.9    2095842 112.0  2095842 112.0
Vcells 7438205 56.8   22474402 171.5 16995259 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.004134| 0.0042260| 0.0053551| 0.0042830| 0.0046915| 0.027961|
|2  |anyMissing(x, idxs) | 0.009744| 0.0098605| 0.0126861| 0.0099685| 0.0114140| 0.052339|
|3  |anyMissing(x[idxs]) | 0.015487| 0.0158435| 0.0195378| 0.0160780| 0.0183390| 0.067031|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 2.357039| 2.333294| 2.368980| 2.327457| 2.432911| 1.871857|
|3  |anyMissing(x[idxs]) | 3.746251| 3.749054| 3.648449| 3.753911| 3.908984| 2.397303|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1239870 66.3    2095842 112.0  2095842 112.0
Vcells 7536816 57.6   22474402 171.5 16995259 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.036902| 0.0396225| 0.0442139| 0.040472| 0.0441400| 0.113740|
|2  |anyMissing(x, idxs) | 0.119095| 0.1228260| 0.1356522| 0.129411| 0.1345095| 0.299646|
|3  |anyMissing(x[idxs]) | 0.252482| 0.2671060| 0.2921350| 0.280242| 0.3013340| 0.530321|


|   |expr                |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 3.227332| 3.099905| 3.06809| 3.197544| 3.047338| 2.634482|
|3  |anyMissing(x[idxs]) | 6.841960| 6.741271| 6.60731| 6.924343| 6.826778| 4.662572|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1239942 66.3    2095842 112.0  2095842 112.0
Vcells 8166864 62.4   22474402 171.5 16995259 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      | 0.469076| 0.5230465| 0.5899651| 0.5673015| 0.6089375|  1.252333|
|2  |anyMissing(x, idxs) | 1.967129| 2.6874185| 3.6786470| 2.9488185| 4.0657025| 11.540156|
|3  |anyMissing(x[idxs]) | 3.992406| 4.9302160| 6.4853351| 5.4398530| 7.9690755| 12.539053|


|   |expr                |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000|  1.000000| 1.000000|  1.000000|  1.000000|
|2  |anyMissing(x, idxs) | 4.193625| 5.138011|  6.235364| 5.197974|  6.676716|  9.214926|
|3  |anyMissing(x[idxs]) | 8.511214| 9.425961| 10.992743| 9.588998| 13.086853| 10.012555|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1240014  66.3    2095842 112.0  2095842 112.0
Vcells 14467118 110.4   27049282 206.4 22168993 169.2
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |        min|        lq|       mean|    median|        uq|       max|
|:--|:-------------------|----------:|---------:|----------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |   5.898014|   7.45714|   9.104654|   8.55727|  10.97985|  13.60283|
|2  |anyMissing(x, idxs) |  93.159845| 118.40781| 126.926948| 126.41276| 135.26699| 162.50638|
|3  |anyMissing(x[idxs]) | 132.370849| 143.66531| 150.894754| 147.44141| 156.75980| 267.51159|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x, idxs) | 15.79512| 15.87845| 13.94089| 14.77256| 12.31957| 11.94651|
|3  |anyMissing(x[idxs]) | 22.44329| 19.26547| 16.57337| 17.22996| 14.27705| 19.66588|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 10000000,benchmark.png)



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
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240095 66.3    2095842 112.0  2095842  112
Vcells 13023983 99.4   32539138 248.3 32372697  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.000783| 0.0008010| 0.0008550| 0.0008180| 0.0008410| 0.002389|
|2  |anyMissing(x, idxs) | 0.001404| 0.0014460| 0.0015002| 0.0014615| 0.0014875| 0.002602|
|3  |anyMissing(x[idxs]) | 0.002308| 0.0024665| 0.0030230| 0.0025165| 0.0027150| 0.031011|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |anyMissing(x, idxs) | 1.793103| 1.805243| 1.754769| 1.786675| 1.768728|  1.089159|
|3  |anyMissing(x[idxs]) | 2.947637| 3.079276| 3.535833| 3.076406| 3.228300| 12.980745|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240158 66.3    2095842 112.0  2095842  112
Vcells 13033772 99.5   32539138 248.3 32372697  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |anyMissing_x_S      | 0.004144| 0.0042455| 0.0045303| 0.0043145| 0.004391| 0.008037|
|2  |anyMissing(x, idxs) | 0.010678| 0.0108225| 0.0116655| 0.0109540| 0.011110| 0.027220|
|3  |anyMissing(x[idxs]) | 0.017145| 0.0174955| 0.0195008| 0.0176780| 0.018117| 0.049853|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 2.576738| 2.549170| 2.574996| 2.538880| 2.530175| 3.386836|
|3  |anyMissing(x[idxs]) | 4.137307| 4.120952| 4.304511| 4.097346| 4.125939| 6.202936|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240230  66.3    2095842 112.0  2095842  112
Vcells 13128686 100.2   32539138 248.3 32372697  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.040484| 0.0487605| 0.0705684| 0.0589055| 0.0853435| 0.223508|
|2  |anyMissing(x, idxs) | 0.151129| 0.1724625| 0.2368914| 0.1877465| 0.2729875| 0.574320|
|3  |anyMissing(x[idxs]) | 0.296074| 0.4040095| 0.5129954| 0.4459635| 0.5606260| 1.387696|


|   |expr                |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 3.733055| 3.53693| 3.356902| 3.187249| 3.198691| 2.569573|
|3  |anyMissing(x[idxs]) | 7.313358| 8.28559| 7.269474| 7.570830| 6.569053| 6.208708|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240302  66.3    2095842 112.0  2095842  112
Vcells 14073734 107.4   32539138 248.3 32372697  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |      min|       lq|       mean|     median|         uq|       max|
|:--|:-------------------|--------:|--------:|----------:|----------:|----------:|---------:|
|1  |anyMissing_x_S      | 0.561716| 0.659326|  0.8064513|  0.7046135|  0.8389515|  1.717823|
|2  |anyMissing(x, idxs) | 4.737947| 5.492114|  7.5497514|  7.3120925|  9.1730455| 13.721374|
|3  |anyMissing(x[idxs]) | 6.632717| 9.928527| 12.5413105| 11.5595085| 13.8618750| 32.380847|


|   |expr                |       min|        lq|      mean|   median|       uq|       max|
|:--|:-------------------|---------:|---------:|---------:|--------:|--------:|---------:|
|1  |anyMissing_x_S      |  1.000000|  1.000000|  1.000000|  1.00000|  1.00000|  1.000000|
|2  |anyMissing(x, idxs) |  8.434773|  8.329891|  9.361696| 10.37745| 10.93394|  7.987653|
|3  |anyMissing(x[idxs]) | 11.807955| 15.058601| 15.551232| 16.40546| 16.52286| 18.849932|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240374  66.3    2095842 112.0  2095842  112
Vcells 23524216 179.5   39126965 298.6 32372697  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                |        min|         lq|       mean|     median|        uq|       max|
|:--|:-------------------|----------:|----------:|----------:|----------:|---------:|---------:|
|1  |anyMissing_x_S      |   6.141346|   7.350784|   9.481605|   8.724296|  12.08842|  13.83788|
|2  |anyMissing(x, idxs) |  93.862543| 137.157790| 150.734626| 151.893822| 161.05542| 205.15416|
|3  |anyMissing(x[idxs]) | 156.333771| 171.633420| 182.609146| 178.342806| 187.98348| 297.67488|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x, idxs) | 15.28371| 18.65893| 15.89758| 17.41044| 13.32311| 14.82555|
|3  |anyMissing(x[idxs]) | 25.45595| 23.34899| 19.25931| 20.44208| 15.55071| 21.51159|

_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 10000000,benchmark.png)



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
 [1] Rcpp_1.0.2        highr_0.8         pillar_1.4.2      compiler_3.6.1   
 [5] base64enc_0.1-3   tools_3.6.1       digest_0.6.20     tibble_2.1.3     
 [9] gtable_0.3.0      R.cache_0.13.0    lattice_0.20-38   pkgconfig_2.0.2  
[13] rlang_0.4.0       Matrix_1.2-17     mvtnorm_1.0-11    xfun_0.9         
[17] R.rsp_0.43.1      withr_2.1.2       dplyr_0.8.3       rappdirs_0.3.1   
[21] grid_3.6.1        tidyselect_0.2.5  glue_1.3.1        R6_2.4.0         
[25] survival_2.44-1.1 multcomp_1.4-10   TH.data_1.0-10    purrr_0.3.2      
[29] magrittr_1.5      MASS_7.3-51.4     codetools_0.2-16  splines_3.6.1    
[33] scales_1.0.0      assertthat_0.2.1  colorspace_1.4-1  labeling_0.3     
[37] sandwich_2.5-1    lazyeval_0.2.2    munsell_0.5.0     crayon_1.3.4     
[41] zoo_1.8-6        
```
Total processing time was 1.43 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('anyMissing_subset')
```

[RSP]: https://cran.r-project.org/package=R.rsp
[matrixStats]: https://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: https://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: https://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: https://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2019-09-10 19:57:37 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



