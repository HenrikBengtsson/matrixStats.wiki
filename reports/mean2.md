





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
Ncells  2759067 147.4    4703850 251.3  4703850 251.3
Vcells 30351293 231.6   68563972 523.2 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.002160| 0.0023040| 0.0028026| 0.0026935| 0.0030535| 0.010552|
|1  |mean2           | 0.002415| 0.0025460| 0.0040946| 0.0027515| 0.0031590| 0.125114|
|2  |mean2_no_refine | 0.002410| 0.0025495| 0.0028878| 0.0027650| 0.0032230| 0.004226|
|3  |mean            | 0.003997| 0.0042810| 0.0054906| 0.0049385| 0.0061255| 0.024105|


|   |expr            |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|----------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.0000000|
|1  |mean2           | 1.118056| 1.105035| 1.461018| 1.021533| 1.034550| 11.8568992|
|2  |mean2_no_refine | 1.115741| 1.106554| 1.030411| 1.026545| 1.055510|  0.4004928|
|3  |mean            | 1.850463| 1.858073| 1.959113| 1.833488| 2.006059|  2.2844011|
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
Ncells 2757069 147.3    4703850 251.3  4703850 251.3
Vcells 8718277  66.6   54851177 418.5 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |mean2_no_refine  | 0.001522| 0.0016750| 0.0017694| 0.001740| 0.0018805| 0.002199|
|1  |mean2            | 0.001520| 0.0016420| 0.0018600| 0.001757| 0.0018670| 0.007537|
|4  |mean.default+[() | 0.003203| 0.0034510| 0.0039146| 0.003583| 0.0037595| 0.016123|
|3  |mean+[()         | 0.005584| 0.0058175| 0.0061891| 0.005946| 0.0061280| 0.023231|


|   |expr             |       min|        lq|     mean|   median|        uq|       max|
|:--|:----------------|---------:|---------:|--------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.0000000|  1.000000|
|1  |mean2            | 0.9986859| 0.9802985| 1.051239| 1.009770| 0.9928211|  3.427467|
|4  |mean.default+[() | 2.1044678| 2.0602985| 2.212467| 2.059195| 1.9992023|  7.331969|
|3  |mean+[()         | 3.6688568| 3.4731343| 3.497954| 3.417241| 3.2587078| 10.564347|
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
Ncells 2757108 147.3    4703850 251.3  4703850 251.3
Vcells 8718923  66.6   35104752 267.9 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.002120| 0.0022535| 0.0023387| 0.0023320| 0.0024090| 0.002690|
|1  |mean2            | 0.002097| 0.0022505| 0.0025654| 0.0023495| 0.0024785| 0.015769|
|4  |mean.default+[() | 0.004208| 0.0045645| 0.0049170| 0.0046970| 0.0049285| 0.017167|
|3  |mean+[()         | 0.006675| 0.0069270| 0.0073673| 0.0070910| 0.0073080| 0.025230|


|   |expr             |       min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 0.9891509| 0.9986687| 1.096925| 1.007504| 1.028850| 5.862082|
|4  |mean.default+[() | 1.9849057| 2.0255159| 2.102437| 2.014151| 2.045870| 6.381784|
|3  |mean+[()         | 3.1485849| 3.0738851| 3.150160| 3.040738| 3.033624| 9.379182|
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
Ncells 2757144 147.3    4703850 251.3  4703850 251.3
Vcells 8719147  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.003144| 0.003328| 0.0035238| 0.0034580| 0.0035905| 0.010107|
|1  |mean2            | 0.003146| 0.003358| 0.0036315| 0.0034870| 0.0036220| 0.016737|
|4  |mean.default+[() | 0.006290| 0.006664| 0.0072697| 0.0068265| 0.0070620| 0.024286|
|3  |mean+[()         | 0.008700| 0.009054| 0.0096555| 0.0093115| 0.0096650| 0.028573|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.000636| 1.009014| 1.030587| 1.008386| 1.008773| 1.655981|
|4  |mean.default+[() | 2.000636| 2.002404| 2.063055| 1.974118| 1.966857| 2.402889|
|3  |mean+[()         | 2.767176| 2.720553| 2.740115| 2.692741| 2.691826| 2.827051|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2757109 147.3    4703850 251.3  4703850 251.3
Vcells 8718899  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.012731| 0.012950| 0.0135265| 0.0133195| 0.0136255| 0.025828|
|3  |mean            | 0.014378| 0.015093| 0.0159552| 0.0155655| 0.0158110| 0.050199|
|1  |mean2           | 0.016083| 0.016647| 0.0172512| 0.0168630| 0.0174555| 0.025735|
|2  |mean2_no_refine | 0.016015| 0.016681| 0.0176280| 0.0172110| 0.0175640| 0.031795|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|3  |mean            | 1.129369| 1.165483| 1.179551| 1.168625| 1.160398| 1.9435884|
|1  |mean2           | 1.263294| 1.285483| 1.275366| 1.266039| 1.281091| 0.9963993|
|2  |mean2_no_refine | 1.257953| 1.288108| 1.303220| 1.292166| 1.289054| 1.2310283|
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
Ncells 2757216 147.3    4703850 251.3  4703850 251.3
Vcells 8720257  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |mean2            | 0.006542| 0.0067815| 0.0071368| 0.0069820| 0.0071405| 0.013281|
|2  |mean2_no_refine  | 0.006521| 0.0068275| 0.0072250| 0.0069930| 0.0072065| 0.010059|
|4  |mean.default+[() | 0.012704| 0.0133930| 0.0142289| 0.0137625| 0.0141220| 0.027708|
|3  |mean+[()         | 0.015258| 0.0161925| 0.0174601| 0.0165760| 0.0171040| 0.049947|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |mean2            | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |mean2_no_refine  | 0.996790| 1.006783| 1.012363| 1.001575| 1.009243| 0.7573978|
|4  |mean.default+[() | 1.941914| 1.974932| 1.993737| 1.971140| 1.977733| 2.0862887|
|3  |mean+[()         | 2.332314| 2.387746| 2.446493| 2.374105| 2.395351| 3.7607861|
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
Ncells 2757252 147.3    4703850 251.3  4703850 251.3
Vcells 8721583  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.011513| 0.0118320| 0.0123284| 0.0121770| 0.0126145| 0.016990|
|1  |mean2            | 0.011519| 0.0119135| 0.0126262| 0.0122665| 0.0125380| 0.031218|
|4  |mean.default+[() | 0.022483| 0.0235900| 0.0245072| 0.0239970| 0.0247705| 0.046123|
|3  |mean+[()         | 0.025373| 0.0264435| 0.0276712| 0.0269410| 0.0278560| 0.046880|


|   |expr             |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |mean2            | 1.000521| 1.006888| 1.024163| 1.007350| 0.9939356| 1.837434|
|4  |mean.default+[() | 1.952836| 1.993746| 1.987874| 1.970682| 1.9636529| 2.714714|
|3  |mean+[()         | 2.203857| 2.234914| 2.244515| 2.212450| 2.2082524| 2.759270|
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
Ncells 2757288 147.3    4703850 251.3  4703850 251.3
Vcells 8723972  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.022042| 0.0222670| 0.0228268| 0.0223970| 0.0231215| 0.029773|
|1  |mean2            | 0.022027| 0.0222735| 0.0228852| 0.0224715| 0.0230690| 0.035311|
|4  |mean.default+[() | 0.042266| 0.0434885| 0.0484769| 0.0471970| 0.0535100| 0.059206|
|3  |mean+[()         | 0.044638| 0.0473725| 0.0529008| 0.0539240| 0.0568660| 0.077603|


|   |expr             |       min|       lq|     mean|   median|        uq|      max|
|:--|:----------------|---------:|--------:|--------:|--------:|---------:|--------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |mean2            | 0.9993195| 1.000292| 1.002557| 1.003326| 0.9977294| 1.186008|
|4  |mean.default+[() | 1.9175211| 1.953047| 2.123684| 2.107291| 2.3142962| 1.988580|
|3  |mean+[()         | 2.0251338| 2.127476| 2.317487| 2.407644| 2.4594425| 2.606489|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2757253 147.3    4703850 251.3  4703850 251.3
Vcells 8723947  66.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    | 0.102159| 0.1093545| 0.1139518| 0.1098850| 0.1164655| 0.153811|
|3  |mean            | 0.104961| 0.1121755| 0.1179867| 0.1156905| 0.1206740| 0.157598|
|2  |mean2_no_refine | 0.134962| 0.1447685| 0.1482721| 0.1454030| 0.1503555| 0.185368|
|1  |mean2           | 0.134910| 0.1447280| 0.1487978| 0.1454885| 0.1507655| 0.189154|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.027428| 1.025797| 1.035409| 1.052833| 1.036135| 1.024621|
|2  |mean2_no_refine | 1.321098| 1.323846| 1.301183| 1.323229| 1.290987| 1.205167|
|1  |mean2           | 1.320588| 1.323476| 1.305796| 1.324007| 1.294508| 1.229782|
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
Ncells 2757360 147.3    4703850 251.3  4703850 251.3
Vcells 8730455  66.7   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |mean2_no_refine  | 0.051726| 0.0521630| 0.0542943| 0.053834| 0.0541925| 0.073700|
|1  |mean2            | 0.051742| 0.0520480| 0.0546709| 0.053841| 0.0560095| 0.072469|
|4  |mean.default+[() | 0.103077| 0.1193405| 0.1331526| 0.140191| 0.1439720| 0.149884|
|3  |mean+[()         | 0.105702| 0.1158995| 0.1340406| 0.142436| 0.1463250| 0.167204|


|   |expr             |      min|        lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|---------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.000309| 0.9977954| 1.006936| 1.000130| 1.033529| 0.9832972|
|4  |mean.default+[() | 1.992750| 2.2878381| 2.452423| 2.604135| 2.656678| 2.0337042|
|3  |mean+[()         | 2.043498| 2.2218718| 2.468778| 2.645837| 2.700097| 2.2687110|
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
Ncells 2757396 147.3    4703850 251.3  4703850 251.3
Vcells 8741001  66.7   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.089144| 0.0933905| 0.0996132| 0.1020050| 0.1025190| 0.122569|
|1  |mean2            | 0.086706| 0.0952390| 0.1002673| 0.1020635| 0.1056845| 0.117101|
|3  |mean+[()         | 0.196881| 0.2049565| 0.2335570| 0.2327340| 0.2559190| 0.304174|
|4  |mean.default+[() | 0.194405| 0.2011905| 0.2338873| 0.2432875| 0.2604745| 0.289099|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.972651| 1.019793| 1.006566| 1.000574| 1.030877| 0.9553884|
|3  |mean+[()         | 2.208573| 2.194618| 2.344640| 2.281594| 2.496308| 2.4816552|
|4  |mean.default+[() | 2.180797| 2.154293| 2.347955| 2.385055| 2.540744| 2.3586633|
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
Ncells 2757432 147.3    4703850 251.3  4703850 251.3
Vcells 8761025  66.9   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.166486| 0.1670875| 0.1850349| 0.1775645| 0.2029670| 0.251945|
|1  |mean2            | 0.166507| 0.1680955| 0.1877308| 0.1834260| 0.2028375| 0.227190|
|3  |mean+[()         | 0.325846| 0.3876070| 0.4312556| 0.4096330| 0.4710850| 0.571374|
|4  |mean.default+[() | 0.322006| 0.3887265| 0.4403457| 0.4535400| 0.4917370| 0.714253|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.000126| 1.006033| 1.014570| 1.033011| 0.999362| 0.9017444|
|3  |mean+[()         | 1.957198| 2.319784| 2.330672| 2.306953| 2.320993| 2.2678521|
|4  |mean.default+[() | 1.934133| 2.326485| 2.379799| 2.554227| 2.422744| 2.8349560|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2757397 147.3    4703850 251.3  4703850 251.3
Vcells 8761192  66.9   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|    median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|---------:|--------:|--------:|
|3  |mean            | 0.903233| 0.981362| 1.045526| 0.9971375| 1.063781| 1.432635|
|4  |mean.default    | 0.908122| 0.974128| 1.095180| 0.9983560| 1.125520| 4.121969|
|2  |mean2_no_refine | 1.194412| 1.284176| 1.383010| 1.3036760| 1.428787| 2.643926|
|1  |mean2           | 1.219681| 1.285492| 1.439534| 1.3096525| 1.429758| 4.800484|


|   |expr            |      min|        lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|---------:|--------:|--------:|--------:|--------:|
|3  |mean            | 1.000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.005413| 0.9926286| 1.047493| 1.001222| 1.058038| 2.877194|
|2  |mean2_no_refine | 1.322374| 1.3085650| 1.322789| 1.307419| 1.343121| 1.845499|
|1  |mean2           | 1.350350| 1.3099060| 1.376852| 1.313412| 1.344034| 3.350807|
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
Ncells 2757504 147.3    4703850 251.3  4703850 251.3
Vcells 8821700  67.4   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 0.474005| 0.5237705| 0.5665273| 0.554184| 0.5876205|  0.870653|
|1  |mean2            | 0.463555| 0.5196165| 0.5727742| 0.565269| 0.5971895|  0.841157|
|4  |mean.default+[() | 1.038375| 1.2444545| 1.4221228| 1.332748| 1.4298730| 10.121529|
|3  |mean+[()         | 1.097347| 1.2812235| 1.4289541| 1.348726| 1.4254900|  9.845930|


|   |expr             |       min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 0.9779538| 0.992069| 1.011027| 1.020002| 1.016284|  0.966122|
|4  |mean.default+[() | 2.1906414| 2.375954| 2.510246| 2.404884| 2.433327| 11.625216|
|3  |mean+[()         | 2.3150536| 2.446154| 2.522304| 2.433714| 2.425868| 11.308673|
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
Ncells 2757540 147.3    4703850 251.3  4703850 251.3
Vcells 8921726  68.1   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |mean2            | 0.859432| 0.9117965| 0.9515623| 0.938907| 0.9705645| 1.367121|
|2  |mean2_no_refine  | 0.860921| 0.9224350| 0.9505387| 0.944266| 0.9768085| 1.117918|
|3  |mean+[()         | 1.697760| 1.7889640| 2.0206071| 1.840810| 1.9990405| 3.823053|
|4  |mean.default+[() | 1.692498| 1.8029675| 2.0915380| 1.864788| 2.4546050| 4.007934|


|   |expr             |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |mean2            | 1.000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|2  |mean2_no_refine  | 1.001732| 1.011668| 0.9989243| 1.005708| 1.006433| 0.8177169|
|3  |mean+[()         | 1.975444| 1.962021| 2.1234628| 1.960589| 2.059668| 2.7964262|
|4  |mean.default+[() | 1.969322| 1.977379| 2.1980044| 1.986126| 2.529049| 2.9316600|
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
Ncells 2757576 147.3    4703850 251.3  4703850 251.3
Vcells 9122498  69.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.694935| 1.761621| 1.826047| 1.811997| 1.837754| 2.330287|
|1  |mean2            | 1.702309| 1.765677| 1.834217| 1.814863| 1.857024| 2.239347|
|3  |mean+[()         | 3.355552| 3.549298| 3.834203| 3.628525| 3.792261| 5.660249|
|4  |mean.default+[() | 3.378035| 3.524928| 3.814705| 3.645925| 3.785080| 5.721977|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.004351| 1.002303| 1.004474| 1.001581| 1.010486| 0.9609748|
|3  |mean+[()         | 1.979753| 2.014791| 2.099729| 2.002500| 2.063531| 2.4289922|
|4  |mean.default+[() | 1.993017| 2.000958| 2.089051| 2.012103| 2.059623| 2.4554817|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,integer,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2757541 147.3    4703850 251.3  4703850 251.3
Vcells 9122036  69.6   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|4  |mean.default    |  9.134753|  9.242092|  9.511203|  9.328683|  9.462094| 12.54337|
|3  |mean            |  9.137400|  9.252705|  9.564202|  9.339576|  9.594173| 12.90165|
|1  |mean2           | 12.034418| 12.163763| 12.393792| 12.259643| 12.448068| 15.14111|
|2  |mean2_no_refine | 12.041238| 12.207961| 12.502597| 12.318309| 12.561516| 15.69561|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|4  |mean.default    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.000290| 1.001148| 1.005572| 1.001168| 1.013959| 1.028563|
|1  |mean2           | 1.317432| 1.316126| 1.303073| 1.314188| 1.315572| 1.207100|
|2  |mean2_no_refine | 1.318179| 1.320909| 1.314513| 1.320477| 1.327562| 1.251307|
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
Ncells 2757648 147.3    4703850 251.3  4703850 251.3
Vcells 9722544  74.2   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 4.884720| 4.978910|  5.145835| 5.040989|  5.211530|  7.529631|
|1  |mean2            | 4.904820| 4.977819|  5.217299| 5.052511|  5.212146|  7.313538|
|3  |mean+[()         | 9.011107| 9.247369| 10.524733| 9.709875| 10.938412| 20.464640|
|4  |mean.default+[() | 9.017085| 9.186708| 10.765977| 9.873300| 11.117717| 18.068957|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.004115| 0.999781| 1.013888| 1.002286| 1.000118| 0.971301|
|3  |mean+[()         | 1.844754| 1.857308| 2.045291| 1.926185| 2.098887| 2.717881|
|4  |mean.default+[() | 1.845978| 1.845124| 2.092173| 1.958604| 2.133292| 2.399713|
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
Ncells  2757678 147.3    4703850 251.3  4703850 251.3
Vcells 10723462  81.9   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |mean2            |  8.768709|  8.868000|  9.124539|  8.959962|  9.147574|  11.88177|
|2  |mean2_no_refine  |  8.762296|  8.890235|  9.059102|  8.975877|  9.103716|  11.16677|
|3  |mean+[()         | 17.038819| 17.227460| 22.010112| 17.630600| 19.123093| 210.33824|
|4  |mean.default+[() | 16.937512| 17.252966| 20.223418| 18.102305| 19.312050| 207.16115|


|   |expr             |       min|       lq|      mean|   median|        uq|        max|
|:--|:----------------|---------:|--------:|---------:|--------:|---------:|----------:|
|1  |mean2            | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000|  1.0000000|
|2  |mean2_no_refine  | 0.9992686| 1.002507| 0.9928285| 1.001776| 0.9952056|  0.9398231|
|3  |mean+[()         | 1.9431388| 1.942654| 2.4121888| 1.967709| 2.0905100| 17.7025957|
|4  |mean.default+[() | 1.9315856| 1.945531| 2.2163769| 2.020355| 2.1111664| 17.4352037|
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
Ncells  2757720 147.3    4703850 251.3  4703850 251.3
Vcells 12723496  97.1   28083801 214.3 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on integer+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 17.12097| 17.26251| 17.74570| 17.39986| 17.63106|  29.43990|
|1  |mean2            | 17.07262| 17.24102| 17.61283| 17.40573| 17.64383|  22.16727|
|3  |mean+[()         | 33.65022| 35.50552| 57.68086| 38.44004| 58.16918| 257.26482|
|4  |mean.default+[() | 33.92740| 35.74719| 55.13602| 38.82204| 63.85349| 230.77236|


|   |expr             |       min|       lq|      mean|   median|       uq|       max|
|:--|:----------------|---------:|--------:|---------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 0.9971761| 0.998755| 0.9925125| 1.000338| 1.000725| 0.7529669|
|3  |mean+[()         | 1.9654392| 2.056799| 3.2504140| 2.209216| 3.299245| 8.7386453|
|4  |mean.default+[() | 1.9816285| 2.070798| 3.1070080| 2.231170| 3.621649| 7.8387626|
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
Ncells  2757685 147.3    4703850 251.3  4703850 251.3
Vcells 18278534 139.5   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.002513| 0.0026170| 0.0027776| 0.0027375| 0.0028545| 0.003791|
|4  |mean.default    | 0.003446| 0.0036135| 0.0037590| 0.0037180| 0.0038475| 0.004809|
|1  |mean2           | 0.004121| 0.0042425| 0.0046218| 0.0043680| 0.0045060| 0.017618|
|3  |mean            | 0.005450| 0.0057115| 0.0061771| 0.0058250| 0.0060415| 0.024988|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.371269| 1.380780| 1.353311| 1.358173| 1.347872| 1.268531|
|1  |mean2           | 1.639873| 1.621131| 1.663923| 1.595616| 1.578560| 4.647323|
|3  |mean            | 2.168723| 2.182461| 2.223866| 2.127854| 2.116483| 6.591401|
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
Ncells  2757789 147.3    4703850 251.3  4703850 251.3
Vcells 14280215 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.001590| 0.0017285| 0.0018480| 0.0018305| 0.0019165| 0.002602|
|1  |mean2            | 0.001921| 0.0020485| 0.0022431| 0.0021335| 0.0022360| 0.010564|
|4  |mean.default+[() | 0.003779| 0.0040515| 0.0042028| 0.0041640| 0.0042675| 0.006328|
|3  |mean+[()         | 0.006262| 0.0065510| 0.0070258| 0.0067065| 0.0069090| 0.026396|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.208176| 1.185132| 1.213831| 1.165528| 1.166710|  4.059954|
|4  |mean.default+[() | 2.376730| 2.343940| 2.274304| 2.274788| 2.226715|  2.431975|
|3  |mean+[()         | 3.938365| 3.789991| 3.801970| 3.663753| 3.605009| 10.144504|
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
Ncells  2757828 147.3    4703850 251.3  4703850 251.3
Vcells 14280346 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.002107| 0.0022950| 0.0026052| 0.0023740| 0.0025355| 0.015240|
|1  |mean2            | 0.002774| 0.0029310| 0.0030590| 0.0030575| 0.0031450| 0.003543|
|4  |mean.default+[() | 0.005284| 0.0055130| 0.0059010| 0.0056490| 0.0058215| 0.024798|
|3  |mean+[()         | 0.007580| 0.0080425| 0.0085524| 0.0081585| 0.0084270| 0.030186|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.316564| 1.277124| 1.174184| 1.287911| 1.240387| 0.2324803|
|4  |mean.default+[() | 2.507831| 2.402179| 2.265044| 2.379528| 2.295997| 1.6271654|
|3  |mean+[()         | 3.597532| 3.504357| 3.282785| 3.436605| 3.323605| 1.9807087|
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
Ncells  2757864 147.3    4703850 251.3  4703850 251.3
Vcells 14280570 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.003027| 0.0032100| 0.0034072| 0.0032785| 0.0034130| 0.011214|
|1  |mean2            | 0.004231| 0.0044190| 0.0045442| 0.0045085| 0.0046355| 0.005301|
|4  |mean.default+[() | 0.007819| 0.0080800| 0.0084521| 0.0082290| 0.0084230| 0.022118|
|3  |mean+[()         | 0.010194| 0.0104875| 0.0110443| 0.0106715| 0.0109800| 0.032958|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |mean2            | 1.397754| 1.376635| 1.333700| 1.375172| 1.358189| 0.4727127|
|4  |mean.default+[() | 2.583086| 2.517134| 2.480632| 2.509989| 2.467917| 1.9723560|
|3  |mean+[()         | 3.367691| 3.267134| 3.241443| 3.254995| 3.217111| 2.9390048|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2757829 147.3    4703850 251.3  4703850 251.3
Vcells 14280108 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.015920| 0.0162040| 0.0170021| 0.0167950| 0.0174230| 0.024100|
|4  |mean.default    | 0.023443| 0.0238000| 0.0250148| 0.0246790| 0.0254490| 0.039912|
|3  |mean            | 0.025630| 0.0261735| 0.0280029| 0.0275220| 0.0286300| 0.042685|
|1  |mean2           | 0.030765| 0.0311645| 0.0326727| 0.0324745| 0.0333205| 0.052135|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.472550| 1.468773| 1.471272| 1.469425| 1.460656| 1.656100|
|3  |mean            | 1.609925| 1.615249| 1.647023| 1.638702| 1.643230| 1.771162|
|1  |mean2           | 1.932475| 1.923260| 1.921682| 1.933581| 1.912443| 2.163278|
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
Ncells  2757933 147.3    4703850 251.3  4703850 251.3
Vcells 14282510 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.006279| 0.0066140| 0.0067842| 0.0067520| 0.0069755| 0.007704|
|1  |mean2            | 0.009351| 0.0096090| 0.0100166| 0.0097515| 0.0099460| 0.022895|
|4  |mean.default+[() | 0.015999| 0.0167555| 0.0172834| 0.0170175| 0.0174725| 0.030543|
|3  |mean+[()         | 0.018971| 0.0195505| 0.0204481| 0.0200110| 0.0204010| 0.037895|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.489250| 1.452827| 1.476465| 1.444239| 1.425848| 2.971833|
|4  |mean.default+[() | 2.548017| 2.533338| 2.547594| 2.520364| 2.504838| 3.964564|
|3  |mean+[()         | 3.021341| 2.955927| 3.014087| 2.963715| 2.924665| 4.918873|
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
Ncells  2757972 147.3    4703850 251.3  4703850 251.3
Vcells 14283541 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.011599| 0.0118375| 0.0120992| 0.0119870| 0.0122345| 0.013210|
|1  |mean2            | 0.017589| 0.0178635| 0.0184800| 0.0180815| 0.0187365| 0.025929|
|4  |mean.default+[() | 0.029717| 0.0304035| 0.0315710| 0.0310110| 0.0321135| 0.047847|
|3  |mean+[()         | 0.032366| 0.0333825| 0.0350692| 0.0339090| 0.0355330| 0.071880|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.516424| 1.509060| 1.527377| 1.508426| 1.531448| 1.962831|
|4  |mean.default+[() | 2.562031| 2.568405| 2.609357| 2.587053| 2.624831| 3.622029|
|3  |mean+[()         | 2.790413| 2.820063| 2.898480| 2.828815| 2.904328| 5.441332|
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
Ncells  2758008 147.3    4703850 251.3  4703850 251.3
Vcells 14285565 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |mean2_no_refine  | 0.021711| 0.0223365| 0.0229413| 0.0225060| 0.022950| 0.038665|
|1  |mean2            | 0.033209| 0.0342150| 0.0347572| 0.0343745| 0.035398| 0.037890|
|4  |mean.default+[() | 0.055398| 0.0575810| 0.0599488| 0.0585725| 0.060880| 0.078651|
|3  |mean+[()         | 0.058618| 0.0604710| 0.0630542| 0.0615220| 0.063893| 0.093674|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.529593| 1.531798| 1.515050| 1.527348| 1.542396| 0.979956|
|4  |mean.default+[() | 2.551610| 2.577888| 2.613140| 2.602528| 2.652723| 2.034165|
|3  |mean+[()         | 2.699922| 2.707273| 2.748501| 2.733582| 2.784009| 2.422708|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2757973 147.3    4703850 251.3  4703850 251.3
Vcells 14285103 109.0   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine | 0.119091| 0.1193405| 0.1314366| 0.1249430| 0.1448180| 0.158054|
|3  |mean            | 0.180292| 0.1805355| 0.1996765| 0.1918120| 0.2192540| 0.240645|
|4  |mean.default    | 0.178076| 0.1782570| 0.1968560| 0.1942525| 0.2163690| 0.238616|
|1  |mean2           | 0.237018| 0.2372515| 0.2641038| 0.2602610| 0.2881585| 0.329166|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|3  |mean            | 1.513901| 1.512776| 1.519185| 1.535196| 1.513997| 1.522549|
|4  |mean.default    | 1.495294| 1.493684| 1.497726| 1.554729| 1.494075| 1.509712|
|1  |mean2           | 1.990226| 1.988022| 2.009363| 2.083038| 1.989798| 2.082617|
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
Ncells  2758077 147.3    4703850 251.3  4703850 251.3
Vcells 14291606 109.1   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.047061| 0.0520565| 0.0530902| 0.0523805| 0.0542830| 0.085585|
|1  |mean2            | 0.073296| 0.0784935| 0.0815946| 0.0815245| 0.0844250| 0.096072|
|4  |mean.default+[() | 0.122366| 0.1348320| 0.1372370| 0.1358015| 0.1411035| 0.172922|
|3  |mean+[()         | 0.124221| 0.1375700| 0.1393290| 0.1387450| 0.1439850| 0.168200|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.557468| 1.507852| 1.536904| 1.556390| 1.555275| 1.122533|
|4  |mean.default+[() | 2.600157| 2.590109| 2.584975| 2.592596| 2.599405| 2.020471|
|3  |mean+[()         | 2.639574| 2.642705| 2.624381| 2.648791| 2.652488| 1.965298|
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
Ncells  2758116 147.3    4703850 251.3  4703850 251.3
Vcells 14303201 109.2   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.083917| 0.0842895| 0.0961777| 0.0965450| 0.1027285| 0.132626|
|1  |mean2            | 0.131206| 0.1321125| 0.1481828| 0.1475235| 0.1610425| 0.178492|
|4  |mean.default+[() | 0.219983| 0.2280325| 0.2511118| 0.2500850| 0.2688915| 0.306169|
|3  |mean+[()         | 0.221581| 0.2308490| 0.2572741| 0.2608090| 0.2753080| 0.361284|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.563521| 1.567366| 1.540719| 1.528028| 1.567652| 1.345830|
|4  |mean.default+[() | 2.621436| 2.705349| 2.610915| 2.590346| 2.617497| 2.308514|
|3  |mean+[()         | 2.640478| 2.738763| 2.674987| 2.701424| 2.679957| 2.724081|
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
Ncells  2758152 147.4    4703850 251.3  4703850 251.3
Vcells 14323225 109.3   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |mean2_no_refine  | 0.166478| 0.1668990| 0.1816610| 0.1770015| 0.1957180| 0.237648|
|1  |mean2            | 0.260864| 0.2617305| 0.2835121| 0.2755515| 0.3024550| 0.499667|
|4  |mean.default+[() | 0.440307| 0.4498400| 0.5043873| 0.4721980| 0.5141460| 2.414179|
|3  |mean+[()         | 0.442584| 0.4550375| 0.4918082| 0.4835060| 0.5305625| 0.603259|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.566958| 1.568197| 1.560666| 1.556775| 1.545361|  2.102551|
|4  |mean.default+[() | 2.644836| 2.695283| 2.776530| 2.667763| 2.626974| 10.158634|
|3  |mean+[()         | 2.658513| 2.726424| 2.707286| 2.731649| 2.710852|  2.538456|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758117 147.3    4703850 251.3  4703850 251.3
Vcells 14322763 109.3   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.203576| 1.220753| 1.254363| 1.241564| 1.277680| 1.427986|
|4  |mean.default    | 1.837586| 1.850172| 1.922961| 1.891358| 1.961893| 2.395875|
|3  |mean            | 1.842392| 1.863895| 1.921600| 1.894823| 1.946704| 2.245017|
|1  |mean2           | 2.421990| 2.455322| 2.536986| 2.492197| 2.557094| 3.098569|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.526772| 1.515599| 1.533017| 1.523368| 1.535512| 1.677800|
|3  |mean            | 1.530765| 1.526841| 1.531932| 1.526158| 1.523624| 1.572156|
|1  |mean2           | 2.012328| 2.011318| 2.022529| 2.007305| 2.001358| 2.169888|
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
Ncells  2758221 147.4    4703850 251.3  4703850 251.3
Vcells 14383266 109.8   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |mean2_no_refine  | 0.697359| 0.7283635| 0.7499002| 0.7469055| 0.758993| 1.032190|
|1  |mean2            | 1.184322| 1.2218940| 1.2484371| 1.2439585| 1.264768| 1.406621|
|4  |mean.default+[() | 1.476849| 1.5215925| 1.5482162| 1.5332180| 1.548827| 2.009479|
|3  |mean+[()         | 1.475383| 1.5345570| 1.6155187| 1.5466980| 1.561142| 4.031239|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.698296| 1.677588| 1.664804| 1.665483| 1.666377| 1.362754|
|4  |mean.default+[() | 2.117774| 2.089056| 2.064563| 2.052760| 2.040633| 1.946811|
|3  |mean+[()         | 2.115672| 2.106856| 2.154311| 2.070808| 2.056859| 3.905520|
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
Ncells  2758260 147.4    4703850 251.3  4703850 251.3
Vcells 14483297 110.5   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|        lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|---------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 0.966086| 0.9939065| 1.035226| 1.025216| 1.055627| 1.356003|
|1  |mean2            | 1.559610| 1.5923340| 1.674986| 1.650429| 1.697015| 2.439676|
|4  |mean.default+[() | 2.359726| 2.4163330| 2.555324| 2.482829| 2.580046| 4.334066|
|3  |mean+[()         | 2.358413| 2.4451845| 2.617217| 2.495949| 2.598226| 5.184339|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |mean2            | 1.614359| 1.602096| 1.617991| 1.609836| 1.607588| 1.799167|
|4  |mean.default+[() | 2.442563| 2.431147| 2.468372| 2.421762| 2.444088| 3.196207|
|3  |mean+[()         | 2.441204| 2.460176| 2.528159| 2.434560| 2.461310| 3.823250|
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
Ncells  2758296 147.4    4703850 251.3  4703850 251.3
Vcells 14683321 112.1   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|     mean|   median|       uq|        max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|----------:|
|2  |mean2_no_refine  | 1.738635| 1.759316| 1.808838| 1.779671| 1.829977|   2.172297|
|1  |mean2            | 2.740878| 2.785343| 2.883211| 2.825942| 2.893079|   4.265855|
|3  |mean+[()         | 4.615733| 4.718362| 4.925976| 4.771953| 4.876271|   6.555799|
|4  |mean.default+[() | 4.634110| 4.700704| 6.973035| 4.772615| 5.014474| 196.072912|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.576454| 1.583197| 1.593958| 1.587901| 1.580937|  1.963753|
|3  |mean+[()         | 2.654803| 2.681930| 2.723282| 2.681368| 2.664662|  3.017911|
|4  |mean.default+[() | 2.665373| 2.671894| 3.854980| 2.681740| 2.740184| 90.260638|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2758261 147.4    4703850 251.3  4703850 251.3
Vcells 14682859 112.1   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, refine = TRUE), mean2_no_refine = mean2(x, refine = FALSE), 
+     mean = mean(x), mean.default = mean.default(x), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean() and mean.default() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 12.19502| 12.29347| 12.45891| 12.38955| 12.51068| 15.43140|
|4  |mean.default    | 18.49772| 18.71504| 18.92733| 18.86445| 19.09065| 19.72176|
|3  |mean            | 18.52945| 18.72776| 18.98952| 18.86695| 19.15774| 22.27536|
|1  |mean2           | 24.41757| 24.68729| 24.91670| 24.87004| 25.13055| 25.76742|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |mean.default    | 1.516825| 1.522356| 1.519180| 1.522610| 1.525948| 1.278028|
|3  |mean            | 1.519427| 1.523391| 1.524172| 1.522812| 1.531311| 1.443509|
|1  |mean2           | 2.002257| 2.008163| 1.999910| 2.007341| 2.008728| 1.669805|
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
Ncells  2758365 147.4    4703850 251.3  4703850 251.3
Vcells 15285240 116.7   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |mean2_no_refine  |  7.062937|  7.398608|  7.468997|  7.453227|  7.491543|   8.85314|
|1  |mean2            | 12.208932| 12.702206| 12.827419| 12.733517| 12.810787|  14.70733|
|4  |mean.default+[() | 14.026187| 15.027292| 19.468887| 15.379166| 16.224280| 205.89604|
|3  |mean+[()         | 14.223973| 15.315983| 15.890239| 15.432763| 16.909581|  18.73920|


|   |expr             |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|1  |mean2            | 1.728591| 1.716837| 1.717422| 1.708457| 1.710033|  1.661256|
|4  |mean.default+[() | 1.985886| 2.031097| 2.606627| 2.063424| 2.165680| 23.256838|
|3  |mean+[()         | 2.013889| 2.070117| 2.127493| 2.070615| 2.257156|  2.116673|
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
Ncells  2758398 147.4    4703850 251.3  4703850 251.3
Vcells 16285261 124.3   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |       min|        lq|     mean|   median|       uq|       max|
|:--|:----------------|---------:|---------:|--------:|--------:|--------:|---------:|
|2  |mean2_no_refine  |  9.779423|  9.929419| 10.23873| 10.03235| 10.30238|  12.09299|
|1  |mean2            | 16.032239| 16.170371| 16.49694| 16.26317| 16.62937|  18.57749|
|4  |mean.default+[() | 23.684287| 24.956326| 37.26585| 25.79014| 26.50543| 219.26589|
|3  |mean+[()         | 23.785517| 25.167113| 35.41509| 25.96454| 26.74817| 219.41019|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |mean2            | 1.639385| 1.628531| 1.611229| 1.621073| 1.614129|  1.53622|
|4  |mean.default+[() | 2.421849| 2.513372| 3.639695| 2.570699| 2.572747| 18.13166|
|3  |mean+[()         | 2.432200| 2.534601| 3.458934| 2.588082| 2.596309| 18.14359|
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
Ncells  2758440 147.4    4703850 251.3  4703850 251.3
Vcells 18285295 139.6   33780561 257.8 84272132 643.0
> stats <- microbenchmark(mean2 = mean2(x, idxs = idxs, refine = TRUE), mean2_no_refine = mean2(x, 
+     idxs = idxs, refine = FALSE), `mean+[()` = mean2_R_v1(x, idxs = idxs), `mean.default+[()` = mean2_R_v2(x, 
+     idxs = idxs), unit = "ms")
```

_Table: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr             |      min|       lq|      mean|   median|        uq|       max|
|:--|:----------------|--------:|--------:|---------:|--------:|---------:|---------:|
|2  |mean2_no_refine  | 17.46200| 17.70474|  18.43550| 18.24391|  18.99374|  21.10561|
|1  |mean2            | 27.55946| 28.07360|  28.80052| 28.57776|  29.22461|  32.39288|
|4  |mean.default+[() | 48.82114| 55.37401| 106.54340| 98.32934| 116.39970| 251.25925|
|3  |mean+[()         | 48.87965| 57.29523| 105.42301| 99.75350| 103.39592| 272.05855|


|   |expr             |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |mean2_no_refine  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |mean2            | 1.578253| 1.585654| 1.562231| 1.566427| 1.538645|  1.53480|
|4  |mean.default+[() | 2.795850| 3.127637| 5.779250| 5.389706| 6.128320| 11.90486|
|3  |mean+[()         | 2.799201| 3.236152| 5.718477| 5.467769| 5.443685| 12.89034|
_Figure: Benchmarking of mean2(), mean2_no_refine(), mean+[()() and mean.default+[()() on double+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/mean2,double,n = 10000000,0.8,benchmark.png)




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
Total processing time was 1.97 mins.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:40:58 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



