





[matrixStats]: Benchmark report

---------------------------------------



# mean2() benchmarks on subsetted computation

This report benchmark the performance of mean2() on subsetted computation.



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
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2761735 147.5    4703850 251.3  4703850 251.3
Vcells 23857849 182.1   48820007 372.5 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.001927| 0.0020095| 0.0021337| 0.0021020| 0.0021975| 0.003196|
|1  |mean2_x_S                | 0.001946| 0.0020430| 0.0021628| 0.0021250| 0.0022230| 0.003600|
|3  |mean2(x, idxs)           | 0.002859| 0.0029700| 0.0030977| 0.0030745| 0.0031830| 0.003896|
|4  |mean2_no_refine(x, idxs) | 0.002874| 0.0029805| 0.0030959| 0.0030785| 0.0031760| 0.003925|
|5  |mean2(x[idxs])           | 0.005293| 0.0055325| 0.0057217| 0.0056300| 0.0058505| 0.008482|
|6  |mean2_no_refine(x[idxs]) | 0.005298| 0.0055200| 0.0058534| 0.0056535| 0.0057965| 0.018315|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2_x_S                | 1.009860| 1.016671| 1.013638| 1.010942| 1.011604| 1.126408|
|3  |mean2(x, idxs)           | 1.483653| 1.477980| 1.451777| 1.462655| 1.448464| 1.219024|
|4  |mean2_no_refine(x, idxs) | 1.491437| 1.483205| 1.450942| 1.464558| 1.445279| 1.228098|
|5  |mean2(x[idxs])           | 2.746757| 2.753172| 2.681559| 2.678402| 2.662344| 2.653942|
|6  |mean2_no_refine(x[idxs]) | 2.749351| 2.746952| 2.743292| 2.689581| 2.637770| 5.730601|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2758123 147.3    4703850 251.3  4703850 251.3
Vcells 8724235  66.6   39056005 298.0 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2_x_S                | 0.011327| 0.0115565| 0.0120586| 0.0116935| 0.0122145| 0.020021|
|2  |mean2_x_S_no_refine      | 0.011340| 0.0115710| 0.0119420| 0.0117265| 0.0120430| 0.014575|
|3  |mean2(x, idxs)           | 0.019324| 0.0195295| 0.0203094| 0.0196965| 0.0203785| 0.027872|
|4  |mean2_no_refine(x, idxs) | 0.019340| 0.0195395| 0.0209997| 0.0197490| 0.0204725| 0.038178|
|6  |mean2_no_refine(x[idxs]) | 0.038901| 0.0403945| 0.0456145| 0.0445445| 0.0494105| 0.067435|
|5  |mean2(x[idxs])           | 0.038719| 0.0402380| 0.0452301| 0.0452320| 0.0490160| 0.060744|


|   |expr                     |      min|       lq|     mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |mean2_x_S                | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |mean2_x_S_no_refine      | 1.001148| 1.001255| 0.990324| 1.002822| 0.9859593| 0.7279856|
|3  |mean2(x, idxs)           | 1.706012| 1.689915| 1.684218| 1.684397| 1.6683859| 1.3921383|
|4  |mean2_no_refine(x, idxs) | 1.707425| 1.690780| 1.741462| 1.688887| 1.6760817| 1.9068978|
|6  |mean2_no_refine(x[idxs]) | 3.434360| 3.495392| 3.782723| 3.809338| 4.0452331| 3.3682134|
|5  |mean2(x[idxs])           | 3.418293| 3.481850| 3.750847| 3.868132| 4.0129354| 3.0340143|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2758159 147.4    4703850 251.3  4703850 251.3
Vcells 8787771  67.1   24995843 190.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.083660| 0.0839590| 0.0914776| 0.0856960| 0.1017070| 0.127352|
|1  |mean2_x_S                | 0.083651| 0.0840790| 0.0917649| 0.0862790| 0.1017635| 0.145480|
|3  |mean2(x, idxs)           | 0.159290| 0.1602600| 0.1719852| 0.1612120| 0.1880015| 0.219504|
|4  |mean2_no_refine(x, idxs) | 0.159123| 0.1602685| 0.1730116| 0.1617825| 0.1794530| 0.288476|
|5  |mean2(x[idxs])           | 0.420222| 0.4583070| 0.4801205| 0.4622500| 0.5015250| 0.566704|
|6  |mean2_no_refine(x[idxs]) | 0.423550| 0.4622225| 0.4927613| 0.4847155| 0.5158735| 0.602112|


