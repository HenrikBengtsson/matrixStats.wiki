





[matrixStats]: Benchmark report

---------------------------------------



# sum2() benchmarks

This report benchmark the performance of sum2() against alternative methods.

## Alternative methods

* sum() + [()

as below

```r
> sum2_R <- function(x, na.rm = FALSE, idxs) {
+     sum(x[idxs], na.rm = na.rm)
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
Ncells  2761697 147.5    4703850 251.3  4703850 251.3
Vcells 10903582  83.2   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|   median|        uq|      max|
|:--|:----|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |sum  | 0.001031| 0.0010635| 0.0011322| 0.001098| 0.0011335| 0.002703|
|1  |sum2 | 0.003588| 0.0037265| 0.0054435| 0.003800| 0.0038750| 0.166825|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|1  |sum2 | 3.480116| 3.503996| 4.807861| 3.460838| 3.418615| 61.71846|
_Figure: Benchmarking of sum2() and sum() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759763 147.4    4703850 251.3  4703850 251.3
Vcells 8719960  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum+[() | 0.002157| 0.0023175| 0.0025154| 0.0024110| 0.0025735| 0.006457|
|1  |sum2    | 0.002557| 0.0027270| 0.0029285| 0.0027965| 0.0029090| 0.012239|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum+[() | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2    | 1.185443| 1.176699| 1.164221| 1.159892| 1.130367| 1.895462|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759802 147.4    4703850 251.3  4703850 251.3
Vcells 8720094  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.003245| 0.0034330| 0.0036723| 0.0035275| 0.003633| 0.013779|
|2  |sum+[() | 0.003182| 0.0034065| 0.0036096| 0.0035465| 0.003713| 0.007564|


|   |expr    |       min|        lq|      mean|   median|      uq|       max|
|:--|:-------|---------:|---------:|---------:|--------:|-------:|---------:|
|1  |sum2    | 1.0000000| 1.0000000| 1.0000000| 1.000000| 1.00000| 1.0000000|
|2  |sum+[() | 0.9805855| 0.9922808| 0.9829019| 1.005386| 1.02202| 0.5489513|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759838 147.4    4703850 251.3  4703850 251.3
Vcells 8720830  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.004060| 0.0043315| 0.0046649| 0.0044245| 0.0045685| 0.017447|
|2  |sum+[() | 0.004889| 0.0051955| 0.0054151| 0.0053240| 0.0054915| 0.012492|


|   |expr    |      min|       lq|     mean| median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.0000| 1.000000| 1.000000|
|2  |sum+[() | 1.204187| 1.199469| 1.160819| 1.2033| 1.202036| 0.715997|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759809 147.4    4703850 251.3  4703850 251.3
Vcells 8720436  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.007762| 0.0079905| 0.0082353| 0.0082440| 0.0082855| 0.011189|
|1  |sum2 | 0.016870| 0.0171565| 0.0178203| 0.0177245| 0.0178625| 0.030359|


|   |expr |      min|       lq|     mean|   median|       uq|     max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|-------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|1  |sum2 | 2.173409| 2.147112| 2.163887| 2.149988| 2.155875| 2.71329|
_Figure: Benchmarking of sum2() and sum() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759910 147.4    4703850 251.3  4703850 251.3
Vcells 8721476  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.007331| 0.0077085| 0.0080610| 0.0078055| 0.0079425| 0.021015|
|2  |sum+[() | 0.010510| 0.0109920| 0.0112365| 0.0111725| 0.0113310| 0.016264|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.433638| 1.425958| 1.393937| 1.431363| 1.426629| 0.7739234|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759946 147.4    4703850 251.3  4703850 251.3
Vcells 8722729  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.012572| 0.0128705| 0.0132108| 0.0131240| 0.0133005| 0.021892|
|2  |sum+[() | 0.019635| 0.0202590| 0.0210536| 0.0207255| 0.0211030| 0.034224|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.561804| 1.574065| 1.593668| 1.579206| 1.586632| 1.563311|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759982 147.4    4703850 251.3  4703850 251.3
Vcells 8725013  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.023160| 0.0234405| 0.0241627| 0.0236985| 0.0242850| 0.041177|
|2  |sum+[() | 0.037495| 0.0386320| 0.0408953| 0.0393780| 0.0415165| 0.054081|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.618955| 1.648088| 1.692496| 1.661624| 1.709553| 1.313379|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2759953 147.4    4703850 251.3  4703850 251.3
Vcells 8724927  66.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.072068| 0.0740550| 0.0750545| 0.0747645| 0.0768205| 0.080786|
|1  |sum2 | 0.145697| 0.1460455| 0.1497359| 0.1497315| 0.1515205| 0.172208|


|   |expr |     min|       lq|    mean|   median|       uq|      max|
|:--|:----|-------:|--------:|-------:|--------:|--------:|--------:|
|2  |sum  | 1.00000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.02166| 1.972122| 1.99503| 2.002708| 1.972397| 2.131657|
_Figure: Benchmarking of sum2() and sum() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760054 147.5    4703850 251.3  4703850 251.3
Vcells 8731367  66.7   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.053835| 0.0551255| 0.0568150| 0.0554370| 0.057343| 0.075705|
|2  |sum+[() | 0.093674| 0.1053115| 0.1200565| 0.1235715| 0.128998| 0.143755|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.74002| 1.910395| 2.113113| 2.229044| 2.249586| 1.898884|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760090 147.5    4703850 251.3  4703850 251.3
Vcells 8741758  66.7   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.100811| 0.103554| 0.1069578| 0.1069650| 0.1073890| 0.151682|
|2  |sum+[() | 0.184263| 0.187552| 0.2281359| 0.2568325| 0.2608205| 0.283186|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.827806| 1.811152| 2.132953| 2.401089| 2.428745| 1.866972|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760126 147.5    4703850 251.3  4703850 251.3
Vcells 8761782  66.9   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.167485| 0.180062| 0.1963654| 0.2034685| 0.2093095| 0.238429|
|2  |sum+[() | 0.356793| 0.368901| 0.4237641| 0.4251960| 0.4781475| 0.628580|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |sum+[() | 2.130298| 2.048744| 2.158038| 2.089739| 2.284404| 2.63634|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760097 147.5    4703850 251.3  4703850 251.3
Vcells 8761829  66.9   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|       lq|      mean|   median|       uq|      max|
|:--|:----|--------:|--------:|---------:|--------:|--------:|--------:|
|2  |sum  | 0.596171| 0.608443| 0.6580952| 0.619745| 0.696713| 0.858457|
|1  |sum2 | 1.186617| 1.194896| 1.2749929| 1.242530| 1.294965| 1.639134|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.990397| 1.963858| 1.937399| 2.004905| 1.858678| 1.909396|
_Figure: Benchmarking of sum2() and sum() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760198 147.5    4703850 251.3  4703850 251.3
Vcells 8822269  67.4   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.455217| 0.5120500| 0.5452322| 0.5409115| 0.5775495| 0.681817|
|2  |sum+[() | 0.847472| 0.9505435| 1.0914276| 1.0183120| 1.2054830| 2.889799|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.861688| 1.856349| 2.001767| 1.882585| 2.087238| 4.238379|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760234 147.5    4703850 251.3  4703850 251.3
Vcells 8922295  68.1   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|     mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|--------:|---------:|--------:|--------:|
|1  |sum2    | 0.856842| 0.8922285| 0.937794| 0.9188975| 0.964266| 1.192542|
|2  |sum+[() | 1.598255| 1.9410020| 2.298954| 2.2967900| 2.357556| 8.014963|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.865285| 2.175454| 2.451449| 2.499506| 2.444922| 6.720906|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760270 147.5    4703850 251.3  4703850 251.3
Vcells 9122847  69.7   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.697538| 1.720997| 1.792368| 1.756290| 1.797618| 2.364365|
|2  |sum+[() | 3.098727| 3.165052| 3.453749| 3.230525| 3.425085| 5.509059|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.825424| 1.839081| 1.92692| 1.839403| 1.905347| 2.330037|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760241 147.5    4703850 251.3  4703850 251.3
Vcells 9122453  69.6   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |       min|       lq|      mean|    median|        uq|       max|
|:--|:----|---------:|--------:|---------:|---------:|---------:|---------:|
|2  |sum  |  6.100242|  6.17118|  6.316093|  6.227101|  6.403494|  7.798018|
|1  |sum2 | 12.020442| 12.13150| 12.327017| 12.243025| 12.404409| 14.690262|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.970486| 1.965831| 1.951684| 1.966087| 1.937131| 1.883846|
_Figure: Benchmarking of sum2() and sum() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 2760342 147.5    4703850 251.3  4703850 251.3
Vcells 9722893  74.2   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|       uq|        max|
|:--|:-------|--------:|--------:|---------:|--------:|--------:|----------:|
|1  |sum2    | 4.832473| 4.907951|  5.076954| 4.970044| 5.083114|   6.666327|
|2  |sum+[() | 8.380415| 8.485581| 10.914891| 8.648917| 9.363504| 196.134824|


|   |expr    |      min|       lq|    mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|-------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.00000|  1.00000|
|2  |sum+[() | 1.734188| 1.728946| 2.14989| 1.740209| 1.84208| 29.42172|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760378 147.5    4703850 251.3  4703850 251.3
Vcells 10723550  81.9   25353538 193.5 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|      mean|    median|       uq|       max|
|:--|:-------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |sum2    |  8.711176|  8.799323|  9.007325|  8.889237|  9.04550|  10.94108|
|2  |sum+[() | 15.729275| 15.970354| 18.867834| 16.747073| 17.80062| 208.97722|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 1.805643| 1.814953| 2.094721| 1.883972| 1.967898| 19.10023|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760399 147.5    4703850 251.3  4703850 251.3
Vcells 12723549  97.1   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 17.04893| 17.22322| 17.55943| 17.37248| 17.76411| 20.35282|
|2  |sum+[() | 30.88241| 31.35240| 32.85829| 32.75166| 33.29903| 54.75021|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.811398| 1.820356| 1.871262| 1.885262| 1.874511| 2.690055|
_Figure: Benchmarking of sum2() and sum+[()() on integer+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,integer,n = 10000000,0.8,benchmark.png)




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
Ncells  2760385 147.5    4703850 251.3  4703850 251.3
Vcells 18278680 139.5   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.001353| 0.0013795| 0.0014421| 0.0014130| 0.0014425| 0.003069|
|1  |sum2 | 0.003457| 0.0036260| 0.0039483| 0.0036985| 0.0037885| 0.016774|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 2.555063| 2.628489| 2.737818| 2.617481| 2.626343| 5.465624|
_Figure: Benchmarking of sum2() and sum() on n = 1000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760483 147.5    4703850 251.3  4703850 251.3
Vcells 14279980 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|     max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|-------:|
|2  |sum+[() | 0.002276| 0.0025375| 0.0028561| 0.002628| 0.0027290| 0.01520|
|1  |sum2    | 0.002554| 0.0027280| 0.0029963| 0.002807| 0.0029265| 0.01663|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|2  |sum+[() | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|1  |sum2    | 1.122144| 1.075074| 1.04911| 1.068113| 1.072371| 1.094079|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760522 147.5    4703850 251.3  4703850 251.3
Vcells 14280111 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.003176| 0.0033675| 0.0037634| 0.0034890| 0.003652| 0.023644|
|2  |sum+[() | 0.003480| 0.0038230| 0.0041205| 0.0039725| 0.004165| 0.015459|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |sum+[() | 1.095718| 1.135263| 1.094883| 1.138578| 1.140471| 0.6538234|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760558 147.5    4703850 251.3  4703850 251.3
Vcells 14280335 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.004207| 0.0043940| 0.0046594| 0.0045115| 0.0046390| 0.014311|
|2  |sum+[() | 0.005973| 0.0061315| 0.0064104| 0.0062750| 0.0064345| 0.012467|


|   |expr    |      min|       lq|     mean|  median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|---------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.0000000|
|2  |sum+[() | 1.419777| 1.395426| 1.375814| 1.39089| 1.387045| 0.8711481|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000,0.8,benchmark.png)


### n = 10000 vector


#### All elements
```r
> x <- data[["n = 10000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760529 147.5    4703850 251.3  4703850 251.3
Vcells 14279941 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|        lq|      mean|    median|        uq|      max|
|:--|:----|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.011492| 0.0115675| 0.0118500| 0.0119270| 0.0120145| 0.014427|
|1  |sum2 | 0.016937| 0.0172295| 0.0178236| 0.0176905| 0.0179035| 0.030075|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.473808| 1.489475| 1.504101| 1.483231| 1.490158| 2.084633|
_Figure: Benchmarking of sum2() and sum() on n = 10000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760627 147.5    4703850 251.3  4703850 251.3
Vcells 14280976 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.007589| 0.0078455| 0.0083460| 0.007994| 0.0081890| 0.022504|
|2  |sum+[() | 0.013238| 0.0136725| 0.0143012| 0.013821| 0.0140905| 0.026828|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.744367| 1.742719| 1.713544| 1.728922| 1.720662| 1.192144|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760666 147.5    4703850 251.3  4703850 251.3
Vcells 14282931 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|   median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |sum2    | 0.012833| 0.0133025| 0.0135986| 0.013528| 0.013712| 0.021799|
|2  |sum+[() | 0.024471| 0.0253880| 0.0262468| 0.025835| 0.026332| 0.040056|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.906881| 1.908513| 1.93011| 1.909743| 1.920362| 1.837516|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760702 147.5    4703850 251.3  4703850 251.3
Vcells 14284955 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.023211| 0.0234685| 0.0238784| 0.0236510| 0.0238255| 0.036257|
|2  |sum+[() | 0.047096| 0.0476660| 0.0488608| 0.0480545| 0.0485995| 0.067742|


|   |expr    |      min|       lq|     mean|   median|      uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |sum+[() | 2.029038| 2.031063| 2.046234| 2.031817| 2.03981| 1.868384|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000,0.8,benchmark.png)


### n = 100000 vector


#### All elements
```r
> x <- data[["n = 100000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760673 147.5    4703850 251.3  4703850 251.3
Vcells 14284561 109.0   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 100000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|       lq|      mean|    median|        uq|      max|
|:--|:----|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.108186| 0.108423| 0.1111787| 0.1114370| 0.1124845| 0.126233|
|1  |sum2 | 0.145781| 0.146035| 0.1493049| 0.1464765| 0.1514920| 0.166476|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.347503| 1.346901| 1.342927| 1.314433| 1.346781| 1.318799|
_Figure: Benchmarking of sum2() and sum() on n = 100000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 100000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760771 147.5    4703850 251.3  4703850 251.3
Vcells 14290996 109.1   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.053013| 0.055232| 0.0562062| 0.0554265| 0.0563025| 0.084405|
|2  |sum+[() | 0.111559| 0.116407| 0.1184923| 0.1172140| 0.1193245| 0.162551|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 2.104371| 2.107601| 2.10817| 2.114765| 2.119346| 1.925846|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760810 147.5    4703850 251.3  4703850 251.3
Vcells 14301027 109.2   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|   median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|--------:|---------:|--------:|
|1  |sum2    | 0.096429| 0.103420| 0.1061512| 0.106744| 0.1078355| 0.128873|
|2  |sum+[() | 0.222343| 0.230636| 0.2734943| 0.237850| 0.3392070| 0.354556|


|   |expr    |      min|       lq|    mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 2.305769| 2.230091| 2.57646| 2.228228| 3.145597| 2.751205|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 100000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760846 147.5    4703850 251.3  4703850 251.3
Vcells 14322145 109.3   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|        lq|      mean|    median|       uq|      max|
|:--|:-------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |sum2    | 0.167672| 0.1845655| 0.1993515| 0.2035415| 0.211082| 0.257845|
|2  |sum+[() | 0.414174| 0.4548595| 0.5393242| 0.5506245| 0.609846| 0.906189|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |sum+[() | 2.470144| 2.464488| 2.705393| 2.70522| 2.889143| 3.514472|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 100000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 100000,0.8,benchmark.png)


### n = 1000000 vector


#### All elements
```r
> x <- data[["n = 1000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760817 147.5    4703850 251.3  4703850 251.3
Vcells 14321751 109.3   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 1000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |      min|       lq|      mean|    median|        uq|      max|
|:--|:----|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |sum  | 0.921138| 0.937243| 0.9804095| 0.9433905| 0.9891085| 1.257001|
|1  |sum2 | 1.214671| 1.222114| 1.2857561| 1.2432410| 1.2862060| 1.560273|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.318663| 1.303946| 1.311448| 1.317843| 1.300369| 1.241266|
_Figure: Benchmarking of sum2() and sum() on n = 1000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 1000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760915 147.5    4703850 251.3  4703850 251.3
Vcells 14382186 109.8   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|      mean|    median|        uq|      max|
|:--|:-------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |sum2    | 0.694724| 0.736524| 0.7621531| 0.7614515| 0.7787415| 0.994696|
|2  |sum+[() | 1.290722| 1.333438| 1.6728585| 1.7590050| 1.9378495| 3.448337|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 1.857892| 1.810448| 2.194911| 2.310068| 2.488437| 3.466725|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760954 147.5    4703850 251.3  4703850 251.3
Vcells 14482217 110.5   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 0.977167| 1.008431| 1.055312| 1.033065| 1.081786| 1.209035|
|2  |sum+[() | 1.994927| 2.029377| 2.193497| 2.086101| 2.164418| 4.280297|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 2.041542| 2.01241| 2.078529| 2.019333| 2.000783| 3.540259|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 1000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760990 147.5    4703850 251.3  4703850 251.3
Vcells 14682241 112.1   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.744152| 1.771217| 1.875982| 1.829970| 1.940901| 2.274346|
|2  |sum+[() | 3.867286| 3.976121| 4.649464| 4.069944| 4.400384| 9.838481|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |sum+[() | 2.217287| 2.244852| 2.478416| 2.224049| 2.267186| 4.325851|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 1000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 1000000,0.8,benchmark.png)


### n = 10000000 vector


#### All elements
```r
> x <- data[["n = 10000000"]]
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2760961 147.5    4703850 251.3  4703850 251.3
Vcells 14681847 112.1   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x), sum = sum(x), unit = "ms")
```

_Table: Benchmarking of sum2() and sum() on n = 10000000+all data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr |       min|        lq|      mean|    median|        uq|      max|
|:--|:----|---------:|---------:|---------:|---------:|---------:|--------:|
|2  |sum  |  9.375068|  9.468486|  9.611848|  9.545623|  9.625886| 11.27606|
|1  |sum2 | 12.151357| 12.290990| 12.529958| 12.401160| 12.582937| 15.72019|


|   |expr |      min|       lq|     mean|   median|       uq|      max|
|:--|:----|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |sum  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |sum2 | 1.296135| 1.298094| 1.303595| 1.299146| 1.307198| 1.394121|
_Figure: Benchmarking of sum2() and sum() on n = 10000000+all data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,n = 10000000,all,benchmark.png)


#### A 20% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.2
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2761059 147.5    4703850 251.3  4703850 251.3
Vcells 15282282 116.6   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.2 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|      mean|    median|        uq|        max|
|:--|:-------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |sum2    |  7.155198|  7.362709|  7.514629|  7.389988|  7.454986|   8.674591|
|2  |sum+[() | 12.588928| 13.111769| 16.970856| 13.268083| 15.073715| 207.276097|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 1.75941| 1.780835| 2.258376| 1.795413| 2.021964| 23.89462|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.2 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.2,benchmark.png)

#### A 40% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.4
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2761092 147.5    4703850 251.3  4703850 251.3
Vcells 16283654 124.3   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.4 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |       min|        lq|     mean|    median|       uq|       max|
|:--|:-------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |sum2    |  9.781527|  9.860743| 10.16899|  9.941061| 10.16503|  12.68241|
|2  |sum+[() | 20.049913| 20.361104| 25.53712| 21.858290| 22.31676| 216.03329|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 2.049773| 2.064865| 2.511275| 2.198788| 2.195444| 17.03409|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.4 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.4,benchmark.png)

#### A 80% subset
```r
> x <- data[["n = 10000000"]]
> subset
[1] 0.8
> idxs <- sort(sample(length(x), size = subset * length(x), replace = FALSE))
> gc()
           used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells  2761134 147.5    4703850 251.3  4703850 251.3
Vcells 18283688 139.5   32337011 246.8 84272132 643.0
> stats <- microbenchmark(sum2 = sum2(x, idxs = idxs), `sum+[()` = sum2_R(x, idxs = idxs), unit = "ms")
```

_Table: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.8 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |sum2    | 17.49337| 17.63373| 18.01038| 17.74458| 18.26410|  21.43267|
|2  |sum+[() | 40.22539| 40.65098| 43.25971| 40.89775| 41.58456| 233.85590|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |sum2    | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|2  |sum+[() | 2.299464| 2.305296| 2.401933| 2.304802| 2.276847| 10.91119|
_Figure: Benchmarking of sum2() and sum+[()() on double+n = 10000000+0.8 data.  Outliers are displayed as crosses.  Times are in milliseconds._
![](figures/sum2,double,n = 10000000,0.8,benchmark.png)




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
Total processing time was 57.74 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('sum2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:45:33 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



