




[matrixStats]: Benchmark report

---------------------------------------



# mean2() benchmarks

This report benchmark the performance of mean2() against alternative methods.

## Alternative methods

* mean() + [()
* mean.default() + [() - avoids method dispatching

as below

```r
> mean2_R_v1 <- function(x, na.rm = FALSE, idxs) {
+     mean(x[idxs], na.rm = na.rm)
+ }
```
and
```r
> mean2_R_v2 <- function(x, na.rm = FALSE, idxs) {
+     mean.default(x[idxs], na.rm = na.rm)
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


#### All elements
```r
> x <- data[["n = 1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076014 164.3    5723390 305.7  5723390 305.7
Vcells 32242534 246.0   56857464 433.8 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.001521| 0.0015765| 0.0017237| 0.0016075| 0.0016995| 0.009263|
|2  |mean2_no_refine | 0.001711| 0.0017400| 0.0018255| 0.0017955| 0.0018865| 0.002131|
|1  |mean2           | 0.001713| 0.0017455| 0.0019378| 0.0018100| 0.0018755| 0.012418|
|3  |mean            | 0.002813| 0.0029390| 0.0032102| 0.0030240| 0.0031500| 0.018411|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |mean2_no_refine | 1.124918| 1.103711| 1.059048| 1.116952| 1.110032| 0.2300551|
|1  |mean2           | 1.126233| 1.107199| 1.124217| 1.125972| 1.103560| 1.3406024|
|3  |mean            | 1.849441| 1.864256| 1.862428| 1.881182| 1.853486| 1.9875850|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3073934 164.2    5723390 305.7  5723390 305.7
Vcells 10607605  81.0   45485972 347.1 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.001115| 0.0011815| 0.0013021| 0.0012870| 0.0013940| 0.001684|
|2  |mean2_no_refine  | 0.001116| 0.0011555| 0.0014135| 0.0012895| 0.0014010| 0.012427|
|4  |mean.default+[() | 0.001895| 0.0021370| 0.0023649| 0.0022585| 0.0023995| 0.010036|
|3  |mean+[()         | 0.003687| 0.0038910| 0.0042386| 0.0040310| 0.0041795| 0.020021|


|   |expr             |      min|        lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|---------:|--------:|--------:|--------:|---------:|
|1  |mean2            | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |mean2_no_refine  | 1.000897| 0.9779941| 1.085586| 1.001942| 1.005022|  7.379454|
|4  |mean.default+[() | 1.699552| 1.8087177| 1.816226| 1.754856| 1.721306|  5.959620|
|3  |mean+[()         | 3.306726| 3.2932713| 3.255266| 3.132090| 2.998207| 11.888955|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074018 164.2    5723390 305.7  5723390 305.7
Vcells 10608281  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.001484| 0.0015465| 0.0016905| 0.0016690| 0.0017535| 0.003225|
|2  |mean2_no_refine  | 0.001482| 0.0015530| 0.0020100| 0.0016910| 0.0018150| 0.031033|
|4  |mean.default+[() | 0.002480| 0.0026785| 0.0030587| 0.0028055| 0.0029860| 0.022047|
|3  |mean+[()         | 0.004213| 0.0045265| 0.0049747| 0.0046370| 0.0047950| 0.034620|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|1  |mean2            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |mean2_no_refine  | 0.9986523| 1.004203| 1.188953| 1.013181| 1.035073|  9.622636|
|4  |mean.default+[() | 1.6711590| 1.731975| 1.809308| 1.680947| 1.702880|  6.836279|
|3  |mean+[()         | 2.8389488| 2.926932| 2.942675| 2.778310| 2.734531| 10.734884|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074099 164.2    5723390 305.7  5723390 305.7
Vcells 10608535  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.002202| 0.0022700| 0.0024023| 0.0024030| 0.0024810| 0.002972|
|1  |mean2            | 0.002206| 0.0022870| 0.0025086| 0.0024050| 0.0024750| 0.012501|
|4  |mean.default+[() | 0.003468| 0.0036655| 0.0038857| 0.0037710| 0.0039655| 0.006854|
|3  |mean+[()         | 0.005196| 0.0054625| 0.0061110| 0.0055905| 0.0057675| 0.051634|


|   |expr             |      min|       lq|     mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|  1.000000|
|1  |mean2            | 1.001817| 1.007489| 1.044215| 1.000832| 0.9975816|  4.206258|
|4  |mean.default+[() | 1.574932| 1.614758| 1.617488| 1.569288| 1.5983474|  2.306191|
|3  |mean+[()         | 2.359673| 2.406388| 2.543793| 2.326467| 2.3246675| 17.373486|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074109 164.2    5723390 305.7  5723390 305.7
Vcells 10608316  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.008632| 0.0087550| 0.0088272| 0.0088085| 0.0088640| 0.009884|
|3  |mean            | 0.010117| 0.0103500| 0.0107569| 0.0104680| 0.0105835| 0.034230|
|2  |mean2_no_refine | 0.011080| 0.0111480| 0.0112278| 0.0112025| 0.0112820| 0.011604|
|1  |mean2           | 0.011085| 0.0111645| 0.0113218| 0.0112205| 0.0112860| 0.018810|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.172034| 1.182182| 1.218613| 1.188398| 1.193987| 3.463173|
|2  |mean2_no_refine | 1.283596| 1.273330| 1.271967| 1.271783| 1.272789| 1.174019|
|1  |mean2           | 1.284175| 1.275214| 1.282612| 1.273826| 1.273240| 1.903076|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074261 164.2    5723390 305.7  5723390 305.7
Vcells 10609708  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.004482| 0.0045615| 0.0047648| 0.0046775| 0.0047510| 0.014159|
|2  |mean2_no_refine  | 0.004495| 0.0045790| 0.0047080| 0.0046775| 0.0047910| 0.005307|
|4  |mean.default+[() | 0.006432| 0.0067065| 0.0070151| 0.0068155| 0.0069490| 0.010384|
|3  |mean+[()         | 0.008272| 0.0086310| 0.0093322| 0.0087890| 0.0090395| 0.049723|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |mean2            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |mean2_no_refine  | 1.002900| 1.003837| 0.9880709| 1.000000| 1.008419| 0.3748146|
|4  |mean.default+[() | 1.435074| 1.470240| 1.4722603| 1.457082| 1.462639| 0.7333851|
|3  |mean+[()         | 1.845605| 1.892141| 1.9585526| 1.878995| 1.902652| 3.5117593|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074342 164.2    5723390 305.7  5723390 305.7
Vcells 10611064  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.007954| 0.0082450| 0.0083824| 0.0083590| 0.0084675| 0.010677|
|2  |mean2_no_refine  | 0.008016| 0.0082490| 0.0084939| 0.0083600| 0.0084605| 0.017836|
|4  |mean.default+[() | 0.011011| 0.0114290| 0.0117679| 0.0115875| 0.0117315| 0.025723|
|3  |mean+[()         | 0.012898| 0.0134035| 0.0141146| 0.0135830| 0.0137995| 0.046401|


|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |mean2            | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |mean2_no_refine  | 1.007795| 1.000485| 1.013302| 1.000120| 0.9991733| 1.670507|
|4  |mean.default+[() | 1.384335| 1.386173| 1.403874| 1.386230| 1.3854739| 2.409197|
|3  |mean+[()         | 1.621574| 1.625652| 1.683836| 1.624955| 1.6297018| 4.345884|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074423 164.2    5723390 305.7  5723390 305.7
Vcells 10613484  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.015441| 0.0155725| 0.0158630| 0.0156595| 0.0157800| 0.034229|
|1  |mean2            | 0.015421| 0.0155370| 0.0156937| 0.0156700| 0.0158050| 0.016610|
|4  |mean.default+[() | 0.020688| 0.0210330| 0.0213131| 0.0211400| 0.0212875| 0.029725|
|3  |mean+[()         | 0.022652| 0.0231155| 0.0238902| 0.0233125| 0.0235540| 0.039525|


|   |expr             |       min|        lq|      mean|   median|       uq|       max|
|:--|:----------------|---------:|---------:|---------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.9987047| 0.9977203| 0.9893261| 1.000671| 1.001584| 0.4852610|
|4  |mean.default+[() | 1.3398096| 1.3506502| 1.3435697| 1.349979| 1.349018| 0.8684157|
|3  |mean+[()         | 1.4670034| 1.4843795| 1.5060291| 1.488713| 1.492649| 1.1547226|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074433 164.2    5723390 305.7  5723390 305.7
Vcells 10613492  81.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.079296| 0.0797195| 0.0798416| 0.0797910| 0.0798805| 0.082035|
|3  |mean            | 0.081839| 0.0820475| 0.0824739| 0.0821365| 0.0822575| 0.101887|
|2  |mean2_no_refine | 0.104093| 0.1041760| 0.1045463| 0.1042365| 0.1043015| 0.124485|
|1  |mean2           | 0.104086| 0.1041670| 0.1043118| 0.1042395| 0.1043365| 0.106254|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.032070| 1.029202| 1.032969| 1.029395| 1.029757| 1.241994|
|2  |mean2_no_refine | 1.312714| 1.306782| 1.309422| 1.306369| 1.305719| 1.517462|
|1  |mean2           | 1.312626| 1.306669| 1.306486| 1.306407| 1.306157| 1.295228|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074585 164.3    5723390 305.7  5723390 305.7
Vcells 10620030  81.1   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.037438| 0.0375050| 0.0377379| 0.0375555| 0.0376795| 0.048949|
|2  |mean2_no_refine  | 0.037444| 0.0375210| 0.0379917| 0.0375610| 0.0376490| 0.060513|
|4  |mean.default+[() | 0.050772| 0.0511590| 0.0516099| 0.0513905| 0.0516810| 0.055595|
|3  |mean+[()         | 0.052852| 0.0533815| 0.0545901| 0.0535870| 0.0539365| 0.113331|


|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |mean2            | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |mean2_no_refine  | 1.000160| 1.000427| 1.006725| 1.000146| 0.9991905| 1.236246|
|4  |mean.default+[() | 1.356162| 1.364058| 1.367588| 1.368388| 1.3715946| 1.135774|
|3  |mean+[()         | 1.411721| 1.423317| 1.446558| 1.426875| 1.4314548| 2.315287|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074666 164.3    5723390 305.7  5723390 305.7
Vcells 10630607  81.2   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.073458| 0.0735560| 0.0765002| 0.0736580| 0.0757235| 0.146872|
|1  |mean2            | 0.073439| 0.0735680| 0.0755301| 0.0737610| 0.0767335| 0.086163|
|4  |mean.default+[() | 0.096532| 0.0972355| 0.0998888| 0.0977175| 0.0998355| 0.117297|
|3  |mean+[()         | 0.098976| 0.0995110| 0.1032536| 0.0999120| 0.1026255| 0.160724|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.9997413| 1.000163| 0.987320| 1.001398| 1.013338| 0.5866537|
|4  |mean.default+[() | 1.3141115| 1.321925| 1.305733| 1.326638| 1.318422| 0.7986342|
|3  |mean+[()         | 1.3473822| 1.352860| 1.349717| 1.356431| 1.355266| 1.0943134|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074747 164.3    5723390 305.7  5723390 305.7
Vcells 10650661  81.3   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.145450| 0.1455225| 0.1466837| 0.1455860| 0.1457155| 0.212015|
|2  |mean2_no_refine  | 0.145430| 0.1455520| 0.1490254| 0.1456190| 0.1458540| 0.221192|
|4  |mean.default+[() | 0.188622| 0.1894240| 0.2034325| 0.1899950| 0.1919350| 0.297127|
|3  |mean+[()         | 0.190907| 0.1918800| 0.2069296| 0.1923505| 0.1947075| 0.288266|


|   |expr             |       min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|--------:|
|1  |mean2            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |mean2_no_refine  | 0.9998625| 1.000203| 1.015964| 1.000227| 1.000951| 1.043285|
|4  |mean.default+[() | 1.2968168| 1.301682| 1.386879| 1.305036| 1.317190| 1.401443|
|3  |mean+[()         | 1.3125266| 1.318559| 1.410720| 1.321216| 1.336217| 1.359649|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074757 164.3    5723390 305.7  5723390 305.7
Vcells 10650859  81.3   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|4  |mean.default    | 0.768749| 0.786279| 0.7886880| 0.787083| 0.789173| 0.810213|
|3  |mean            | 0.787638| 0.790655| 0.7941741| 0.792339| 0.794241| 0.852166|
|2  |mean2_no_refine | 1.005877| 1.029580| 1.0323863| 1.029935| 1.032166| 1.110743|
|1  |mean2           | 1.029400| 1.029610| 1.0326610| 1.030466| 1.032352| 1.067314|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.024571| 1.005565| 1.006956| 1.006678| 1.006422| 1.051780|
|2  |mean2_no_refine | 1.308460| 1.309433| 1.308992| 1.308547| 1.307908| 1.370927|
|1  |mean2           | 1.339059| 1.309472| 1.309340| 1.309222| 1.308143| 1.317325|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074909 164.3    5723390 305.7  5723390 305.7
Vcells 10711397  81.8   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |mean2            | 0.371218| 0.530683| 0.5989222| 0.557712| 0.6672030| 1.404224|
|2  |mean2_no_refine  | 0.474830| 0.531323| 0.5986347| 0.564289| 0.6326405| 1.206699|
|4  |mean.default+[() | 0.500068| 0.763257| 1.0310469| 1.039896| 1.1733770| 2.110350|
|3  |mean+[()         | 0.506650| 0.766692| 1.0522157| 1.066423| 1.2089800| 2.202412|


|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |mean2            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |mean2_no_refine  | 1.279114| 1.001206| 0.9995201| 1.011793| 0.9481979| 0.8593351|
|4  |mean.default+[() | 1.347101| 1.438254| 1.7215040| 1.864574| 1.7586507| 1.5028585|
|3  |mean+[()         | 1.364831| 1.444727| 1.7568488| 1.912140| 1.8120122| 1.5684193|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3074990 164.3    5723390 305.7  5723390 305.7
Vcells 10811453  82.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |mean2            | 0.722627| 0.7300705| 0.7482717| 0.744363| 0.754307| 0.978503|
|2  |mean2_no_refine  | 0.723098| 0.7316785| 0.7504325| 0.749054| 0.762668| 0.851437|
|4  |mean.default+[() | 0.958792| 0.9791285| 1.0730537| 0.999060| 1.017811| 5.098548|
|3  |mean+[()         | 0.967963| 0.9937000| 1.0876312| 1.009270| 1.034518| 1.503518|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |mean2            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |mean2_no_refine  | 1.000652| 1.002203| 1.002888| 1.006302| 1.011084| 0.8701425|
|4  |mean.default+[() | 1.326815| 1.341142| 1.434043| 1.342168| 1.349333| 5.2105594|
|3  |mean+[()         | 1.339506| 1.361101| 1.453524| 1.355885| 1.371482| 1.5365492|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075071 164.3    5723390 305.7  5723390 305.7
Vcells 11012264  84.1   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |mean2            | 1.446437| 1.460896| 1.501445| 1.488328| 1.524528| 1.845730|
|2  |mean2_no_refine  | 1.445376| 1.470884| 1.500514| 1.488638| 1.512229| 1.997026|
|3  |mean+[()         | 1.903246| 1.928197| 2.307429| 1.993372| 2.768720| 8.633641|
|4  |mean.default+[() | 1.904484| 1.928934| 2.416310| 2.008265| 2.766511| 8.771283|


|   |expr             |       min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|---------:|--------:|--------:|--------:|---------:|--------:|
|1  |mean2            | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |mean2_no_refine  | 0.9992665| 1.006837| 0.999380| 1.000209| 0.9919329| 1.081971|
|3  |mean+[()         | 1.3158167| 1.319873| 1.536806| 1.339337| 1.8161168| 4.677629|
|4  |mean.default+[() | 1.3166726| 1.320377| 1.609323| 1.349344| 1.8146678| 4.752203|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075081 164.3    5723390 305.7  5723390 305.7
Vcells 11011832  84.1   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|3  |mean            |  8.030184|  8.179156|  8.601394|  8.468861|  8.822088| 11.46392|
|4  |mean.default    |  7.973900|  8.142887|  8.673444|  8.540945|  8.982651| 10.35180|
|2  |mean2_no_refine | 10.382112| 10.455439| 10.796461| 10.511045| 10.763944| 13.57463|
|1  |mean2           | 10.384293| 10.456605| 10.861134| 10.531479| 10.842726| 13.13282|


|   |expr            |       min|        lq|     mean|   median|       uq|       max|
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|---------:|
|3  |mean            | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |mean.default    | 0.9929909| 0.9955656| 1.008377| 1.008512| 1.018200| 0.9029895|
|2  |mean2_no_refine | 1.2928859| 1.2783028| 1.255199| 1.241140| 1.220113| 1.1841176|
|1  |mean2           | 1.2931575| 1.2784454| 1.262718| 1.243553| 1.229043| 1.1455781|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075233 164.3    5723390 305.7  5723390 305.7
Vcells 11612370  88.6   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 4.327973| 4.494720|  4.995068| 4.595568|  5.330598|  9.280257|
|1  |mean2            | 4.297581| 4.559199|  5.132289| 4.846949|  5.385937|  8.183975|
|4  |mean.default+[() | 7.254734| 8.535345|  9.657479| 8.915493| 10.343520| 20.159628|
|3  |mean+[()         | 7.061722| 8.566463| 10.333514| 9.298603| 10.916605| 30.831240|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.9929778| 1.014345| 1.027471| 1.054701| 1.010382| 0.8818694|
|4  |mean.default+[() | 1.6762429| 1.898971| 1.933403| 1.940020| 1.940405| 2.1723135|
|3  |mean+[()         | 1.6316465| 1.905895| 2.068744| 2.023385| 2.047914| 3.3222399|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075308 164.3    5723390 305.7  5723390 305.7
Vcells 12613330  96.3   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_no_refine  |  7.562373|  8.189796|  8.630267|  8.323825|  8.469610|  14.59911|
|1  |mean2            |  7.542254|  8.240438|  8.500002|  8.328066|  8.422757|  12.64521|
|4  |mean.default+[() | 11.177507| 15.111427| 16.210231| 15.342555| 15.806743|  27.56764|
|3  |mean+[()         | 11.220136| 15.149159| 19.029069| 15.476047| 16.798747| 271.10142|


|   |expr             |       min|       lq|     mean|   median|        uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|  1.000000|
|1  |mean2            | 0.9973396| 1.006184| 0.984906| 1.000509| 0.9944681|  0.866163|
|4  |mean.default+[() | 1.4780423| 1.845153| 1.878300| 1.843210| 1.8662892|  1.888310|
|3  |mean+[()         | 1.4836793| 1.849760| 2.204922| 1.859247| 1.9834143| 18.569719|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075395 164.3    5723390 305.7  5723390 305.7
Vcells 14613394 111.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 15.39361| 16.49617| 16.89762| 16.69478| 17.03551|  27.76918|
|1  |mean2            | 15.20871| 16.57935| 16.97765| 16.76580| 17.14689|  19.53482|
|4  |mean.default+[() | 20.03141| 27.00156| 32.96087| 29.45915| 30.33256| 249.52246|
|3  |mean+[()         | 20.29776| 27.44614| 31.68413| 29.55426| 31.26429| 262.89293|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.9879885| 1.005042| 1.004736| 1.004254| 1.006538| 0.7034714|
|4  |mean.default+[() | 1.3012806| 1.636838| 1.950622| 1.764572| 1.780548| 8.9855910|
|3  |mean+[()         | 1.3185833| 1.663788| 1.875064| 1.770269| 1.835242| 9.4670772|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000000,0.8,benchmark.png)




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


#### All elements
```r
> x <- data[["n = 1000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075405 164.3    5723390 305.7  5723390 305.7
Vcells 20168462 153.9   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.001713| 0.0017450| 0.0018349| 0.0017950| 0.0018855| 0.002284|
|4  |mean.default    | 0.002325| 0.0023775| 0.0024877| 0.0024080| 0.0025110| 0.006677|
|1  |mean2           | 0.002751| 0.0027850| 0.0030785| 0.0028635| 0.0029365| 0.022658|
|3  |mean            | 0.003731| 0.0038380| 0.0041126| 0.0039010| 0.0039795| 0.022147|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.357268| 1.362464| 1.355747| 1.341504| 1.331742| 2.923380|
|1  |mean2           | 1.605954| 1.595989| 1.677765| 1.595265| 1.557412| 9.920315|
|3  |mean            | 2.178050| 2.199427| 2.241316| 2.173259| 2.110581| 9.696585|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075554 164.3    5723390 305.7  5723390 305.7
Vcells 16170180 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.001132| 0.0012115| 0.0016412| 0.0013455| 0.0014425| 0.027576|
|1  |mean2            | 0.001363| 0.0014375| 0.0015713| 0.0015635| 0.0016455| 0.002400|
|4  |mean.default+[() | 0.002308| 0.0024765| 0.0027464| 0.0025575| 0.0027380| 0.017833|
|3  |mean+[()         | 0.003974| 0.0042795| 0.0046595| 0.0044275| 0.0045775| 0.025241|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.204064| 1.186546| 0.9573922| 1.162022| 1.140728| 0.0870322|
|4  |mean.default+[() | 2.038869| 2.044160| 1.6733587| 1.900780| 1.898094| 0.6466855|
|3  |mean+[()         | 3.510601| 3.532398| 2.8389825| 3.290598| 3.173310| 0.9153249|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075638 164.3    5723390 305.7  5723390 305.7
Vcells 16170341 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.001645| 0.0017165| 0.0020932| 0.0018755| 0.0019870| 0.024593|
|1  |mean2            | 0.002108| 0.0021675| 0.0023147| 0.0022980| 0.0023975| 0.003545|
|4  |mean.default+[() | 0.003103| 0.0033180| 0.0035110| 0.0034290| 0.0036245| 0.005982|
|3  |mean+[()         | 0.005070| 0.0053600| 0.0057980| 0.0054550| 0.0056240| 0.032720|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.281459| 1.262744| 1.105811| 1.225273| 1.206593| 0.1441467|
|4  |mean.default+[() | 1.886322| 1.933003| 1.677291| 1.828313| 1.824107| 0.2432399|
|3  |mean+[()         | 3.082067| 3.122633| 2.769875| 2.908558| 2.830398| 1.3304599|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075719 164.3    5723390 305.7  5723390 305.7
Vcells 16170595 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.002722| 0.0028165| 0.0029675| 0.0029625| 0.0030625| 0.003765|
|1  |mean2            | 0.003749| 0.0038615| 0.0041118| 0.0040115| 0.0041140| 0.014623|
|4  |mean.default+[() | 0.005044| 0.0052335| 0.0055396| 0.0053230| 0.0054875| 0.018353|
|3  |mean+[()         | 0.007269| 0.0075885| 0.0082348| 0.0077015| 0.0078525| 0.053908|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.377296| 1.371028| 1.385640| 1.354093| 1.343347|  3.883931|
|4  |mean.default+[() | 1.853049| 1.858157| 1.866788| 1.796793| 1.791837|  4.874635|
|3  |mean+[()         | 2.670463| 2.694301| 2.775027| 2.599662| 2.564082| 14.318194|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075729 164.3    5723390 305.7  5723390 305.7
Vcells 16170163 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.011121| 0.0113125| 0.0114522| 0.0114180| 0.0115150| 0.013463|
|4  |mean.default    | 0.016428| 0.0165245| 0.0166306| 0.0165975| 0.0166845| 0.017794|
|3  |mean            | 0.018159| 0.0184290| 0.0190097| 0.0185705| 0.0186865| 0.059845|
|1  |mean2           | 0.021483| 0.0216585| 0.0218476| 0.0217445| 0.0218495| 0.030923|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.477205| 1.460729| 1.452178| 1.453626| 1.448936| 1.321697|
|3  |mean            | 1.632857| 1.629083| 1.659923| 1.626423| 1.622796| 4.445146|
|1  |mean2           | 1.931751| 1.914564| 1.907728| 1.904405| 1.897482| 2.296888|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075878 164.3    5723390 305.7  5723390 305.7
Vcells 16172607 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.004570| 0.0047425| 0.0049220| 0.0048990| 0.0050020| 0.007675|
|1  |mean2            | 0.006634| 0.0067855| 0.0070762| 0.0069580| 0.0071035| 0.018899|
|4  |mean.default+[() | 0.008556| 0.0090250| 0.0092189| 0.0091415| 0.0092995| 0.013300|
|3  |mean+[()         | 0.010834| 0.0111540| 0.0119086| 0.0113015| 0.0115190| 0.053990|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.451641| 1.430786| 1.437650| 1.420290| 1.420132| 2.462410|
|4  |mean.default+[() | 1.872210| 1.903005| 1.872988| 1.865993| 1.859156| 1.732899|
|3  |mean+[()         | 2.370678| 2.351924| 2.419450| 2.306899| 2.302879| 7.034528|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3075962 164.3    5723390 305.7  5723390 305.7
Vcells 16173668 123.4   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.008252| 0.008393| 0.0086883| 0.0085130| 0.0086390| 0.024509|
|1  |mean2            | 0.012375| 0.012543| 0.0126804| 0.0126635| 0.0127575| 0.013495|
|4  |mean.default+[() | 0.015316| 0.015898| 0.0162386| 0.0160710| 0.0163025| 0.020485|
|3  |mean+[()         | 0.017480| 0.017987| 0.0188964| 0.0182355| 0.0185055| 0.073881|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.499637| 1.494460| 1.459489| 1.487548| 1.476733| 0.5506141|
|4  |mean.default+[() | 1.856035| 1.894197| 1.869019| 1.887819| 1.887082| 0.8358154|
|3  |mean+[()         | 2.118274| 2.143095| 2.174931| 2.142077| 2.142088| 3.0144437|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076043 164.3    5723390 305.7  5723390 305.7
Vcells 16175722 123.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.015592| 0.0157590| 0.0173481| 0.0158740| 0.0162320| 0.052545|
|1  |mean2            | 0.023838| 0.0239675| 0.0248976| 0.0240930| 0.0244410| 0.042495|
|4  |mean.default+[() | 0.027269| 0.0279510| 0.0314546| 0.0282945| 0.0325380| 0.073680|
|3  |mean+[()         | 0.029805| 0.0303355| 0.0349149| 0.0307855| 0.0375905| 0.071575|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.528861| 1.520877| 1.435178| 1.517765| 1.505729| 0.8087354|
|4  |mean.default+[() | 1.748910| 1.773653| 1.813146| 1.782443| 2.004559| 1.4022267|
|3  |mean+[()         | 1.911557| 1.924964| 2.012604| 1.939366| 2.315827| 1.3621658|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076053 164.3    5723390 305.7  5723390 305.7
Vcells 16175290 123.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.104178| 0.1042830| 0.1048004| 0.1043285| 0.1044005| 0.133983|
|4  |mean.default    | 0.155545| 0.1556300| 0.1558322| 0.1556865| 0.1558005| 0.158000|
|3  |mean            | 0.157756| 0.1579380| 0.1584375| 0.1580180| 0.1581570| 0.183571|
|1  |mean2           | 0.207055| 0.2071275| 0.2073876| 0.2071945| 0.2073530| 0.210237|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.493070| 1.492381| 1.486943| 1.492272| 1.492335| 1.179254|
|3  |mean            | 1.514293| 1.514513| 1.511802| 1.514620| 1.514906| 1.370107|
|1  |mean2           | 1.987512| 1.986206| 1.978882| 1.985982| 1.986130| 1.569132|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076202 164.3    5723390 305.7  5723390 305.7
Vcells 16181823 123.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.038338| 0.0405685| 0.0435400| 0.0420850| 0.0442520| 0.094618|
|1  |mean2            | 0.059997| 0.0635705| 0.0755120| 0.0671420| 0.0692885| 0.321081|
|4  |mean.default+[() | 0.072494| 0.0766810| 0.0835720| 0.0810895| 0.0841440| 0.173344|
|3  |mean+[()         | 0.074996| 0.0798780| 0.0881988| 0.0847820| 0.0867500| 0.261353|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.564949| 1.566992| 1.734316| 1.595390| 1.565771| 3.393445|
|4  |mean.default+[() | 1.890918| 1.890161| 1.919434| 1.926803| 1.901473| 1.832040|
|3  |mean+[()         | 1.956179| 1.968966| 2.025698| 2.014542| 1.960363| 2.762191|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076286 164.3    5723390 305.7  5723390 305.7
Vcells 16191884 123.6   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.073568| 0.0737885| 0.0770028| 0.0755880| 0.0777265| 0.137291|
|1  |mean2            | 0.114897| 0.1150540| 0.1179694| 0.1153160| 0.1211595| 0.137066|
|4  |mean.default+[() | 0.137470| 0.1408075| 0.1455723| 0.1440575| 0.1484975| 0.190512|
|3  |mean+[()         | 0.140505| 0.1428270| 0.1471733| 0.1447560| 0.1496955| 0.174264|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.561780| 1.559240| 1.532015| 1.525586| 1.558793| 0.9983611|
|4  |mean.default+[() | 1.868611| 1.908258| 1.890481| 1.905825| 1.910513| 1.3876510|
|3  |mean+[()         | 1.909866| 1.935627| 1.911273| 1.915066| 1.925926| 1.2693039|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076367 164.3    5723390 305.7  5723390 305.7
Vcells 16213559 123.7   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.145494| 0.1482435| 0.1733277| 0.1538070| 0.1768735| 0.282978|
|1  |mean2            | 0.227819| 0.2285005| 0.2630447| 0.2404245| 0.2771530| 0.371304|
|4  |mean.default+[() | 0.259067| 0.2700170| 0.2948076| 0.2753180| 0.3009770| 0.651405|
|3  |mean+[()         | 0.261691| 0.2757590| 0.3034543| 0.2838605| 0.3060990| 0.590067|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.565831| 1.541386| 1.517615| 1.563157| 1.566956| 1.312130|
|4  |mean.default+[() | 1.780603| 1.821442| 1.700868| 1.790023| 1.701651| 2.301963|
|3  |mean+[()         | 1.798638| 1.860176| 1.750755| 1.845563| 1.730610| 2.085205|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076377 164.3    5723390 305.7  5723390 305.7
Vcells 16213127 123.7   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.161809| 1.231171| 1.322589| 1.284388| 1.406770| 1.631775|
|4  |mean.default    | 1.780076| 1.857090| 2.049726| 1.932834| 2.235047| 3.418475|
|3  |mean            | 1.796566| 1.890813| 2.044503| 1.938159| 2.201514| 2.546472|
|1  |mean2           | 2.325129| 2.453693| 2.631912| 2.528169| 2.825382| 3.301017|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.532159| 1.508394| 1.549783| 1.504867| 1.588780| 2.094943|
|3  |mean            | 1.546352| 1.535784| 1.545834| 1.509014| 1.564943| 1.560553|
|1  |mean2           | 2.001301| 1.992975| 1.989970| 1.968384| 2.008418| 2.022961|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076526 164.4    5723390 305.7  5723390 305.7
Vcells 16273660 124.2   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |mean2_no_refine  | 0.526550| 0.647643| 0.737754| 0.715806| 0.7741445| 1.187602|
|4  |mean.default+[() | 0.943425| 1.074515| 1.228076| 1.188370| 1.2744740| 2.865544|
|1  |mean2            | 0.859398| 1.041991| 1.230566| 1.198025| 1.3067115| 2.180414|
|3  |mean+[()         | 0.969533| 1.082165| 1.283571| 1.235304| 1.3170300| 5.137693|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default+[() | 1.791710| 1.659116| 1.664615| 1.660184| 1.646300| 2.412882|
|1  |mean2            | 1.632130| 1.608898| 1.667990| 1.673673| 1.687943| 1.835980|
|3  |mean+[()         | 1.841293| 1.670928| 1.739835| 1.725752| 1.701272| 4.326107|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076610 164.4    5723390 305.7  5723390 305.7
Vcells 16373721 125.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.832123| 0.8712285| 0.9084806| 0.8969505| 0.9167635| 1.226338|
|1  |mean2            | 1.309665| 1.4037500| 1.4462354| 1.4325790| 1.4737730| 1.801730|
|4  |mean.default+[() | 1.523770| 1.6374415| 1.8078213| 1.6735840| 1.7262255| 5.296769|
|3  |mean+[()         | 1.561846| 1.6567425| 1.7504144| 1.6937935| 1.7525020| 5.226613|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.573884| 1.611231| 1.591928| 1.597166| 1.607582| 1.469195|
|4  |mean.default+[() | 1.831184| 1.879463| 1.989939| 1.865860| 1.882956| 4.319176|
|3  |mean+[()         | 1.876941| 1.901617| 1.926749| 1.888391| 1.911618| 4.261968|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076691 164.4    5723390 305.7  5723390 305.7
Vcells 16573775 126.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.525977| 1.610653| 1.627437| 1.626723| 1.652579| 1.693639|
|1  |mean2            | 2.385571| 2.538820| 2.574563| 2.563862| 2.599887| 3.019299|
|4  |mean.default+[() | 2.887011| 3.011845| 3.161503| 3.044725| 3.091467| 6.635373|
|3  |mean+[()         | 2.843719| 3.026384| 3.295928| 3.072945| 3.114817| 6.715889|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.563307| 1.576267| 1.581974| 1.576090| 1.573230| 1.782729|
|4  |mean.default+[() | 1.891910| 1.869952| 1.942627| 1.871692| 1.870693| 3.917820|
|3  |mean+[()         | 1.863540| 1.878979| 2.025226| 1.889040| 1.884822| 3.965360|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076701 164.4    5723390 305.7  5723390 305.7
Vcells 16573343 126.5   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 10.53983| 10.70833| 10.90085| 10.82407| 10.96452| 12.98343|
|4  |mean.default    | 15.92437| 16.02800| 16.23258| 16.09811| 16.19972| 18.27980|
|3  |mean            | 16.00993| 16.06484| 16.29174| 16.13490| 16.35075| 18.32412|
|1  |mean2           | 21.07808| 21.52752| 21.77057| 21.67023| 21.87886| 23.49537|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.510876| 1.496779| 1.489112| 1.487251| 1.477467| 1.407933|
|3  |mean            | 1.518994| 1.500218| 1.494539| 1.490650| 1.491242| 1.411347|
|1  |mean2           | 1.999851| 2.010353| 1.997145| 2.002041| 1.995423| 1.809643|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076850 164.4    5723390 305.7  5723390 305.7
Vcells 17175764 131.1   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_no_refine  |  6.618188|  7.030514|  7.258463|  7.125521|  7.262461|  12.17992|
|1  |mean2            | 11.812437| 12.048067| 12.329223| 12.256858| 12.473786|  14.34392|
|4  |mean.default+[() | 12.117263| 12.352598| 15.686317| 12.637262| 13.311438| 237.55313|
|3  |mean+[()         | 12.131865| 12.470425| 13.637371| 12.823844| 13.303806|  23.15270|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.784845| 1.713682| 1.698600| 1.720135| 1.717570|  1.177670|
|4  |mean.default+[() | 1.830903| 1.756998| 2.161107| 1.773521| 1.832910| 19.503669|
|3  |mean+[()         | 1.833110| 1.773757| 1.878824| 1.799706| 1.831859|  1.900891|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3076934 164.4    5723390 305.7  5723390 305.7
Vcells 18175825 138.7   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_no_refine  |  8.635319|  8.797596|  9.394581|  9.146297|  9.685894|  13.31896|
|1  |mean2            | 14.227577| 14.342196| 15.215683| 14.825807| 15.632953|  19.51747|
|3  |mean+[()         | 17.271166| 18.454491| 25.161395| 19.515404| 22.702327| 248.73277|
|4  |mean.default+[() | 17.140094| 18.447228| 22.488127| 19.590436| 22.102553| 248.12309|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |mean2            | 1.647603| 1.630240| 1.619623| 1.620963| 1.613992|  1.46539|
|3  |mean+[()         | 2.000061| 2.097674| 2.678288| 2.133694| 2.343854| 18.67509|
|4  |mean.default+[() | 1.984883| 2.096849| 2.393734| 2.141898| 2.281932| 18.62931|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  3077015 164.4    5723390 305.7  5723390 305.7
Vcells 20175879 154.0   36388778 277.7 86252176 658.1
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 15.13407| 15.41652| 16.20880| 15.86169| 16.39095|  20.42457|
|1  |mean2            | 23.96006| 24.57698| 25.54493| 25.39027| 25.80678|  31.58772|
|3  |mean+[()         | 30.36522| 41.81645| 56.98718| 43.91553| 49.13651| 263.02435|
|4  |mean.default+[() | 34.01518| 42.63771| 58.91201| 48.88549| 49.60456| 275.38053|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.583187| 1.594198| 1.575991| 1.600729| 1.574453|  1.546555|
|3  |mean+[()         | 2.006415| 2.712445| 3.515817| 2.768653| 2.997782| 12.877838|
|4  |mean.default+[() | 2.247590| 2.765716| 3.634569| 3.081984| 3.026337| 13.482804|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000000,0.8,benchmark.png)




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
Total processing time was 1.82 mins.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('mean2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 18:49:34 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