|   |expr                     |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2_x_S                | 0.9998924| 1.001429| 1.003140| 1.006803| 1.000555| 1.142346|
|3  |mean2(x, idxs)           | 1.9040163| 1.908789| 1.880079| 1.881208| 1.848462| 1.723601|
|4  |mean2_no_refine(x, idxs) | 1.9020201| 1.908890| 1.891299| 1.887865| 1.764412| 2.265186|
|5  |mean2(x[idxs])           | 5.0229739| 5.458700| 5.248502| 5.394067| 4.931076| 4.449903|
|6  |mean2_no_refine(x[idxs]) | 5.0627540| 5.505336| 5.386686| 5.656221| 5.072153| 4.727935|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2758195 147.4    4703850 251.3  4703850 251.3
Vcells 9418008  71.9   24995843 190.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |mean2_x_S                | 1.222254| 1.245559|  1.292653| 1.294685|  1.312272|  1.450255|
|2  |mean2_x_S_no_refine      | 1.182451| 1.264131|  1.297499| 1.296323|  1.317824|  1.513487|
|4  |mean2_no_refine(x, idxs) | 4.584076| 4.804667|  4.978392| 4.867309|  4.970988|  6.749295|
|3  |mean2(x, idxs)           | 4.606326| 4.789026|  4.982709| 4.882911|  5.027621|  6.320599|
|5  |mean2(x[idxs])           | 9.178125| 9.494683| 10.033236| 9.705296| 10.203831| 14.698278|
|6  |mean2_no_refine(x[idxs]) | 9.192521| 9.482762| 10.000142| 9.748220| 10.296688| 12.312698|


|   |expr                     |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |mean2_x_S                | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |mean2_x_S_no_refine      | 0.9674348| 1.014911| 1.003749| 1.001265| 1.004230|  1.043601|
|4  |mean2_no_refine(x, idxs) | 3.7505101| 3.857440| 3.851297| 3.759456| 3.788076|  4.653868|
|3  |mean2(x, idxs)           | 3.7687142| 3.844882| 3.854637| 3.771507| 3.831232|  4.358267|
|5  |mean2(x[idxs])           | 7.5091798| 7.622832| 7.761737| 7.496263| 7.775696| 10.134961|
|6  |mean2_no_refine(x[idxs]) | 7.5209580| 7.613261| 7.736135| 7.529417| 7.846456|  8.490023|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758231 147.4    4703850 251.3  4703850 251.3
Vcells 15718629 120.0   24995843 190.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |        min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|----------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  10.108361|  11.51361|  13.27578|  12.74536|  16.15702|  17.02304|
|1  |mean2_x_S                |   9.403879|  10.76764|  13.49141|  12.76256|  16.42550|  17.07936|
|4  |mean2_no_refine(x, idxs) |  84.199644|  92.84840|  94.86722|  94.03437|  97.95878| 105.88600|
|3  |mean2(x, idxs)           |  86.938485|  93.34512|  95.33732|  94.67813|  98.48781| 102.60619|
|5  |mean2(x[idxs])           | 147.957202| 162.33388| 177.49783| 165.33946| 169.54155| 360.89436|
|6  |mean2_no_refine(x[idxs]) | 149.946523| 162.91074| 182.46730| 168.17946| 174.82482| 361.85574|


