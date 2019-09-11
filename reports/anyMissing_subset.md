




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
Ncells  855961 45.8    1688661  90.2  1688661  90.2
Vcells 6985974 53.3   22474257 171.5 16995138 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.000777| 0.0007975| 0.0008457| 0.0008170| 0.0008385| 0.001866|
|2  |anyMissing(x, idxs) | 0.001399| 0.0014355| 0.0015121| 0.0014645| 0.0015295| 0.002742|
|3  |anyMissing(x[idxs]) | 0.002173| 0.0022935| 0.0027480| 0.0023610| 0.0024670| 0.035352|


|   |expr                |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |anyMissing(x, idxs) | 1.800515| 1.800000| 1.788073| 1.792534| 1.824091|  1.469453|
|3  |anyMissing(x[idxs]) | 2.796654| 2.875862| 3.249459| 2.889841| 2.942159| 18.945338|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1234008 66.0    2077860 111.0  2077860 111.0
Vcells 7438074 56.8   22474257 171.5 16995138 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.004114| 0.0041640| 0.0042578| 0.0042455| 0.0042730| 0.005666|
|2  |anyMissing(x, idxs) | 0.009681| 0.0097450| 0.0098169| 0.0097960| 0.0098435| 0.010713|
|3  |anyMissing(x[idxs]) | 0.015105| 0.0156225| 0.0181707| 0.0158570| 0.0225110| 0.032847|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 2.353184| 2.340298| 2.305622| 2.307384| 2.303651| 1.890752|
|3  |anyMissing(x[idxs]) | 3.671609| 3.751801| 4.267614| 3.735013| 5.268196| 5.797211|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1240123 66.3    2077860 111.0  2077860 111.0
Vcells 7536685 57.6   22474257 171.5 16995138 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|       lq|      mean|    median|       uq|      max|
|:--|:-------------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |anyMissing_x_S      | 0.036903| 0.036969| 0.0374834| 0.0370940| 0.037366| 0.054040|
|2  |anyMissing(x, idxs) | 0.119354| 0.119610| 0.1212436| 0.1197145| 0.119854| 0.203919|
|3  |anyMissing(x[idxs]) | 0.185031| 0.255450| 0.2551818| 0.2564130| 0.258305| 0.306367|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 3.234263| 3.235413| 3.234595| 3.227328| 3.207568| 3.773483|
|3  |anyMissing(x[idxs]) | 5.013983| 6.909843| 6.807862| 6.912520| 6.912835| 5.669263|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1240195 66.3    2077860 111.0  2077860 111.0
Vcells 8166733 62.4   22474257 171.5 16995138 129.7
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |anyMissing_x_S      | 0.370880| 0.443341| 0.4648424| 0.459565| 0.4730225|  1.179396|
|2  |anyMissing(x, idxs) | 1.637261| 1.979624| 2.1485031| 2.109938| 2.2154090|  4.553758|
|3  |anyMissing(x[idxs]) | 2.639363| 3.984347| 4.2823494| 4.119600| 4.2821050| 11.754444|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 4.414530| 4.465241| 4.622003| 4.591162| 4.683517| 3.861093|
|3  |anyMissing(x[idxs]) | 7.116488| 8.987094| 9.212476| 8.964130| 9.052646| 9.966495|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,integer,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1240267  66.3    2077860 111.0  2077860 111.0
Vcells 14466987 110.4   27049108 206.4 22168865 169.2
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |        min|         lq|       mean|     median|       uq|       max|
|:--|:-------------------|----------:|----------:|----------:|----------:|--------:|---------:|
|1  |anyMissing_x_S      |   6.010497|   7.266099|   8.920628|   8.085573|  10.7925|  14.23038|
|2  |anyMissing(x, idxs) |  94.804501| 117.469555| 128.027949| 126.306871| 137.7820| 159.37030|
|3  |anyMissing(x[idxs]) | 129.782289| 141.563708| 150.647808| 148.719714| 156.9350| 274.18610|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x, idxs) | 15.77315| 16.16680| 14.35190| 15.62126| 12.76646| 11.19930|
|3  |anyMissing(x[idxs]) | 21.59261| 19.48277| 16.88758| 18.39322| 14.54112| 19.26765|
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
Ncells  1240348 66.3    2077860 111.0  2077860  111
Vcells 13023849 99.4   32538929 248.3 32364338  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.000780| 0.0008050| 0.0008640| 0.000840| 0.0008585| 0.002587|
|2  |anyMissing(x, idxs) | 0.001422| 0.0014530| 0.0015013| 0.001476| 0.0015010| 0.002557|
|3  |anyMissing(x[idxs]) | 0.002321| 0.0024875| 0.0028753| 0.002573| 0.0026855| 0.028246|


