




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
Ncells  3074455 164.2    5723390 305.7  5723390 305.7
Vcells 11738714  89.6   22610492 172.6 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2_x_S                | 0.001400| 0.0014280| 0.0014861| 0.0014440| 0.0014860| 0.001880|
|2  |mean2_x_S_no_refine      | 0.001393| 0.0014320| 0.0014902| 0.0014490| 0.0014930| 0.002490|
|4  |mean2_no_refine(x, idxs) | 0.002020| 0.0020635| 0.0021201| 0.0020820| 0.0021140| 0.002771|
|3  |mean2(x, idxs)           | 0.002012| 0.0020715| 0.0021435| 0.0020915| 0.0021405| 0.002882|
|5  |mean2(x[idxs])           | 0.002838| 0.0029570| 0.0030716| 0.0030075| 0.0031155| 0.004091|
|6  |mean2_no_refine(x[idxs]) | 0.002859| 0.0029575| 0.0042259| 0.0030390| 0.0031765| 0.112408|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |mean2_x_S                | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |mean2_x_S_no_refine      | 0.995000| 1.002801| 1.002719| 1.003463| 1.004711|  1.324468|
|4  |mean2_no_refine(x, idxs) | 1.442857| 1.445028| 1.426571| 1.441828| 1.422611|  1.473936|
|3  |mean2(x, idxs)           | 1.437143| 1.450630| 1.442364| 1.448407| 1.440444|  1.532979|
|5  |mean2(x[idxs])           | 2.027143| 2.070728| 2.066811| 2.082756| 2.096568|  2.176064|
|6  |mean2_no_refine(x[idxs]) | 2.042143| 2.071078| 2.843574| 2.104571| 2.137618| 59.791489|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072376 164.1    5723390 305.7  5723390 305.7
Vcells 10611755  81.0   22610492 172.6 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.007981| 0.0081130| 0.0085328| 0.0081660| 0.0082830| 0.032259|
|1  |mean2_x_S                | 0.007989| 0.0081135| 0.0082127| 0.0081725| 0.0082630| 0.009449|
|4  |mean2_no_refine(x, idxs) | 0.013561| 0.0136740| 0.0137727| 0.0137235| 0.0138170| 0.014610|
|3  |mean2(x, idxs)           | 0.013536| 0.0136760| 0.0138981| 0.0137270| 0.0138315| 0.022204|
|5  |mean2(x[idxs])           | 0.019579| 0.0199460| 0.0202363| 0.0200550| 0.0201980| 0.024984|
|6  |mean2_no_refine(x[idxs]) | 0.019678| 0.0199035| 0.0206457| 0.0200565| 0.0202320| 0.046225|


|   |expr                     |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |mean2_x_S                | 1.001002| 1.000062| 0.9624881| 1.000796| 0.9975854| 0.2929105|
|4  |mean2_no_refine(x, idxs) | 1.699161| 1.685443| 1.6140998| 1.680566| 1.6681154| 0.4528969|
|3  |mean2(x, idxs)           | 1.696028| 1.685690| 1.6287938| 1.680994| 1.6698660| 0.6883040|
|5  |mean2(x[idxs])           | 2.453201| 2.458523| 2.3716012| 2.455915| 2.4384885| 0.7744815|
|6  |mean2_no_refine(x[idxs]) | 2.465606| 2.453285| 2.4195799| 2.456098| 2.4425933| 1.4329334|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072475 164.1    5723390 305.7  5723390 305.7
Vcells 10675333  81.5   22610492 172.6 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.073175| 0.073365| 0.0735623| 0.073406| 0.0735100| 0.078401|
|1  |mean2_x_S                | 0.073224| 0.073356| 0.0734764| 0.073421| 0.0734785| 0.076028|
|3  |mean2(x, idxs)           | 0.139774| 0.139966| 0.1412114| 0.140042| 0.1402380| 0.243624|
|4  |mean2_no_refine(x, idxs) | 0.139826| 0.139976| 0.1403696| 0.140069| 0.1402005| 0.151354|
|5  |mean2(x[idxs])           | 0.223437| 0.224340| 0.2285997| 0.224705| 0.2253450| 0.308479|
|6  |mean2_no_refine(x[idxs]) | 0.223357| 0.224425| 0.2260482| 0.224808| 0.2252195| 0.308151|