|   |expr                     |       min|         lq|      mean|    median|        uq|       max|
|:--|:------------------------|---------:|----------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  1.000000|  1.0000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |mean2_x_S                |  0.930307|  0.9352097|  1.016242|  1.001349|  1.016617|  1.003309|
|4  |mean2_no_refine(x, idxs) |  8.329703|  8.0642328|  7.145885|  7.377930|  6.062923|  6.220160|
|3  |mean2(x, idxs)           |  8.600651|  8.1073754|  7.181295|  7.428439|  6.095666|  6.027491|
|5  |mean2(x[idxs])           | 14.637111| 14.0993090| 13.370046| 12.972522| 10.493366| 21.200353|
|6  |mean2_no_refine(x[idxs]) | 14.833911| 14.1494115| 13.744372| 13.195348| 10.820362| 21.256827|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 10000000,benchmark.png)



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
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758261 147.4    4703850 251.3  4703850 251.3
Vcells 14275570 109.0   43484015 331.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.001868| 0.0019875| 0.0021062| 0.0020615| 0.0021465| 0.004254|
|4  |mean2_no_refine(x, idxs) | 0.002805| 0.0029335| 0.0031811| 0.0030340| 0.0031320| 0.015842|
|1  |mean2_x_S                | 0.002923| 0.0030620| 0.0031576| 0.0031370| 0.0032425| 0.003776|
|3  |mean2(x, idxs)           | 0.003859| 0.0040085| 0.0041141| 0.0040890| 0.0042075| 0.004751|
|6  |mean2_no_refine(x[idxs]) | 0.005666| 0.0059585| 0.0062937| 0.0061350| 0.0063040| 0.016863|
|5  |mean2(x[idxs])           | 0.006759| 0.0070375| 0.0073415| 0.0072270| 0.0073765| 0.011550|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |mean2_no_refine(x, idxs) | 1.501606| 1.475975| 1.510372| 1.471744| 1.459119| 3.7240244|
|1  |mean2_x_S                | 1.564775| 1.540629| 1.499195| 1.521707| 1.510599| 0.8876352|
|3  |mean2(x, idxs)           | 2.065846| 2.016855| 1.953342| 1.983507| 1.960168| 1.1168312|
|6  |mean2_no_refine(x[idxs]) | 3.033191| 2.997987| 2.988183| 2.975988| 2.936874| 3.9640339|
|5  |mean2(x[idxs])           | 3.618308| 3.540881| 3.485659| 3.505700| 3.436525| 2.7150917|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758303 147.4    4703850 251.3  4703850 251.3
Vcells 14285502 109.0   43484015 331.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.010955| 0.0115690| 0.0118644| 0.0116955| 0.0120335| 0.020360|
|4  |mean2_no_refine(x, idxs) | 0.018818| 0.0195875| 0.0199795| 0.0197900| 0.0203025| 0.026540|
|1  |mean2_x_S                | 0.021196| 0.0220340| 0.0224166| 0.0221680| 0.0224665| 0.036304|
|3  |mean2(x, idxs)           | 0.028864| 0.0300325| 0.0306238| 0.0302445| 0.0312645| 0.033999|
|6  |mean2_no_refine(x[idxs]) | 0.042618| 0.0449400| 0.0464849| 0.0454850| 0.0468660| 0.071362|
|5  |mean2(x[idxs])           | 0.052671| 0.0554975| 0.0570716| 0.0561975| 0.0577925| 0.068296|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean2_no_refine(x, idxs) | 1.717755| 1.693102| 1.683989| 1.692104| 1.687165| 1.303536|
|1  |mean2_x_S                | 1.934824| 1.904573| 1.889407| 1.895430| 1.866996| 1.783104|
|3  |mean2(x, idxs)           | 2.634779| 2.595946| 2.581151| 2.585995| 2.598122| 1.669892|
|6  |mean2_no_refine(x[idxs]) | 3.890278| 3.884519| 3.918020| 3.889103| 3.894627| 3.505010|
|5  |mean2(x[idxs])           | 4.807942| 4.797087| 4.810332| 4.805053| 4.802634| 3.354420|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758339 147.4    4703850 251.3  4703850 251.3
Vcells 14380568 109.8   43484015 331.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.083731| 0.0845165| 0.0918784| 0.0870365| 0.1007355| 0.130712|
|4  |mean2_no_refine(x, idxs) | 0.161410| 0.1618320| 0.1759477| 0.1631845| 0.1830770| 0.367127|
|1  |mean2_x_S                | 0.166345| 0.1678090| 0.1804810| 0.1715190| 0.1848915| 0.243974|
|3  |mean2(x, idxs)           | 0.265742| 0.2680375| 0.2868766| 0.2697340| 0.3045210| 0.392324|
|6  |mean2_no_refine(x[idxs]) | 0.362791| 0.4366395| 0.5030459| 0.5397935| 0.5475195| 0.744108|
|5  |mean2(x[idxs])           | 0.445483| 0.5275035| 0.5838993| 0.6228345| 0.6295880| 0.757384|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean2_no_refine(x, idxs) | 1.927721| 1.914798| 1.915006| 1.874897| 1.817403| 2.808671|
|1  |mean2_x_S                | 1.986660| 1.985518| 1.964346| 1.970656| 1.835416| 1.866500|
|3  |mean2(x, idxs)           | 3.173759| 3.171422| 3.122350| 3.099091| 3.022976| 3.001438|
|6  |mean2_no_refine(x[idxs]) | 4.332816| 5.166323| 5.475127| 6.201921| 5.435219| 5.692729|
|5  |mean2(x[idxs])           | 5.320407| 6.241426| 6.355130| 7.156015| 6.249912| 5.794296|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758375 147.4    4703850 251.3  4703850 251.3
Vcells 15325592 117.0   43484015 331.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  1.481904|  1.676350|  1.705727|  1.697127|  1.785119|  2.000160|
|1  |mean2_x_S                |  2.778515|  3.184982|  3.315846|  3.361705|  3.441501|  3.611394|
|4  |mean2_no_refine(x, idxs) |  7.348891|  8.213653|  8.552218|  8.340183|  8.479807| 12.169293|
|3  |mean2(x, idxs)           | 14.308131| 15.228211| 15.394301| 15.396149| 15.542762| 16.732089|
|6  |mean2_no_refine(x[idxs]) | 14.517207| 15.651104| 16.113379| 15.889684| 16.154282| 19.744340|
|5  |mean2(x[idxs])           | 16.450912| 17.351215| 18.267704| 17.801756| 18.116786| 26.618623|