|   |expr                |      min|       lq|     mean|   median|       uq|        max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |anyMissing(x, idxs) | 1.823077| 1.804969| 1.737550| 1.757143| 1.748398|  0.9884036|
|3  |anyMissing(x[idxs]) | 2.975641| 3.090062| 3.327689| 3.063095| 3.128131| 10.9184383|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 1000,benchmark.png)

### n = 10000 vector

```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240411 66.3    2077860 111.0  2077860  111
Vcells 13033638 99.5   32538929 248.3 32364338  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.004174| 0.0042245| 0.0043286| 0.0043175| 0.0043635| 0.006076|
|2  |anyMissing(x, idxs) | 0.010394| 0.0105315| 0.0106833| 0.0106065| 0.0106920| 0.015976|
|3  |anyMissing(x[idxs]) | 0.016696| 0.0170265| 0.0176695| 0.0172225| 0.0174170| 0.045328|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |anyMissing(x, idxs) | 2.490177| 2.492958| 2.468097| 2.456630| 2.450327| 2.629361|
|3  |anyMissing(x[idxs]) | 4.000000| 4.030418| 4.082055| 3.988998| 3.991521| 7.460171|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 10000,benchmark.png)

### n = 100000 vector

```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240483  66.3    2077860 111.0  2077860  111
Vcells 13128553 100.2   32538929 248.3 32364338  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |anyMissing_x_S      | 0.037021| 0.0371215| 0.0456308| 0.0379265| 0.0412835| 0.194009|
|2  |anyMissing(x, idxs) | 0.138150| 0.1385520| 0.1425656| 0.1387450| 0.1390870| 0.310228|
|3  |anyMissing(x[idxs]) | 0.215354| 0.2292770| 0.2913892| 0.2681355| 0.3506765| 0.399200|


|   |expr                |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |anyMissing_x_S      | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |anyMissing(x, idxs) | 3.731666| 3.732392| 3.124329| 3.658260| 3.36907| 1.599039|
|3  |anyMissing(x[idxs]) | 5.817077| 6.176394| 6.385803| 7.069872| 8.49435| 2.057637|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 100000,benchmark.png)

### n = 1000000 vector

```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240555  66.3    2077860 111.0  2077860  111
Vcells 14073601 107.4   32538929 248.3 32364338  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |      min|       lq|      mean|   median|        uq|       max|
|:--|:-------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |anyMissing_x_S      | 0.519693| 0.641387| 0.6671166| 0.660893| 0.6889805|  0.971020|
|2  |anyMissing(x, idxs) | 3.585186| 4.568973| 4.7963659| 4.699154| 4.9856060|  6.322852|
|3  |anyMissing(x[idxs]) | 6.011843| 9.217614| 9.5281910| 9.328533| 9.9386495| 16.317833|


|   |expr                |       min|        lq|      mean|    median|        uq|       max|
|:--|:-------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |anyMissing_x_S      |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |anyMissing(x, idxs) |  6.898661|  7.123582|  7.189697|  7.110311|  7.236208|  6.511557|
|3  |anyMissing(x[idxs]) | 11.568066| 14.371376| 14.282647| 14.115043| 14.425154| 16.804837|
_Figure: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/anyMissing_x_S,double,n = 1000000,benchmark.png)

### n = 10000000 vector

```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used (Mb)
Ncells  1240627  66.3    2077860 111.0  2077860  111
Vcells 23524082 179.5   39126714 298.6 32364338  247
> stats <- microbenchmark(anyMissing_x_S = anyMissing(x_S), `anyMissing(x, idxs)` = anyMissing(x, idxs = idxs), 
+     `anyMissing(x[idxs])` = anyMissing(x[idxs]), unit = "ms")
```

_Table: Benchmarking of anyMissing_x_S(), anyMissing(x, idxs)() and anyMissing(x[idxs])() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._




|   |expr                |       min|         lq|       mean|     median|       uq|       max|
|:--|:-------------------|---------:|----------:|----------:|----------:|--------:|---------:|
|1  |anyMissing_x_S      |   5.81728|   7.206971|   8.853868|   7.623586|  11.4001|  13.42866|
|2  |anyMissing(x, idxs) | 117.30583| 152.162094| 163.136171| 161.454377| 176.7365| 208.63841|
|3  |anyMissing(x[idxs]) | 158.03509| 170.716626| 183.472595| 181.272862| 190.2451| 295.41410|


|   |expr                |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |anyMissing_x_S      |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |anyMissing(x, idxs) | 20.16507| 21.11318| 18.42541| 21.17827| 15.50307| 15.53680|
|3  |anyMissing(x[idxs]) | 27.16649| 23.68771| 20.72231| 23.77790| 16.68803| 21.99878|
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
Total processing time was 1.39 mins.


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
Copyright Dongcan Jiang. Last updated on 2019-09-10 19:47:21 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



