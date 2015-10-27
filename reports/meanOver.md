





[matrixStats]: Benchmark report

---------------------------------------



# meanOver() benchmarks

This report benchmark the performance of meanOver() against alternative methods.

## Alternative methods

* mean() + [()
* mean.default() + [() - avoids method dispatching

as below

```r
> meanOver_R_v1 <- function(x, na.rm = FALSE, idxs) {
+     mean(x[idxs], na.rm = na.rm)
+ }
```
and
```r
> meanOver_R_v2 <- function(x, na.rm = FALSE, idxs) {
+     mean.default(x[idxs], na.rm = na.rm)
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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687200 90.2    2637877 140.9  2637877 140.9
Vcells 7034087 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default       | 0.013309| 0.0136195| 0.0140706| 0.0137660| 0.0138930| 0.025955|
|2  |meanOver_no_refine | 0.014197| 0.0145935| 0.0150030| 0.0148115| 0.0151475| 0.023614|
|1  |meanOver           | 0.014320| 0.0146740| 0.0178767| 0.0148180| 0.0150245| 0.316829|
|3  |mean               | 0.021821| 0.0224900| 0.0236591| 0.0228720| 0.0248475| 0.055032|


|   |expr               |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|4  |mean.default       | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|2  |meanOver_no_refine | 1.066722| 1.071515| 1.066266| 1.075948| 1.090297|  0.9098054|
|1  |meanOver           | 1.075964| 1.077426| 1.270497| 1.076420| 1.081444| 12.2068580|
|3  |mean               | 1.639567| 1.651309| 1.681451| 1.661485| 1.788491|  2.1202851|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687450 90.2    2637877 140.9  2637877 140.9
Vcells 7035496 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.009514| 0.0098815| 0.0101851| 0.0100445| 0.0103480| 0.013476|
|1  |meanOver           | 0.009441| 0.0098685| 0.0106403| 0.0102280| 0.0105155| 0.047134|
|4  |mean.default+[()   | 0.014204| 0.0147540| 0.0151140| 0.0150390| 0.0153415| 0.018434|
|3  |mean+[()           | 0.023691| 0.0245965| 0.0255066| 0.0249795| 0.0254005| 0.068890|


|   |expr               |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 0.9923271| 0.9986844| 1.044692| 1.018269| 1.016187| 3.497625|
|4  |mean.default+[()   | 1.4929577| 1.4930932| 1.483935| 1.497237| 1.482557| 1.367913|
|3  |mean+[()           | 2.4901198| 2.4891464| 2.504310| 2.486883| 2.454629| 5.112051|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687465 90.2    2637877 140.9  2637877 140.9
Vcells 7036124 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.011488| 0.0117490| 0.0121068| 0.0119705| 0.0124460| 0.013742|
|2  |meanOver_no_refine | 0.011371| 0.0118625| 0.0125443| 0.0121835| 0.0124405| 0.045368|
|4  |mean.default+[()   | 0.020433| 0.0210345| 0.0215016| 0.0212655| 0.0215710| 0.035889|
|3  |mean+[()           | 0.030067| 0.0308900| 0.0319952| 0.0312915| 0.0317480| 0.066889|


|   |expr               |       min|       lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |meanOver_no_refine | 0.9898155| 1.009660| 1.036137| 1.017794| 0.9995581| 3.301412|
|4  |mean.default+[()   | 1.7786386| 1.790323| 1.775990| 1.776492| 1.7331673| 2.611629|
|3  |mean+[()           | 2.6172528| 2.629160| 2.642739| 2.614051| 2.5508597| 4.867487|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687477 90.2    2637877 140.9  2637877 140.9
Vcells 7036332 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.015044| 0.0153605| 0.0160875| 0.0156565| 0.0159910| 0.045541|
|2  |meanOver_no_refine | 0.015047| 0.0154295| 0.0158310| 0.0156945| 0.0159860| 0.019367|
|4  |mean.default+[()   | 0.032063| 0.0329995| 0.0339560| 0.0333085| 0.0341835| 0.047766|
|3  |mean+[()           | 0.041957| 0.0429705| 0.0447110| 0.0436950| 0.0446880| 0.076895|


|   |expr               |      min|       lq|      mean|   median|        uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |meanOver_no_refine | 1.000199| 1.004492| 0.9840535| 1.002427| 0.9996873| 0.4252651|
|4  |mean.default+[()   | 2.131282| 2.148335| 2.1107057| 2.127455| 2.1376712| 1.0488571|
|3  |mean+[()           | 2.788952| 2.797468| 2.7792326| 2.790854| 2.7945719| 1.6884785|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687434 90.2    2637877 140.9  2637877 140.9
Vcells 7036471 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.082999| 0.0833430| 0.0838110| 0.0835430| 0.0838075| 0.090663|
|2  |meanOver_no_refine | 0.082961| 0.0833755| 0.0840921| 0.0835715| 0.0838495| 0.120651|
|4  |mean.default       | 0.099251| 0.1266975| 0.1683641| 0.1780690| 0.2108495| 0.228709|
|3  |mean               | 0.107844| 0.1422675| 0.1801839| 0.1972555| 0.2140445| 0.236307|


|   |expr               |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9995422| 1.000390| 1.003353| 1.000341| 1.000501| 1.330763|
|4  |mean.default       | 1.1958096| 1.520194| 2.008853| 2.131465| 2.515879| 2.522628|
|3  |mean               | 1.2993410| 1.707012| 2.149883| 2.361125| 2.554002| 2.606433|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687501 90.2    2637877 140.9  2637877 140.9
Vcells 7037442 53.7   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.027055| 0.0273955| 0.0282472| 0.0276715| 0.0279805| 0.071618|
|2  |meanOver_no_refine | 0.026648| 0.0274220| 0.0278728| 0.0277230| 0.0279810| 0.035522|
|4  |mean.default+[()   | 0.069582| 0.0708800| 0.0744816| 0.0728735| 0.0740010| 0.095435|
|3  |mean+[()           | 0.079388| 0.0816805| 0.0874858| 0.0835365| 0.0911550| 0.124222|


|   |expr               |       min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|---------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 0.9849566| 1.000967| 0.9867424| 1.001861| 1.000018| 0.4959926|
|4  |mean.default+[()   | 2.5718721| 2.587286| 2.6367724| 2.633522| 2.644735| 1.3325561|
|3  |mean+[()           | 2.9343190| 2.981530| 3.0971436| 3.018864| 3.257805| 1.7345081|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687513 90.2    2637877 140.9  2637877 140.9
Vcells 7038760 53.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.045712| 0.0460870| 0.0466228| 0.0463975| 0.0468220| 0.055092|
|2  |meanOver_no_refine | 0.045511| 0.0462055| 0.0470272| 0.0465410| 0.0468775| 0.086243|
|4  |mean.default+[()   | 0.130830| 0.1346375| 0.1458748| 0.1368670| 0.1552570| 0.184354|
|3  |mean+[()           | 0.140489| 0.1458695| 0.1627671| 0.1596840| 0.1773435| 0.197392|


|   |expr               |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9956029| 1.002571| 1.008675| 1.003093| 1.001185| 1.565436|
|4  |mean.default+[()   | 2.8620494| 2.921377| 3.128830| 2.949879| 3.315898| 3.346293|
|3  |mean+[()           | 3.0733505| 3.165090| 3.491147| 3.441651| 3.787610| 3.582952|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687525 90.2    2637877 140.9  2637877 140.9
Vcells 7041145 53.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.083406| 0.0839905| 0.0848205| 0.0843025| 0.0849575| 0.100328|
|1  |meanOver           | 0.083441| 0.0840210| 0.0851793| 0.0844240| 0.0849220| 0.126908|
|4  |mean.default+[()   | 0.254182| 0.2611125| 0.2863805| 0.2667020| 0.3138365| 0.353666|
|3  |mean+[()           | 0.268540| 0.3045140| 0.3276532| 0.3355175| 0.3514365| 0.383961|


|   |expr               |      min|       lq|     mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 1.000420| 1.000363| 1.004230| 1.001441| 0.9995821| 1.264931|
|4  |mean.default+[()   | 3.047527| 3.108834| 3.376311| 3.163631| 3.6940411| 3.525098|
|3  |mean+[()           | 3.219672| 3.625577| 3.862900| 3.979923| 4.1366154| 3.827057|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687482 90.2    2637877 140.9  2637877 140.9
Vcells 7041518 53.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.769349| 0.771875| 0.7722778| 0.7722460| 0.7726430| 0.778088|
|1  |meanOver           | 0.769280| 0.771823| 0.7725882| 0.7722925| 0.7726355| 0.802592|
|3  |mean               | 0.985785| 1.114160| 1.4406540| 1.4100915| 1.6969000| 2.064546|
|4  |mean.default       | 1.005429| 1.563273| 1.6625893| 1.6879285| 1.8442960| 2.058696|


|   |expr               |       min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 0.9999103| 0.9999326| 1.000402| 1.000060| 0.9999903| 1.031493|
|3  |mean               | 1.2813236| 1.4434462| 1.865461| 1.825962| 2.1962278| 2.653358|
|4  |mean.default       | 1.3068568| 2.0252923| 2.152838| 2.185739| 2.3869963| 2.645840|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687549 90.2    2637877 140.9  2637877 140.9
Vcells 7047610 53.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.199465| 0.2010240| 0.2039761| 0.2016990| 0.2030090| 0.274438|
|1  |meanOver           | 0.199530| 0.2008345| 0.2026456| 0.2017125| 0.2030395| 0.218245|
|4  |mean.default+[()   | 0.634713| 0.7498495| 0.7652861| 0.7662915| 0.7947530| 0.889956|
|3  |mean+[()           | 0.654114| 0.7747250| 0.7995293| 0.7929215| 0.8447450| 0.900717|


|   |expr               |      min|        lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|---------:|---------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.000326| 0.9990573| 0.9934773| 1.000067| 1.000150| 0.7952434|
|4  |mean.default+[()   | 3.182077| 3.7301491| 3.7518416| 3.799183| 3.914866| 3.2428308|
|3  |mean+[()           | 3.279342| 3.8538931| 3.9197201| 3.931212| 4.161121| 3.2820418|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687561 90.2    2637877 140.9  2637877 140.9
Vcells 7058157 53.9   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |meanOver           | 0.387440| 0.3896025| 0.3923287| 0.3908875| 0.3928545| 0.459171|
|2  |meanOver_no_refine | 0.387744| 0.3897530| 0.3917303| 0.3914385| 0.3929425| 0.400320|
|4  |mean.default+[()   | 1.278748| 1.3089315| 1.4381524| 1.4778825| 1.4890475| 1.708147|
|3  |mean+[()           | 1.285573| 1.3746330| 1.4860183| 1.5129435| 1.5377205| 1.758563|


|   |expr               |      min|       lq|      mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |meanOver           | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 1.000785| 1.000386| 0.9984746| 1.001410| 1.000224| 0.8718321|
|4  |mean.default+[()   | 3.300506| 3.359659| 3.6656823| 3.780839| 3.790328| 3.7200673|
|3  |mean+[()           | 3.318122| 3.528296| 3.7876868| 3.870534| 3.914224| 3.8298651|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687573 90.2    2637877 140.9  2637877 140.9
Vcells 7078165 54.1   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|       uq|       max|
|:--|:------------------|--------:|---------:|---------:|---------:|--------:|---------:|
|2  |meanOver_no_refine | 0.765978| 0.7700785| 0.7734808| 0.7720815| 0.775406|  0.838550|
|1  |meanOver           | 0.766753| 0.7705795| 0.7740720| 0.7724270| 0.775906|  0.803545|
|4  |mean.default+[()   | 2.565661| 2.9182130| 2.9262514| 2.9412330| 2.968320|  3.371709|
|3  |mean+[()           | 2.767555| 2.9940515| 3.1999391| 3.0234465| 3.050387| 18.144728|


|   |expr               |      min|       lq|     mean|   median|       uq|        max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |meanOver           | 1.001012| 1.000651| 1.000764| 1.000447| 1.000645|  0.9582553|
|4  |mean.default+[()   | 3.349523| 3.789501| 3.783224| 3.809485| 3.828085|  4.0208801|
|3  |mean+[()           | 3.613100| 3.887982| 4.137063| 3.915968| 3.933922| 21.6382184|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687530 90.2    2637877 140.9  2637877 140.9
Vcells 7078738 54.1   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |meanOver           |  7.682388|  7.689531|  7.699950|  7.691456|  7.709185|  7.793804|
|2  |meanOver_no_refine |  7.681045|  7.689461|  7.702994|  7.692028|  7.711107|  7.832935|
|4  |mean.default       | 10.199700| 10.700230| 11.459760| 11.177096| 12.412291| 13.984229|
|3  |mean               | 10.803592| 11.214562| 11.457463| 11.439248| 11.638412| 12.639664|


|   |expr               |       min|        lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |meanOver           | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |meanOver_no_refine | 0.9998252| 0.9999909| 1.000395| 1.000074| 1.000249| 1.005021|
|4  |mean.default       | 1.3276731| 1.3915322| 1.488290| 1.453183| 1.610065| 1.794275|
|3  |mean               | 1.4062804| 1.4584194| 1.487992| 1.487267| 1.509681| 1.621758|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687597 90.2    2637877 140.9  2637877 140.9
Vcells 7138830 54.5   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 2.001598| 2.006227| 2.029640| 2.015008| 2.053323|  2.135473|
|1  |meanOver           | 1.998761| 2.006467| 2.042467| 2.044246| 2.056015|  2.405079|
|4  |mean.default+[()   | 6.615125| 6.675766| 7.110928| 6.768500| 7.680059|  8.420978|
|3  |mean+[()           | 6.761800| 6.880403| 7.299871| 6.987962| 7.765273| 12.330840|


|   |expr               |       min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 0.9985826| 1.000120| 1.006320| 1.014510| 1.001311| 1.126251|
|4  |mean.default+[()   | 3.3049219| 3.327523| 3.503541| 3.359043| 3.740306| 3.943378|
|3  |mean+[()           | 3.3782008| 3.429524| 3.596633| 3.467957| 3.781807| 5.774290|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687609 90.2    2637877 140.9  2637877 140.9
Vcells 7238838 55.3   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |meanOver           |  3.890783|  3.902398|  3.972003|  3.916167|  4.050448|  4.133187|
|2  |meanOver_no_refine |  3.887320|  3.904390|  3.986054|  4.032666|  4.061316|  4.098691|
|4  |mean.default+[()   | 13.028616| 13.103834| 13.746104| 13.235048| 13.316228| 21.486295|
|3  |mean+[()           | 13.306921| 13.504207| 14.187224| 13.640370| 13.787551| 18.653321|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 0.9991099| 1.000511| 1.003537| 1.029748| 1.002683| 0.9916539|
|4  |mean.default+[()   | 3.3485846| 3.357893| 3.460749| 3.379592| 3.287594| 5.1984812|
|3  |mean+[()           | 3.4201139| 3.460489| 3.571806| 3.483092| 3.403957| 4.5130600|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687621 90.2    2637877 140.9  2637877 140.9
Vcells 7439628 56.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr               |       min|        lq|      mean|    median|        uq|       max|
|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|meanOver           |  7.736097|  7.796801|  7.893566|  7.958695|  7.971802|  8.026370|
|meanOver_no_refine |  7.732046|  7.797611|  7.903998|  7.959535|  7.974972|  8.273874|
|mean+[()           | 26.609542| 27.015301| 28.317114| 27.586251| 28.222195| 36.094144|
|mean.default+[()   | 26.000308| 26.334957| 28.714920| 28.762922| 29.307426| 37.179273|


|expr               |       min|       lq|     mean|   median|       uq|      max|
|:------------------|---------:|--------:|--------:|--------:|--------:|--------:|
|meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|meanOver_no_refine | 0.9994764| 1.000104| 1.001321| 1.000106| 1.000398| 1.030836|
|mean+[()           | 3.4396598| 3.464921| 3.587366| 3.466178| 3.540253| 4.496945|
|mean.default+[()   | 3.3609077| 3.377662| 3.637763| 3.614025| 3.676386| 4.632140|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687578 90.2    2637877 140.9  2637877 140.9
Vcells 7439552 56.8   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |meanOver           |  77.72165|  77.91447|  77.99521|  77.98755|  78.04792|  78.75353|
|2  |meanOver_no_refine |  77.72343|  77.92313|  78.03629|  78.02305|  78.07319|  78.69237|
|4  |mean.default       | 141.89388| 147.61651| 149.85242| 149.43358| 151.41402| 167.89474|
|3  |mean               | 144.93378| 153.73735| 154.30981| 155.23543| 156.24948| 159.13255|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |meanOver_no_refine | 1.000023| 1.000111| 1.000527| 1.000455| 1.000324| 0.9992234|
|4  |mean.default       | 1.825667| 1.894597| 1.921303| 1.916121| 1.940014| 2.1319010|
|3  |mean               | 1.864780| 1.973155| 1.978452| 1.990515| 2.001969| 2.0206401|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687645 90.2    2637877 140.9  2637877 140.9
Vcells 8039644 61.4   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 23.28804| 23.32465| 23.37821| 23.34262| 23.36132|  24.08931|
|2  |meanOver_no_refine | 23.28654| 23.32520| 23.42201| 23.34791| 23.38781|  25.44551|
|4  |mean.default+[()   | 69.55412| 74.18450| 80.87123| 77.01284| 81.64435| 353.83462|
|3  |mean+[()           | 76.41532| 78.44861| 82.77554| 81.92160| 87.11774|  91.89477|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |meanOver           | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |meanOver_no_refine | 0.9999359| 1.000024| 1.001874| 1.000227| 1.001134|  1.056299|
|4  |mean.default+[()   | 2.9866890| 3.180519| 3.459257| 3.299237| 3.494852| 14.688449|
|3  |mean+[()           | 3.2813126| 3.363335| 3.540713| 3.509529| 3.729145|  3.814753|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1687657 90.2    2637877 140.9  2637877 140.9
Vcells 9040579 69.0   20710335 158.1 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  41.01494|  41.05513|  41.10898|  41.07751|  41.10575|  41.36414|
|1  |meanOver           |  41.00331|  41.05712|  41.12130|  41.07956|  41.15207|  41.48146|
|4  |mean.default+[()   | 140.72791| 147.15524| 176.13998| 149.61096| 159.18711| 441.84295|
|3  |mean+[()           | 147.87262| 156.76688| 166.23545| 159.04520| 163.33220| 439.22980|


|   |expr               |       min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 0.9997164| 1.000048| 1.000300| 1.000050| 1.001127|  1.002836|
|4  |mean.default+[()   | 3.4311376| 3.584332| 4.284708| 3.642162| 3.872623| 10.681788|
|3  |mean+[()           | 3.6053354| 3.818448| 4.043775| 3.871832| 3.973463| 10.618614|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687660 90.2    2637877 140.9  2637877 140.9
Vcells 11040572 84.3   25517430 194.7 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  78.93142|  79.01329|  79.10552|  79.04288|  79.17621|  79.63956|
|1  |meanOver           |  78.95001|  79.01030|  79.12200|  79.04652|  79.13537|  80.48621|
|4  |mean.default+[()   | 282.68501| 300.15001| 327.19409| 305.62833| 309.00415| 609.12704|
|3  |mean+[()           | 299.47871| 316.11005| 339.23756| 322.30754| 333.19697| 620.29765|


|   |expr               |      min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |meanOver           | 1.000235| 0.9999621| 1.000208| 1.000046| 0.9994842| 1.010631|
|4  |mean.default+[()   | 3.581400| 3.7987280| 4.136173| 3.866614| 3.9027395| 7.648549|
|3  |mean+[()           | 3.794163| 4.0007198| 4.288418| 4.077629| 4.2082963| 7.788813|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on integer+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,integer,n=10000000,0.8,benchmark.png)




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


#### All elements
```r
> x <- data[["n=1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687626  90.2    2637877 140.9  2637877 140.9
Vcells 16596011 126.7   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.014349| 0.0147840| 0.0151385| 0.0149560| 0.0151765| 0.027970|
|1  |meanOver           | 0.021960| 0.0223595| 0.0230111| 0.0225350| 0.0228010| 0.060400|
|4  |mean.default       | 0.022515| 0.0230075| 0.0279091| 0.0234510| 0.0346640| 0.051537|
|3  |mean               | 0.031022| 0.0315690| 0.0325680| 0.0318435| 0.0321540| 0.068121|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.530420| 1.512412| 1.520038| 1.506753| 1.502389| 2.159457|
|4  |mean.default       | 1.569099| 1.556243| 1.843582| 1.567999| 2.284058| 1.842581|
|3  |mean               | 2.161963| 2.135349| 2.151334| 2.129145| 2.118670| 2.435502|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687693 90.2    2637877 140.9  2637877 140.9
Vcells 12597317 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.009576| 0.0099975| 0.0103133| 0.0102365| 0.0105295| 0.013261|
|1  |meanOver           | 0.011606| 0.0119595| 0.0126006| 0.0122550| 0.0125635| 0.043171|
|4  |mean.default+[()   | 0.016225| 0.0168800| 0.0173407| 0.0171125| 0.0174475| 0.033137|
|3  |mean+[()           | 0.026063| 0.0268765| 0.0281460| 0.0272000| 0.0276980| 0.075605|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.211988| 1.196249| 1.221782| 1.197186| 1.193172| 3.255486|
|4  |mean.default+[()   | 1.694340| 1.688422| 1.681396| 1.671714| 1.657011| 2.498831|
|3  |mean+[()           | 2.721700| 2.688322| 2.729096| 2.657158| 2.630514| 5.701305|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687705 90.2    2637877 140.9  2637877 140.9
Vcells 12597425 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.011482| 0.0117880| 0.0124051| 0.0119685| 0.0122350| 0.044023|
|1  |meanOver           | 0.015013| 0.0155355| 0.0158570| 0.0157755| 0.0159980| 0.019219|
|4  |mean.default+[()   | 0.024308| 0.0248650| 0.0253219| 0.0251540| 0.0254280| 0.041782|
|3  |mean+[()           | 0.033977| 0.0347550| 0.0356874| 0.0350935| 0.0356395| 0.071847|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.307525| 1.317908| 1.278270| 1.318085| 1.307560| 0.4365672|
|4  |mean.default+[()   | 2.117053| 2.109348| 2.041252| 2.101684| 2.078300| 0.9490948|
|3  |mean+[()           | 2.959154| 2.948337| 2.876835| 2.932155| 2.912914| 1.6320333|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687717 90.2    2637877 140.9  2637877 140.9
Vcells 12597633 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.014549| 0.015264| 0.0159667| 0.0155040| 0.0157830| 0.045751|
|1  |meanOver           | 0.022414| 0.022828| 0.0231221| 0.0230515| 0.0232715| 0.025935|
|4  |mean.default+[()   | 0.039837| 0.040572| 0.0412404| 0.0409030| 0.0413005| 0.055946|
|3  |mean+[()           | 0.049959| 0.050513| 0.0515578| 0.0507325| 0.0511990| 0.085424|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |meanOver           | 1.540587| 1.495545| 1.448143| 1.486810| 1.474466| 0.5668729|
|4  |mean.default+[()   | 2.738126| 2.658019| 2.582899| 2.638222| 2.616771| 1.2228367|
|3  |mean+[()           | 3.433844| 3.309290| 3.229084| 3.272220| 3.243933| 1.8671504|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000,0.8,benchmark.png)


### n=10000 vector


#### All elements
```r
> x <- data[["n=10000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687674 90.2    2637877 140.9  2637877 140.9
Vcells 12597557 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.082854| 0.0833725| 0.0841282| 0.0835795| 0.0838555| 0.115174|
|1  |meanOver           | 0.159166| 0.1598430| 0.1607190| 0.1601870| 0.1606275| 0.175421|
|3  |mean               | 0.274358| 0.3215490| 0.3298599| 0.3338250| 0.3387900| 0.382070|
|4  |mean.default       | 0.296412| 0.3447490| 0.3413428| 0.3451885| 0.3454345| 0.362726|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.921042| 1.917215| 1.910407| 1.916582| 1.915527| 1.523095|
|3  |mean               | 3.311343| 3.856775| 3.920921| 3.994101| 4.040164| 3.317329|
|4  |mean.default       | 3.577522| 4.135045| 4.057415| 4.130062| 4.119402| 3.149374|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687741 90.2    2637877 140.9  2637877 140.9
Vcells 12599586 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.026218| 0.0268945| 0.0272614| 0.0271340| 0.0274655| 0.030729|
|1  |meanOver           | 0.045156| 0.0457455| 0.0466415| 0.0459840| 0.0464935| 0.076248|
|4  |mean.default+[()   | 0.088477| 0.0896350| 0.0913660| 0.0901290| 0.0910780| 0.114335|
|3  |mean+[()           | 0.098319| 0.0997900| 0.1040864| 0.1002955| 0.1029570| 0.164514|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.722328| 1.700924| 1.710897| 1.694700| 1.692796| 2.481304|
|4  |mean.default+[()   | 3.374666| 3.332838| 3.351477| 3.321626| 3.316088| 3.720752|
|3  |mean+[()           | 3.750057| 3.710424| 3.818085| 3.696303| 3.748594| 5.353705|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687753 90.2    2637877 140.9  2637877 140.9
Vcells 12600594 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.043890| 0.0443625| 0.0447075| 0.044627| 0.0449980| 0.047826|
|1  |meanOver           | 0.080082| 0.0807105| 0.0819446| 0.081075| 0.0817355| 0.126163|
|4  |mean.default+[()   | 0.166989| 0.1688450| 0.1805003| 0.172236| 0.1939800| 0.221558|
|3  |mean+[()           | 0.177419| 0.1802980| 0.1972448| 0.188297| 0.2145625| 0.234187|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.824607| 1.819341| 1.832903| 1.816725| 1.816425| 2.637958|
|4  |mean.default+[()   | 3.804716| 3.806030| 4.037358| 3.859457| 4.310858| 4.632585|
|3  |mean+[()           | 4.042356| 4.064198| 4.411891| 4.219352| 4.768268| 4.896646|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687765 90.2    2637877 140.9  2637877 140.9
Vcells 12602602 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.079565| 0.0799625| 0.0809449| 0.0803960| 0.0808250| 0.121523|
|1  |meanOver           | 0.151549| 0.1522040| 0.1532644| 0.1527865| 0.1539340| 0.162126|
|4  |mean.default+[()   | 0.325620| 0.3278170| 0.3491510| 0.3310795| 0.3643985| 0.428620|
|3  |mean+[()           | 0.336221| 0.3431470| 0.3805370| 0.3817525| 0.4170550| 0.439172|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.904719| 1.903442| 1.893441| 1.900424| 1.904535| 1.334118|
|4  |mean.default+[()   | 4.092503| 4.099634| 4.313441| 4.118109| 4.508488| 3.527069|
|3  |mean+[()           | 4.225740| 4.291349| 4.701186| 4.748402| 5.159975| 3.613900|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000,0.8,benchmark.png)


### n=100000 vector


#### All elements
```r
> x <- data[["n=100000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687722 90.2    2637877 140.9  2637877 140.9
Vcells 12602526 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|       lq|      mean|   median|        uq|      max|
|:--|:------------------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.768300| 0.770573| 0.7721635| 0.771664| 0.7730695| 0.784102|
|1  |meanOver           | 1.534922| 1.537445| 1.5409181| 1.538564| 1.5405185| 1.573337|
|3  |mean               | 3.140988| 3.203693| 3.2462641| 3.248819| 3.2940150| 3.336205|
|4  |mean.default       | 3.215259| 3.281137| 3.3079440| 3.304705| 3.3368210| 3.407337|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.997816| 1.995197| 1.995585| 1.993826| 1.992730| 2.006546|
|3  |mean               | 4.088231| 4.157547| 4.204115| 4.210147| 4.260956| 4.254810|
|4  |mean.default       | 4.184900| 4.258049| 4.283994| 4.282571| 4.316327| 4.345528|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687789 90.2    2637877 140.9  2637877 140.9
Vcells 12608618 96.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.196961| 0.1988605| 0.2013460| 0.2001475| 0.2024830| 0.235578|
|1  |meanOver           | 0.385276| 0.3881340| 0.3907985| 0.3898140| 0.3917770| 0.406441|
|4  |mean.default+[()   | 0.821278| 0.8373145| 0.8797441| 0.8473495| 0.8862485| 1.051320|
|3  |mean+[()           | 0.838162| 0.8588625| 0.9607125| 0.9753905| 1.0495685| 1.085558|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.956103| 1.951790| 1.940930| 1.947634| 1.934864| 1.725293|
|4  |mean.default+[()   | 4.169749| 4.210562| 4.369316| 4.233625| 4.376903| 4.462726|
|3  |mean+[()           | 4.255472| 4.318919| 4.771452| 4.873358| 5.183490| 4.608062|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687801 90.2    2637877 140.9  2637877 140.9
Vcells 12620234 96.3   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|      max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |meanOver_no_refine | 0.369500| 0.3706285| 0.3750019| 0.3730705| 0.3749195| 0.486165|
|1  |meanOver           | 0.732676| 0.7360430| 0.7390870| 0.7376490| 0.7412485| 0.765596|
|4  |mean.default+[()   | 1.617183| 1.6620360| 1.8369051| 1.9057785| 1.9417970| 2.074823|
|3  |mean+[()           | 1.644955| 1.8715280| 1.9183985| 1.9594230| 1.9965445| 2.104269|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.982885| 1.985932| 1.970889| 1.977237| 1.977087| 1.574766|
|4  |mean.default+[()   | 4.376679| 4.484372| 4.898388| 5.108360| 5.179237| 4.267734|
|3  |mean+[()           | 4.451840| 5.049606| 5.115703| 5.252152| 5.325262| 4.328302|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687813 90.2    2637877 140.9  2637877 140.9
Vcells 12640242 96.5   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|     mean|   median|        uq|      max|
|:--|:------------------|--------:|---------:|--------:|--------:|---------:|--------:|
|2  |meanOver_no_refine | 0.725704| 0.7303385| 0.737984| 0.737373| 0.7415645| 0.824087|
|1  |meanOver           | 1.448850| 1.4524765| 1.461048| 1.460664| 1.4659105| 1.515420|
|4  |mean.default+[()   | 3.272711| 3.3445005| 3.676412| 3.791040| 3.8117420| 4.155734|
|3  |mean+[()           | 3.309249| 3.7066570| 3.812862| 3.870884| 3.9192785| 7.952447|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.996475| 1.988772| 1.979783| 1.980903| 1.976781| 1.838908|
|4  |mean.default+[()   | 4.509705| 4.579384| 4.981697| 5.141279| 5.140136| 5.042834|
|3  |mean+[()           | 4.560053| 5.075259| 5.166592| 5.249560| 5.285149| 9.650009|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=100000,0.8,benchmark.png)


### n=1000000 vector


#### All elements
```r
> x <- data[["n=1000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687770 90.2    2637877 140.9  2637877 140.9
Vcells 12640166 96.5   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|     mean|    median|        uq|      max|
|:--|:------------------|---------:|---------:|--------:|---------:|---------:|--------:|
|2  |meanOver_no_refine |  7.727422|  7.740203|  7.75726|  7.746867|  7.763064|  7.91757|
|1  |meanOver           | 15.409800| 15.430396| 15.46227| 15.439783| 15.468386| 15.73580|
|3  |mean               | 22.268926| 22.372612| 22.44585| 22.424418| 22.505986| 22.95350|
|4  |mean.default       | 22.492309| 22.534490| 22.58978| 22.564757| 22.623876| 23.12240|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.994171| 1.993539| 1.993264| 1.993036| 1.992562| 1.987453|
|3  |mean               | 2.881805| 2.890442| 2.893528| 2.894643| 2.899112| 2.899058|
|4  |mean.default       | 2.910713| 2.911357| 2.912082| 2.912759| 2.914297| 2.920391|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687837 90.2    2637877 140.9  2637877 140.9
Vcells 12700258 96.9   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |      min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine | 3.247150|  3.334445|  3.367387|  3.385391|  3.404158|  3.540516|
|1  |meanOver           | 6.388639|  6.450691|  6.547320|  6.579813|  6.627025|  6.696129|
|4  |mean.default+[()   | 9.853156|  9.926789| 10.434858| 10.037128| 11.050007| 14.846369|
|3  |mean+[()           | 9.967940| 10.195471| 10.759417| 10.289075| 11.576818| 14.574429|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.967460| 1.934562| 1.944333| 1.943590| 1.946744| 1.891286|
|4  |mean.default+[()   | 3.034401| 2.977044| 3.098800| 2.964835| 3.246032| 4.193278|
|3  |mean+[()           | 3.069750| 3.057622| 3.195183| 3.039258| 3.400787| 4.116470|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687849 90.2    2637877 140.9  2637877 140.9
Vcells 12800266 97.7   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|        max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |meanOver_no_refine |  4.393399|  4.416294|  4.437471|  4.443709|  4.457660|   4.495600|
|1  |meanOver           |  8.704851|  8.734004|  8.756904|  8.748071|  8.775836|   8.885447|
|4  |mean.default+[()   | 17.128358| 17.320210| 20.710572| 17.448397| 17.730187| 301.620045|
|3  |mean+[()           | 17.381046| 17.768552| 18.614297| 17.940308| 18.183266|  23.988949|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.981348| 1.977677| 1.973400| 1.968641| 1.968709|  1.976476|
|4  |mean.default+[()   | 3.898658| 3.921888| 4.667202| 3.926539| 3.977465| 67.092278|
|3  |mean+[()           | 3.956173| 4.023408| 4.194799| 4.037237| 4.079106|  5.336095|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687861 90.2    2637877 140.9  2637877 140.9
Vcells 13000274 99.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|   median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|--------:|---------:|---------:|
|2  |meanOver_no_refine |  7.796947|  7.819749|  7.847486|  7.84753|  7.864015|  7.997887|
|1  |meanOver           | 15.540162| 15.569665| 15.604204| 15.59994| 15.620215| 15.784339|
|4  |mean.default+[()   | 33.661406| 34.702643| 36.040148| 35.09761| 35.719370| 45.692887|
|3  |mean+[()           | 34.554549| 35.153118| 35.922764| 35.36641| 35.635993| 44.370530|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.993109| 1.991070| 1.988434| 1.987880| 1.986290| 1.973564|
|4  |mean.default+[()   | 4.317255| 4.437821| 4.592573| 4.472441| 4.542129| 5.713120|
|3  |mean+[()           | 4.431805| 4.495428| 4.577615| 4.506694| 4.531526| 5.547782|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=1000000,0.8,benchmark.png)


### n=10000000 vector


#### All elements
```r
> x <- data[["n=10000000"]]
> gc()
           used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687818 90.2    2637877 140.9  2637877 140.9
Vcells 13000198 99.2   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, refine = TRUE), 
+     meanOver_no_refine = meanOver(x, refine = FALSE), mean = mean(x), 
+     mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  80.67699|  80.71858|  80.91039|  80.82353|  81.10776|  81.91047|
|1  |meanOver           | 161.15192| 161.31563| 161.75965| 161.82403| 162.03902| 165.91809|
|3  |mean               | 230.18657| 230.70897| 231.22985| 231.16520| 231.54317| 239.08021|
|4  |mean.default       | 231.62781| 232.96047| 233.31221| 233.25774| 233.46185| 244.33008|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.997496| 1.998494| 1.999245| 2.002190| 1.997824| 2.025603|
|3  |mean               | 2.853188| 2.858189| 2.857851| 2.860123| 2.854760| 2.918799|
|4  |mean.default       | 2.871052| 2.886082| 2.883588| 2.886013| 2.878416| 2.982892|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean() and mean.default() on n=10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,n=10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687885  90.2    2637877 140.9  2637877 140.9
Vcells 13602235 103.8   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  34.38350|  34.46927|  34.53047|  34.50502|  34.56979|  35.12174|
|1  |meanOver           |  67.78124|  67.96978|  68.07166|  68.04503|  68.13001|  68.60030|
|4  |mean.default+[()   | 101.44680| 103.04662| 111.30611| 103.81010| 107.53155| 391.91298|
|3  |mean+[()           | 103.18219| 104.09377| 106.99639| 104.67805| 108.88474| 119.43221|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.971331| 1.971895| 1.971351| 1.972033| 1.970796|  1.953215|
|4  |mean.default+[()   | 2.950450| 2.989522| 3.223417| 3.008550| 3.110564| 11.158701|
|3  |mean+[()           | 3.000922| 3.019901| 3.098608| 3.033705| 3.149707|  3.400521|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687897  90.2    2637877 140.9  2637877 140.9
Vcells 14602243 111.5   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  44.33392|  44.40085|  44.45645|  44.43042|  44.46373|  44.77617|
|1  |meanOver           |  88.09085|  88.21137|  88.31167|  88.26097|  88.39031|  88.82481|
|4  |mean.default+[()   | 177.14517| 180.84797| 199.38154| 183.46983| 184.82894| 464.99574|
|3  |mean+[()           | 179.68389| 181.73062| 198.32284| 185.42220| 186.19200| 466.04226|


|   |expr               |      min|       lq|     mean|   median|       uq|       max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |meanOver           | 1.986985| 1.986705| 1.986476| 1.986499| 1.987919|  1.983752|
|4  |mean.default+[()   | 3.995703| 4.073075| 4.484873| 4.129374| 4.156847| 10.384894|
|3  |mean+[()           | 4.052967| 4.092954| 4.461058| 4.173317| 4.187503| 10.408266|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n=10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), 
+     replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  1687909  90.2    2637877 140.9  2637877 140.9
Vcells 16602251 126.7   30700916 234.3 46816319 357.2
> stats <- microbenchmark(meanOver = meanOver(x, idxs = idxs, 
+     refine = TRUE), meanOver_no_refine = meanOver(x, idxs = idxs, 
+     refine = FALSE), `mean+[()` = meanOver_R_v1(x, idxs = idxs), 
+     `mean.default+[()` = meanOver_R_v2(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr               |       min|        lq|      mean|    median|        uq|       max|
|:--|:------------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |meanOver_no_refine |  77.72093|  77.76086|  77.91105|  77.78322|  77.92647|  83.69033|
|1  |meanOver           | 155.40977| 155.50358| 155.72467| 155.57544| 155.79357| 159.82783|
|4  |mean.default+[()   | 364.80015| 371.47431| 438.08253| 375.15750| 380.29290| 661.37672|
|3  |mean+[()           | 369.78891| 372.72560| 412.54180| 376.30744| 381.02125| 662.63804|


|   |expr               |      min|       lq|     mean|   median|       uq|      max|
|:--|:------------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |meanOver_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |meanOver           | 1.999587| 1.999767| 1.998750| 2.000116| 1.999238| 1.909753|
|4  |mean.default+[()   | 4.693718| 4.777138| 5.622855| 4.823116| 4.880151| 7.902666|
|3  |mean+[()           | 4.757906| 4.793229| 5.295036| 4.837900| 4.889497| 7.917738|
_Figure: Benchmarking of meanOver(), meanOver_no_refine(), mean+[()() and mean.default+[()() on double+n=10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/meanOver,double,n=10000000,0.8,benchmark.png)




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
Total processing time was 9.53 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('meanOver')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2015-10-27 12:14:28 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