|   |expr                     |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |mean2_x_S                |  1.874963|  1.899951|  1.943949|  1.980821|  1.927883|  1.805553|
|4  |mean2_no_refine(x, idxs) |  4.959087|  4.899724|  5.013827|  4.914294|  4.750276|  6.084160|
|3  |mean2(x, idxs)           |  9.655235|  9.084148|  9.025069|  9.071887|  8.706849|  8.365375|
|6  |mean2_no_refine(x[idxs]) |  9.796321|  9.336418|  9.446636|  9.362693|  9.049415|  9.871380|
|5  |mean2(x[idxs])           | 11.101199| 10.350592| 10.709632| 10.489345| 10.148784| 13.308247|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758411 147.4    4703850 251.3  4703850 251.3
Vcells 24776267 189.1   43484015 331.8 84272132 643.0
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |        min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|----------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |   8.910637|  10.79939|  13.16563|  12.23044|  16.93792|  18.85011|
|1  |mean2_x_S                |  17.278408|  21.24975|  25.15973|  23.19039|  30.20888|  32.82575|
|4  |mean2_no_refine(x, idxs) |  98.002062| 101.81285| 105.62541| 104.55639| 110.77784| 116.05824|
|3  |mean2(x, idxs)           | 193.925010| 199.83395| 204.12652| 202.65123| 209.02794| 216.05678|
|6  |mean2_no_refine(x[idxs]) | 170.467381| 209.87289| 223.54509| 220.76336| 226.11078| 403.48490|
|5  |mean2(x[idxs])           | 185.817248| 222.37485| 237.10246| 232.53652| 238.33039| 420.34810|


|   |expr                     |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |mean2_x_S                |  1.939077|  1.967681|  1.911016|  1.896120|  1.783506|  1.741409|
|4  |mean2_no_refine(x, idxs) | 10.998323|  9.427649|  8.022814|  8.548864|  6.540228|  6.156901|
|3  |mean2(x, idxs)           | 21.763316| 18.504190| 15.504500| 16.569411| 12.340829| 11.461833|
|6  |mean2_no_refine(x[idxs]) | 19.130774| 19.433775| 16.979444| 18.050316| 13.349385| 21.404913|
|5  |mean2(x[idxs])           | 20.853419| 20.591429| 18.009199| 19.012927| 14.070820| 22.299508|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 10000000,benchmark.png)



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
 [1] genefilter_1.58.1    zoo_1.8-0            clisymbols_1.2.0     memuse_3.0-1         splines_3.4.2       
 [6] lattice_0.20-35      colorspace_1.3-2     stats4_3.4.2         base64enc_0.1-4      blob_1.1.0          
[11] XML_3.98-1.9         survival_2.41-3      rlang_0.1.2          DBI_0.7              BiocGenerics_0.22.1 
[16] bit64_0.9-7          multcomp_1.4-7       prompt_1.0.0         R.cache_0.12.0       plyr_1.8.4          
[21] munsell_0.4.3        gtable_0.2.0         mvtnorm_1.0-6        codetools_0.2-15     memoise_1.1.0       
[26] labeling_0.3         Biobase_2.36.2       IRanges_2.10.5       Cairo_1.5-9          parallel_3.4.2      
[31] markdown_0.8.1       AnnotationDbi_1.38.2 highr_0.6.1          TH.data_1.0-8        Rcpp_0.12.13        
[36] xtable_1.8-2         scales_0.5.0         S4Vectors_0.14.7     annotate_1.54.0      mime_0.5.1          
[41] R.rsp_0.41.0-9000    bit_1.1-12           digest_0.6.12        grid_3.4.2           tools_3.4.2         
[46] bitops_1.0-6         sandwich_2.4-0       lazyeval_0.2.1       RCurl_1.95-4.8       tibble_1.3.4        
[51] RSQLite_2.0          crayon_1.3.4         MASS_7.3-47          Matrix_1.2-11        compiler_3.4.2      
```
Total processing time was 2.87 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('mean2_subset')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Dongcan Jiang. Last updated on 2017-11-04 15:43:52 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