|   |expr                     |      min|        lq|      mean|   median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |mean2_x_S                | 1.000670| 0.9998773| 0.9988317| 1.000204| 0.9995715| 0.9697325|
|3  |mean2(x, idxs)           | 1.910133| 1.9078034| 1.9196170| 1.907773| 1.9077404| 3.1074093|
|4  |mean2_no_refine(x, idxs) | 1.910844| 1.9079398| 1.9081725| 1.908141| 1.9072303| 1.9305111|
|5  |mean2(x[idxs])           | 3.053461| 3.0578614| 3.1075665| 3.061126| 3.0655013| 3.9346309|
|6  |mean2_no_refine(x[idxs]) | 3.052368| 3.0590200| 3.0728815| 3.062529| 3.0637940| 3.9304473|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072574 164.1    5723390 305.7  5723390 305.7
Vcells 11305614  86.3   22610492 172.6 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |mean2_x_S_no_refine      | 0.737796| 0.8243965| 0.9396148| 0.892943| 1.005532|  1.304869|
|1  |mean2_x_S                | 0.745202| 0.8437690| 0.9759761| 0.922446| 1.135121|  1.597206|
|4  |mean2_no_refine(x, idxs) | 1.817176| 2.0861315| 2.7744378| 2.240926| 3.163217|  6.825271|
|3  |mean2(x, idxs)           | 1.811772| 2.0503185| 2.9313209| 2.329115| 3.367080|  7.643003|
|6  |mean2_no_refine(x[idxs]) | 2.903930| 3.3742490| 4.6246400| 3.645727| 5.363363| 15.728898|
|5  |mean2(x[idxs])           | 3.011079| 3.4676325| 4.8166728| 4.059667| 5.548444| 11.049832|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2_x_S                | 1.010038| 1.023499| 1.038698| 1.033040| 1.128877|  1.224036|
|4  |mean2_no_refine(x, idxs) | 2.462979| 2.530495| 2.952739| 2.509596| 3.145816|  5.230618|
|3  |mean2(x, idxs)           | 2.455654| 2.487054| 3.119705| 2.608359| 3.348557|  5.857295|
|6  |mean2_no_refine(x[idxs]) | 3.935952| 4.092993| 4.921847| 4.082822| 5.333859| 12.054005|
|5  |mean2(x[idxs])           | 4.081181| 4.206268| 5.126220| 4.546390| 5.517921|  8.468154|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,integer,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072673 164.1    5723390 305.7  5723390 305.7
Vcells 17606286 134.4   27212590 207.7 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on integer+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |        min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|----------:|---------:|---------:|---------:|---------:|---------:|
|1  |mean2_x_S                |   9.148095|  12.04482|  13.54613|  12.45907|  16.65442|  18.15902|
|2  |mean2_x_S_no_refine      |   8.557449|  12.04432|  13.45518|  12.46988|  16.33119|  18.26304|
|3  |mean2(x, idxs)           |  93.613625|  97.75763| 102.27234| 100.86053| 106.17302| 121.95712|
|4  |mean2_no_refine(x, idxs) |  89.731230|  98.49121| 103.85008| 101.66230| 109.01194| 128.52481|
|6  |mean2_no_refine(x[idxs]) | 129.629180| 139.09345| 152.66296| 143.98988| 151.55720| 390.30601|
|5  |mean2(x[idxs])           | 132.160824| 140.21805| 147.87139| 144.91255| 149.85698| 403.39789|


|   |expr                     |        min|         lq|       mean|    median|        uq|       max|
|:--|:------------------------|----------:|----------:|----------:|---------:|---------:|---------:|
|1  |mean2_x_S                |  1.0000000|  1.0000000|  1.0000000|  1.000000| 1.0000000|  1.000000|
|2  |mean2_x_S_no_refine      |  0.9354351|  0.9999582|  0.9932861|  1.000868| 0.9805919|  1.005728|
|3  |mean2(x, idxs)           | 10.2331278|  8.1161550|  7.5499300|  8.095351| 6.3750649|  6.716062|
|4  |mean2_no_refine(x, idxs) |  9.8087339|  8.1770596|  7.6664018|  8.159704| 6.5455254|  7.077739|
|6  |mean2_no_refine(x[idxs]) | 14.1700737| 11.5479892| 11.2698572| 11.557035| 9.1001179| 21.493779|
|5  |mean2(x[idxs])           | 14.4468137| 11.6413573| 10.9161344| 11.631091| 8.9980299| 22.214737|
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
Ncells  3072775 164.2    5723390 305.7  5723390 305.7
Vcells 16163279 123.4   32735108 249.8 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.001510| 0.0016080| 0.0017675| 0.0016700| 0.0017990| 0.003261|
|4  |mean2_no_refine(x, idxs) | 0.002194| 0.0023030| 0.0024638| 0.0024055| 0.0025370| 0.004252|
|1  |mean2_x_S                | 0.002275| 0.0023830| 0.0025025| 0.0024620| 0.0025580| 0.003245|
|3  |mean2(x, idxs)           | 0.002977| 0.0031020| 0.0033524| 0.0032095| 0.0034015| 0.011884|
|6  |mean2_no_refine(x[idxs]) | 0.003219| 0.0034260| 0.0042371| 0.0036320| 0.0039105| 0.036147|
|5  |mean2(x[idxs])           | 0.004042| 0.0042525| 0.0047161| 0.0043880| 0.0048425| 0.012926|


|   |expr                     |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|4  |mean2_no_refine(x, idxs) | 1.452980| 1.432214| 1.393995| 1.440419| 1.410228|  1.3038945|
|1  |mean2_x_S                | 1.506622| 1.481965| 1.415874| 1.474252| 1.421901|  0.9950935|
|3  |mean2(x, idxs)           | 1.971523| 1.929104| 1.896750| 1.921856| 1.890773|  3.6442809|
|6  |mean2_no_refine(x[idxs]) | 2.131788| 2.130597| 2.397271| 2.174850| 2.173708| 11.0846366|
|5  |mean2(x[idxs])           | 2.676821| 2.644590| 2.668304| 2.627545| 2.691773|  3.9638148|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 1000,benchmark.png)

### n = 10000 vector


```r
> x <- data[["n = 10000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072871 164.2    5723390 305.7  5723390 305.7
Vcells 16173238 123.4   32735108 249.8 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.008050| 0.0082195| 0.0085795| 0.0083115| 0.0083855| 0.032333|
|4  |mean2_no_refine(x, idxs) | 0.013722| 0.0138655| 0.0139851| 0.0139355| 0.0140425| 0.016097|
|1  |mean2_x_S                | 0.015279| 0.0154710| 0.0155410| 0.0155150| 0.0155965| 0.016240|
|3  |mean2(x, idxs)           | 0.020915| 0.0210990| 0.0212251| 0.0211755| 0.0212685| 0.024180|
|6  |mean2_no_refine(x[idxs]) | 0.021568| 0.0222500| 0.0228126| 0.0224900| 0.0228555| 0.043190|
|5  |mean2(x[idxs])           | 0.028771| 0.0294050| 0.0297115| 0.0296455| 0.0299320| 0.032562|


|   |expr                     |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |mean2_no_refine(x, idxs) | 1.704596| 1.686903| 1.630050| 1.676653| 1.674617| 0.4978505|
|1  |mean2_x_S                | 1.898012| 1.882231| 1.811409| 1.866691| 1.859937| 0.5022732|
|3  |mean2(x, idxs)           | 2.598137| 2.566944| 2.473925| 2.547735| 2.536342| 0.7478428|
|6  |mean2_no_refine(x[idxs]) | 2.679255| 2.706977| 2.658963| 2.705889| 2.725598| 1.3357870|
|5  |mean2(x[idxs])           | 3.574037| 3.577468| 3.463067| 3.566805| 3.569495| 1.0070825|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 10000,benchmark.png)

### n = 100000 vector


```r
> x <- data[["n = 100000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3072970 164.2    5723390 305.7  5723390 305.7
Vcells 16268348 124.2   32735108 249.8 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 100000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_x_S_no_refine      | 0.073327| 0.0734420| 0.0747841| 0.0735495| 0.0738685| 0.120718|
|1  |mean2_x_S                | 0.145324| 0.1454325| 0.1463681| 0.1455865| 0.1459300| 0.175070|
|4  |mean2_no_refine(x, idxs) | 0.151586| 0.1520285| 0.1524734| 0.1521425| 0.1523080| 0.164674|
|3  |mean2(x, idxs)           | 0.251074| 0.2518185| 0.2580001| 0.2519720| 0.2521940| 0.452171|
|6  |mean2_no_refine(x[idxs]) | 0.248393| 0.2597125| 0.2637695| 0.2614610| 0.2635885| 0.335535|
|5  |mean2(x[idxs])           | 0.319008| 0.3311340| 0.3326532| 0.3327845| 0.3343145| 0.385473|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2_x_S                | 1.981862| 1.980236| 1.957208| 1.979436| 1.975538| 1.450239|
|4  |mean2_no_refine(x, idxs) | 2.067260| 2.070048| 2.038846| 2.068573| 2.061880| 1.364121|
|3  |mean2(x, idxs)           | 3.424032| 3.428808| 3.449930| 3.425883| 3.414094| 3.745680|
|6  |mean2_no_refine(x[idxs]) | 3.387470| 3.536294| 3.527077| 3.554898| 3.568348| 2.779494|
|5  |mean2(x[idxs])           | 4.350485| 4.508782| 4.448178| 4.524633| 4.525806| 3.193169|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 100000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 100000,benchmark.png)

### n = 1000000 vector


```r
> x <- data[["n = 1000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3073063 164.2    5723390 305.7  5723390 305.7
Vcells 17213404 131.4   32735108 249.8 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      | 0.963708|  1.256194|  1.336176|  1.342823|  1.382778|  1.596552|
|1  |mean2_x_S                | 2.002163|  2.504935|  2.645950|  2.640452|  2.738613|  3.376253|
|4  |mean2_no_refine(x, idxs) | 5.096955|  5.628397|  6.053118|  5.875100|  6.109396| 10.127447|
|6  |mean2_no_refine(x[idxs]) | 6.655556|  7.527942|  8.188142|  7.796549|  8.160581| 12.848960|
|5  |mean2(x[idxs])           | 8.149801|  8.817485|  9.541617|  9.130706|  9.534767| 14.446727|
|3  |mean2(x, idxs)           | 9.521875| 10.137830| 10.792459| 10.639642| 11.013644| 14.982944|


|   |expr                     |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_x_S_no_refine      | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2_x_S                | 2.077562| 1.994067| 1.980241| 1.966343| 1.980515| 2.114715|
|4  |mean2_no_refine(x, idxs) | 5.288900| 4.480516| 4.530181| 4.375184| 4.418204| 6.343324|
|6  |mean2_no_refine(x[idxs]) | 6.906196| 5.992659| 6.128043| 5.806086| 5.901584| 8.047943|
|5  |mean2(x[idxs])           | 8.456712| 7.019206| 7.140990| 6.799632| 6.895371| 9.048704|
|3  |mean2(x, idxs)           | 9.880456| 8.070275| 8.077126| 7.923336| 7.964868| 9.384564|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 1000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 1000000,benchmark.png)

### n = 10000000 vector


```r
> x <- data[["n = 10000000"]]
> idxs <- sample.int(length(x), size = length(x) * 0.7)
> x_S <- x[idxs]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3073168 164.2    5723390 305.7  5723390 305.7
Vcells 26664131 203.5   39362129 300.4 86252176 658.1
> stats <- microbenchmark(mean2_x_S = mean2(x_S, refine = TRUE), mean2_x_S_no_refine = mean2(x_S, refine = FALSE), 
+     `mean2(x, idxs)` = mean2(x, idxs = idxs, refine = TRUE), `mean2_no_refine(x, idxs)` = mean2(x, 
+         idxs = idxs, refine = FALSE), `mean2(x[idxs])` = mean2(x[idxs], refine = TRUE), `mean2_no_refine(x[idxs])` = mean2(x[idxs], 
+         refine = FALSE), unit = "ms")
```

_Table: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr                     |        min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|----------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |   7.998667|  11.22934|  13.96729|  12.44863|  17.88212|  22.00720|
|1  |mean2_x_S                |  16.275995|  21.27698|  25.66729|  24.42462|  31.08553|  38.46764|
|4  |mean2_no_refine(x, idxs) | 109.232707| 135.04198| 148.76106| 149.06874| 158.60326| 191.57179|
|6  |mean2_no_refine(x[idxs]) | 151.516289| 172.81215| 191.02130| 180.53318| 196.20189| 420.83810|
|5  |mean2(x[idxs])           | 163.263056| 182.44290| 195.07322| 192.64309| 201.07000| 415.07722|
|3  |mean2(x, idxs)           | 205.981390| 271.34380| 301.71565| 304.18289| 334.36198| 393.10599|


|   |expr                     |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_x_S_no_refine      |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |mean2_x_S                |  2.034838|  1.894766|  1.837671|  1.962033|  1.738358|  1.747957|
|4  |mean2_no_refine(x, idxs) | 13.656364| 12.025812| 10.650674| 11.974715|  8.869378|  8.704961|
|6  |mean2_no_refine(x[idxs]) | 18.942692| 15.389336| 13.676332| 14.502258| 10.971960| 19.122749|
|5  |mean2(x[idxs])           | 20.411283| 16.246977| 13.966433| 15.475049| 11.244193| 18.860976|
|3  |mean2(x, idxs)           | 25.751965| 24.163815| 21.601588| 24.435058| 18.698119| 17.862611|
_Figure: Benchmarking of mean2_x_S(), mean2_x_S_no_refine(), mean2(x, idxs)(), mean2_no_refine(x, idxs)(), mean2(x[idxs])() and mean2_no_refine(x[idxs])() on double+n = 10000000 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2_x_S,double,n = 10000000,benchmark.png)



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
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] network_1.15         assertthat_0.2.1     highr_0.8           
 [7] stats4_3.6.1         blob_1.2.0           robustbase_0.93-5   
[10] pillar_1.4.2         RSQLite_2.1.2        backports_1.1.4     
[13] lattice_0.20-38      glue_1.3.1           digest_0.6.20       
[16] colorspace_1.4-1     sandwich_2.5-1       Matrix_1.2-17       
[19] XML_3.98-1.20        lpSolve_5.6.13.3     pkgconfig_2.0.2     
[22] genefilter_1.66.0    purrr_0.3.2          ergm_3.10.4         
[25] xtable_1.8-4         mvtnorm_1.0-11       scales_1.0.0        
[28] tibble_2.1.3         annotate_1.62.0      IRanges_2.18.2      
[31] TH.data_1.0-10       withr_2.1.2          BiocGenerics_0.30.0 
[34] lazyeval_0.2.2       mime_0.7             survival_2.44-1.1   
[37] magrittr_1.5         crayon_1.3.4         statnet.common_4.3.0
[40] memoise_1.1.0        laeken_0.5.0         R.cache_0.13.0      
[43] MASS_7.3-51.4        R.rsp_0.43.1         tools_3.6.1         
[46] multcomp_1.4-10      S4Vectors_0.22.1     trust_0.1-7         
[49] munsell_0.5.0        AnnotationDbi_1.46.1 compiler_3.6.1      
[52] rlang_0.4.0          grid_3.6.1           RCurl_1.95-4.12     
[55] cwhmisc_6.6          rappdirs_0.3.1       labeling_0.3        
[58] bitops_1.0-6         base64enc_0.1-3      boot_1.3-23         
[61] gtable_0.3.0         codetools_0.2-16     DBI_1.0.0           
[64] markdown_1.1         R6_2.4.0             zoo_1.8-6           
[67] dplyr_0.8.3          bit_1.1-14           zeallot_0.1.0       
[70] parallel_3.6.1       Rcpp_1.0.2           vctrs_0.2.0         
[73] DEoptimR_1.0-8       tidyselect_0.2.5     xfun_0.9            
[76] coda_0.19-3         
```
Total processing time was 2.9 mins.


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
Copyright Dongcan Jiang. Last updated on 2019-09-10 18:47:44 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



