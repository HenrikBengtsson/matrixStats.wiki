





[matrixStats]: Benchmark report

---------------------------------------



# colMins() and rowMins() benchmarks

This report benchmark the performance of colMins() and rowMins() against alternative methods.

## Alternative methods

* apply() + min()
* lapply() + pmin()
* lapply() + pmin.int()

See also [StackOverflow:colMins?].



## Data type "integer"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         x <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     dim(x) <- c(nrow, ncol)
+     x
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602858 85.7    2637877 140.9  2637877 140.9
Vcells 3154295 24.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602093 85.6    2637877 140.9  2637877 140.9
Vcells 3153231 24.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.001397| 0.0019395| 0.0031343| 0.0023435| 0.0025825| 0.075986|
|4  |lapply+pmin.int | 0.014636| 0.0154795| 0.0172472| 0.0162370| 0.0174310| 0.065438|
|3  |lapply+pmin     | 0.023813| 0.0256810| 0.0274306| 0.0264340| 0.0274260| 0.082197|
|2  |apply+min       | 0.024615| 0.0269705| 0.0287391| 0.0279370| 0.0289895| 0.071435|


|   |expr            |      min|        lq|     mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMins         |  1.00000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|
|4  |lapply+pmin.int | 10.47674|  7.981181| 5.502745|  6.928526|  6.749661| 0.8611850|
|3  |lapply+pmin     | 17.04581| 13.241041| 8.751788| 11.279710| 10.619942| 1.0817387|
|2  |apply+min       | 17.61990| 13.905904| 9.169241| 11.921058| 11.225363| 0.9401074|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.001431| 0.0016675| 0.0033983| 0.0022225| 0.002481| 0.123269|
|4  |lapply+pmin.int | 0.014105| 0.0154280| 0.0165665| 0.0160390| 0.016787| 0.036048|
|3  |lapply+pmin     | 0.023673| 0.0249985| 0.0269314| 0.0264705| 0.027698| 0.039330|
|2  |apply+min       | 0.024349| 0.0259465| 0.0284888| 0.0269435| 0.028454| 0.068668|


|   |expr            |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000| 1.000000|  1.000000|  1.000000| 1.0000000|
|4  |lapply+pmin.int |  9.856744|  9.252174| 4.874880|  7.216648|  6.766223| 0.2924336|
|3  |lapply+pmin     | 16.542977| 14.991604| 7.924860| 11.910236| 11.164047| 0.3190583|
|2  |apply+min       | 17.015374| 15.560120| 8.383149| 12.123060| 11.468763| 0.5570581|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|     max|
|:--|:-------|-----:|------:|-------:|------:|------:|-------:|
|2  |rowMins | 1.431| 1.6675| 3.39834| 2.2225| 2.4810| 123.269|
|1  |colMins | 1.397| 1.9395| 3.13429| 2.3435| 2.5825|  75.986|


|   |expr    |       min|       lq|      mean|   median|       uq|       max|
|:--|:-------|---------:|--------:|---------:|--------:|--------:|---------:|
|2  |rowMins | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.000000| 1.0000000|
|1  |colMins | 0.9762404| 1.163118| 0.9223003| 1.054443| 1.040911| 0.6164242|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600673 85.5    2637877 140.9  2637877 140.9
Vcells 2770023 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1600667 85.5    2637877 140.9  2637877 140.9
Vcells 2775130 21.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.013171| 0.0148140| 0.0160270| 0.0156760| 0.0164570| 0.026461|
|4  |lapply+pmin.int | 0.154978| 0.1735800| 0.1830450| 0.1768740| 0.1883300| 0.268671|
|2  |apply+min       | 0.189343| 0.2049940| 0.2772854| 0.2195660| 0.2295535| 5.776941|
|3  |lapply+pmin     | 0.214315| 0.2360015| 0.2606985| 0.2431045| 0.2546235| 1.181722|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.00000|
|4  |lapply+pmin.int | 11.76661| 11.71729| 11.42105| 11.28311| 11.44376|  10.15347|
|2  |apply+min       | 14.37575| 13.83786| 17.30116| 14.00651| 13.94868| 218.31907|
|3  |lapply+pmin     | 16.27173| 15.93098| 16.26623| 15.50807| 15.47205|  44.65901|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.018316| 0.0203005| 0.0216684| 0.0215145| 0.0223210| 0.031910|
|4  |lapply+pmin.int | 0.162598| 0.1816795| 0.2527643| 0.1920220| 0.2001305| 6.395541|
|2  |apply+min       | 0.175904| 0.1969655| 0.2082277| 0.2072450| 0.2167610| 0.316363|
|3  |lapply+pmin     | 0.214518| 0.2409005| 0.2510252| 0.2523880| 0.2633280| 0.294691|


|   |expr            |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |lapply+pmin.int |  8.877375|  8.949509| 11.665103|  8.925237|  8.966019| 200.424350|
|2  |apply+min       |  9.603844|  9.702495|  9.609731|  9.632806|  9.711079|   9.914228|
|3  |lapply+pmin     | 11.712055| 11.866727| 11.584842| 11.731065| 11.797321|   9.235067|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|     uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|------:|------:|
|1  |colMins | 13.171| 14.8140| 16.02698| 15.6760| 16.457| 26.461|
|2  |rowMins | 18.316| 20.3005| 21.66842| 21.5145| 22.321| 31.910|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.390631| 1.370359| 1.351996| 1.372448| 1.356323| 1.205926|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602068 85.6    2637877 140.9  2637877 140.9
Vcells 2774172 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602059 85.6    2637877 140.9  2637877 140.9
Vcells 2779274 21.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.008760| 0.0104120| 0.0133325| 0.0118865| 0.0150125| 0.034034|
|2  |apply+min       | 0.108319| 0.1204425| 0.1356673| 0.1274235| 0.1443120| 0.295358|
|4  |lapply+pmin.int | 1.059962| 1.1530540| 1.2465720| 1.1910490| 1.2676230| 3.826072|
|3  |lapply+pmin     | 1.654201| 1.7453580| 1.8906014| 1.7810255| 1.9233640| 4.055605|


|   |expr            |       min|        lq|      mean|    median|         uq|        max|
|:--|:---------------|---------:|---------:|---------:|---------:|----------:|----------:|
|1  |colMins         |   1.00000|   1.00000|   1.00000|   1.00000|   1.000000|   1.000000|
|2  |apply+min       |  12.36518|  11.56766|  10.17569|  10.72002|   9.612789|   8.678322|
|4  |lapply+pmin.int | 121.00023| 110.74280|  93.49875| 100.20183|  84.437835| 112.419110|
|3  |lapply+pmin     | 188.83573| 167.62947| 141.80397| 149.83599| 128.117502| 119.163337|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.015994| 0.0176845| 0.0219657| 0.0196440| 0.0247535| 0.046901|
|2  |apply+min       | 0.103575| 0.1153985| 0.1299701| 0.1235785| 0.1377215| 0.230925|
|4  |lapply+pmin.int | 1.057817| 1.1618665| 1.2422249| 1.1899435| 1.2390480| 3.534396|
|3  |lapply+pmin     | 1.615361| 1.7496480| 1.9183779| 1.7838215| 1.9324185| 4.046511|


|   |expr            |        min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|----------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |   1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |apply+min       |   6.475866|  6.525404|  5.916962|  6.290903|  5.563718|  4.923669|
|4  |lapply+pmin.int |  66.138364| 65.699709| 56.552990| 60.575417| 50.055467| 75.358649|
|3  |lapply+pmin     | 100.997937| 98.936809| 87.335240| 90.807448| 78.066475| 86.277713|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins |  8.760| 10.4120| 13.33250| 11.8865| 15.0125| 34.034|
|2  |rowMins | 15.994| 17.6845| 21.96568| 19.6440| 24.7535| 46.901|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.825799| 1.698473| 1.647529| 1.652631| 1.648859| 1.378063|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602179 85.6    2637877 140.9  2637877 140.9
Vcells 2775001 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602173 85.6    2637877 140.9  2637877 140.9
Vcells 2780108 21.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.025728| 0.0278945| 0.0300035| 0.0288610| 0.0303140| 0.048409|
|4  |lapply+pmin.int | 0.070561| 0.0769045| 0.0817899| 0.0795975| 0.0865570| 0.108461|
|3  |lapply+pmin     | 0.078985| 0.0859395| 0.1160484| 0.0904220| 0.1004705| 2.416208|
|2  |apply+min       | 0.918220| 0.9653325| 1.0178735| 1.0126550| 1.0626090| 1.157091|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.742576|  2.756977|  2.726011|  2.757961|  2.855347|  2.240513|
|3  |lapply+pmin     |  3.070002|  3.080876|  3.867825|  3.133017|  3.314327| 49.912372|
|2  |apply+min       | 35.689521| 34.606553| 33.925126| 35.087315| 35.053408| 23.902394|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.033492| 0.0356825| 0.0390801| 0.0382500| 0.0413855| 0.064636|
|4  |lapply+pmin.int | 0.084346| 0.0891630| 0.0973520| 0.0958100| 0.1044640| 0.132894|
|3  |lapply+pmin     | 0.092418| 0.0983630| 0.1062956| 0.1044035| 0.1136750| 0.135431|
|2  |apply+min       | 0.919258| 0.9557180| 1.0278623| 0.9918550| 1.0545410| 3.298644|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.518393|  2.498788|  2.491087|  2.504837|  2.524169|  2.056037|
|3  |lapply+pmin     |  2.759405|  2.756617|  2.719940|  2.729503|  2.746735|  2.095287|
|2  |apply+min       | 27.447092| 26.783942| 26.301405| 25.930850| 25.480929| 51.034160|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins | 25.728| 27.8945| 30.00353| 28.861| 30.3140| 48.409|
|2  |rowMins | 33.492| 35.6825| 39.08013| 38.250| 41.3855| 64.636|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.301772| 1.279195| 1.302518| 1.325318| 1.365227| 1.335206|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602285 85.6    2637877 140.9  2637877 140.9
Vcells 2775527 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602279 85.6    2637877 140.9  2637877 140.9
Vcells 2825634 21.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.116247| 0.127204| 0.1476038| 0.1338575| 0.1397440| 0.601691|
|4  |lapply+pmin.int | 0.655325| 0.720401| 0.8672532| 0.7579795| 0.7858615| 4.684603|
|3  |lapply+pmin     | 0.720245| 0.782624| 0.9186358| 0.8259940| 0.8612130| 4.748376|
|2  |apply+min       | 1.726436| 1.838459| 2.2719451| 1.9225965| 2.0042520| 7.822199|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  5.637350|  5.663352|  5.875547|  5.662585|  5.623579|  7.785729|
|3  |lapply+pmin     |  6.195816|  6.152511|  6.223658|  6.170696|  6.162790|  7.891718|
|2  |apply+min       | 14.851446| 14.452839| 15.392181| 14.363009| 14.342312| 13.000359|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMins         | 0.168354| 0.1799030| 0.1909917| 0.1928270| 0.1981080|   0.284389|
|4  |lapply+pmin.int | 0.740681| 0.7935045| 2.1603590| 0.8541865| 0.8950180| 121.942104|
|3  |lapply+pmin     | 0.800770| 0.8663320| 1.0087983| 0.9169775| 0.9601315|   5.525842|
|2  |apply+min       | 1.699850| 1.8766875| 2.2570345| 1.9576630| 2.0691705|   6.839484|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |lapply+pmin.int |  4.399545|  4.410735| 11.311269|  4.429807|  4.517829| 428.78629|
|3  |lapply+pmin     |  4.756466|  4.815551|  5.281895|  4.755441|  4.846505|  19.43058|
|2  |apply+min       | 10.096879| 10.431663| 11.817445| 10.152432| 10.444659|  24.04975|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMins | 116.247| 127.204| 147.6038| 133.8575| 139.744| 601.691|
|2  |rowMins | 168.354| 179.903| 190.9917| 192.8270| 198.108| 284.389|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.448244| 1.414287| 1.293948| 1.440539| 1.417649| 0.4726496|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602390 85.6    2637877 140.9  2637877 140.9
Vcells 2776240 21.2    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602384 85.6    2637877 140.9  2637877 140.9
Vcells 2826347 21.6    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.074866| 0.083260| 0.0906301| 0.0876825| 0.095745| 0.140444|
|2  |apply+min       | 0.867010| 0.971349| 1.3761260| 1.0199165| 1.056348| 8.866329|
|4  |lapply+pmin.int | 1.601991| 1.797265| 1.9610325| 1.8590550| 1.935679| 6.948882|
|3  |lapply+pmin     | 2.127053| 2.313410| 2.6526658| 2.4293235| 2.540379| 7.758339|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|
|2  |apply+min       | 11.58082| 11.66645| 15.18398| 11.63193| 11.03293| 63.13071|
|4  |lapply+pmin.int | 21.39811| 21.58618| 21.63776| 21.20212| 20.21702| 49.47796|
|3  |lapply+pmin     | 28.41147| 27.78537| 29.26915| 27.70591| 26.53275| 55.24151|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|--------:|--------:|
|1  |rowMins         | 0.144924| 0.1567985| 0.1652949| 0.163395| 0.173629| 0.209123|
|2  |apply+min       | 0.877255| 0.9433995| 1.3147213| 1.003000| 1.046920| 6.144019|
|4  |lapply+pmin.int | 1.639856| 1.8136865| 2.0901621| 1.905140| 1.977518| 8.566008|
|3  |lapply+pmin     | 2.181543| 2.3596305| 2.6832850| 2.484311| 2.569828| 8.724612|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  6.053207|  6.016636|  7.953791|  6.138499|  6.029638| 29.37993|
|4  |lapply+pmin.int | 11.315283| 11.566989| 12.645047| 11.659723| 11.389330| 40.96158|
|3  |lapply+pmin     | 15.053014| 15.048808| 16.233317| 15.204327| 14.800684| 41.72000|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMins |  74.866|  83.2600|  90.6301|  87.6825|  95.745| 140.444|
|2  |rowMins | 144.924| 156.7985| 165.2949| 163.3950| 173.629| 209.123|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.935779| 1.883239| 1.823841| 1.863485| 1.813452| 1.489013|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x100,benchmark.png)



## Data type "double"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", "double", "integer", "index"), range = c(-100, 
+     +100), na_prob = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         x <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }     else if (mode == "index") {
+         x <- seq_len(n)
+         mode <- "integer"
+     }     else {
+         x <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(x) <- mode
+     if (na_prob > 0) 
+         x[sample(n, size = na_prob * n)] <- NA
+     dim(x) <- c(nrow, ncol)
+     x
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix


```r
> X <- data[["10x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602512 85.6    2637877 140.9  2637877 140.9
Vcells 2892126 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602497 85.6    2637877 140.9  2637877 140.9
Vcells 2892318 22.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.001306| 0.0018710| 0.0022110| 0.0021990| 0.002388| 0.009156|
|4  |lapply+pmin.int | 0.014600| 0.0152925| 0.0163471| 0.0157690| 0.016501| 0.026879|
|3  |lapply+pmin     | 0.023752| 0.0248425| 0.0262788| 0.0254820| 0.026462| 0.052846|
|2  |apply+min       | 0.024507| 0.0261035| 0.0279028| 0.0271035| 0.027774| 0.069744|


|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int | 11.17917|  8.173437|  7.393675|  7.170987|  6.909967| 2.935671|
|3  |lapply+pmin     | 18.18683| 13.277659| 11.885706| 11.587995| 11.081240| 5.771734|
|2  |apply+min       | 18.76493| 13.951630| 12.620206| 12.325375| 11.630653| 7.617300|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.001374| 0.0017175| 0.0022554| 0.0021050| 0.0024410| 0.014242|
|4  |lapply+pmin.int | 0.014516| 0.0154065| 0.0163551| 0.0159195| 0.0166555| 0.035184|
|3  |lapply+pmin     | 0.023827| 0.0248195| 0.0260818| 0.0257470| 0.0266990| 0.040983|
|2  |apply+min       | 0.024540| 0.0261630| 0.0276860| 0.0269445| 0.0279865| 0.071878|


|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int | 10.56477|  8.970306|  7.251451|  7.562708|  6.823228| 2.470439|
|3  |lapply+pmin     | 17.34134| 14.450946| 11.563994| 12.231354| 10.937730| 2.877616|
|2  |apply+min       | 17.86026| 15.233188| 12.275278| 12.800237| 11.465178| 5.046903|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|    uq|    max|
|:--|:-------|-----:|------:|-------:|------:|-----:|------:|
|2  |rowMins | 1.374| 1.7175| 2.25543|  2.105| 2.441| 14.242|
|1  |colMins | 1.306| 1.8710| 2.21096|  2.199| 2.388|  9.156|


|   |expr    |       min|       lq|      mean|   median|        uq|       max|
|:--|:-------|---------:|--------:|---------:|--------:|---------:|---------:|
|2  |rowMins | 1.0000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|1  |colMins | 0.9505095| 1.089374| 0.9802831| 1.044656| 0.9782876| 0.6428872|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602608 85.6    2637877 140.9  2637877 140.9
Vcells 2893097 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602602 85.6    2637877 140.9  2637877 140.9
Vcells 2903204 22.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.014934| 0.0173765| 0.0186456| 0.0182010| 0.0187860| 0.033391|
|4  |lapply+pmin.int | 0.168945| 0.1815060| 0.2456483| 0.1873785| 0.1916365| 6.000730|
|2  |apply+min       | 0.209345| 0.2178360| 0.2273375| 0.2221100| 0.2323865| 0.330204|
|3  |lapply+pmin     | 0.230917| 0.2445880| 0.2527698| 0.2480750| 0.2602330| 0.320363|


|   |expr            |      min|       lq|     mean|   median|       uq|        max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|----------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|   1.000000|
|4  |lapply+pmin.int | 11.31278| 10.44549| 13.17461| 10.29496| 10.20103| 179.711000|
|2  |apply+min       | 14.01801| 12.53624| 12.19257| 12.20318| 12.37020|   9.889012|
|3  |lapply+pmin     | 15.46250| 14.07579| 13.55656| 13.62975| 13.85250|   9.594292|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMins         | 0.019961| 0.0217110| 0.0239282| 0.022536| 0.0237260| 0.049511|
|4  |lapply+pmin.int | 0.183283| 0.1946575| 0.2041195| 0.198794| 0.2092895| 0.314440|
|2  |apply+min       | 0.203779| 0.2183700| 0.2974339| 0.226359| 0.2394375| 6.018988|
|3  |lapply+pmin     | 0.242875| 0.2585055| 0.2803906| 0.266000| 0.2795870| 0.464219|


|   |expr            |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |lapply+pmin.int |  9.182055|  8.965847|  8.530509|  8.821175|  8.821103|   6.350912|
|2  |apply+min       | 10.208857| 10.058035| 12.430283| 10.044329| 10.091777| 121.568702|
|3  |lapply+pmin     | 12.167477| 11.906660| 11.718011| 11.803337| 11.783992|   9.376078|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|1  |colMins | 14.934| 17.3765| 18.64558| 18.201| 18.786| 33.391|
|2  |rowMins | 19.961| 21.7110| 23.92817| 22.536| 23.726| 49.511|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.336614| 1.249446| 1.283316| 1.238174| 1.262962| 1.482765|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602713 85.6    2637877 140.9  2637877 140.9
Vcells 2894178 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602707 85.6    2637877 140.9  2637877 140.9
Vcells 2904285 22.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins         | 0.012419| 0.0137680| 0.0161532| 0.015201| 0.0181460| 0.025107|
|2  |apply+min       | 0.113262| 0.1250555| 0.1383916| 0.130764| 0.1412625| 0.258621|
|4  |lapply+pmin.int | 1.087153| 1.1592795| 1.2241488| 1.187399| 1.2377555| 3.413854|
|3  |lapply+pmin     | 1.663250| 1.7425430| 1.8903464| 1.778785| 1.9289495| 4.199207|


|   |expr            |        min|         lq|       mean|     median|         uq|       max|
|:--|:---------------|----------:|----------:|----------:|----------:|----------:|---------:|
|1  |colMins         |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.00000|
|2  |apply+min       |   9.120058|   9.083055|   8.567428|   8.602329|   7.784774|  10.30075|
|4  |lapply+pmin.int |  87.539496|  84.201010|  75.783577|  78.113183|  68.210928| 135.97220|
|3  |lapply+pmin     | 133.927853| 126.564715| 117.025983| 117.017663| 106.301637| 167.25244|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.017919| 0.0200165| 0.0242008| 0.0237840| 0.027315| 0.039195|
|2  |apply+min       | 0.110480| 0.1227595| 0.1391090| 0.1315455| 0.152522| 0.263399|
|4  |lapply+pmin.int | 1.108883| 1.1780000| 1.2457716| 1.2027450| 1.254001| 3.306043|
|3  |lapply+pmin     | 1.684802| 1.7600360| 1.9263712| 1.8124440| 1.946081| 4.646871|


|   |expr            |       min|        lq|      mean|   median|        uq|        max|
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|----------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.000000|
|2  |apply+min       |  6.165523|  6.132915|  5.748116|  5.53084|  5.583818|   6.720219|
|4  |lapply+pmin.int | 61.883085| 58.851448| 51.476487| 50.56950| 45.908878|  84.348590|
|3  |lapply+pmin     | 94.023216| 87.929258| 79.599516| 76.20434| 71.245854| 118.557750|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|     uq|    max|
|:--|:-------|------:|-------:|--------:|------:|------:|------:|
|1  |colMins | 12.419| 13.7680| 16.15322| 15.201| 18.146| 25.107|
|2  |rowMins | 17.919| 20.0165| 24.20079| 23.784| 27.315| 39.195|


|   |expr    |     min|       lq|     mean|   median|      uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMins | 1.44287| 1.453842| 1.498202| 1.564634| 1.50529| 1.561118|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602827 85.7    2637877 140.9  2637877 140.9
Vcells 2894256 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602821 85.6    2637877 140.9  2637877 140.9
Vcells 2904363 22.2    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.032337| 0.0360880| 0.0386705| 0.0380760| 0.0404420| 0.051801|
|4  |lapply+pmin.int | 0.081949| 0.0910945| 0.0960687| 0.0945965| 0.0996335| 0.121744|
|3  |lapply+pmin     | 0.097580| 0.1035820| 0.1321278| 0.1072365| 0.1121230| 2.401003|
|2  |apply+min       | 1.033535| 1.0872650| 1.1382235| 1.1076145| 1.1302395| 3.340242|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.534218|  2.524232|  2.484289|  2.484413|  2.463615|  2.350225|
|3  |lapply+pmin     |  3.017596|  2.870262|  3.416759|  2.816380|  2.772439| 46.350515|
|2  |apply+min       | 31.961375| 30.128159| 29.433890| 29.089571| 27.947171| 64.482191|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.037604| 0.0401990| 0.0430146| 0.0423695| 0.0444190| 0.054691|
|4  |lapply+pmin.int | 0.097354| 0.1061805| 0.1115137| 0.1106875| 0.1144095| 0.149864|
|3  |lapply+pmin     | 0.107982| 0.1157575| 0.1230912| 0.1217770| 0.1252155| 0.223947|
|2  |apply+min       | 0.988643| 1.0828170| 1.1671499| 1.1133160| 1.1422570| 3.436555|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.588927|  2.641372|  2.592461|  2.612433|  2.575688|  2.740195|
|3  |lapply+pmin     |  2.871556|  2.879611|  2.861612|  2.874167|  2.818963|  4.094769|
|2  |apply+min       | 26.290900| 26.936416| 27.133788| 26.276355| 25.715505| 62.835841|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colMins | 32.337| 36.088| 38.67051| 38.0760| 40.442| 51.801|
|2  |rowMins | 37.604| 40.199| 43.01463| 42.3695| 44.419| 54.691|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.162878| 1.113916| 1.112337| 1.112761| 1.098338| 1.05579|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602933 85.7    2637877 140.9  2637877 140.9
Vcells 2895531 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1602927 85.7    2637877 140.9  2637877 140.9
Vcells 2995638 22.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|     mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMins         | 0.169601| 0.1746235| 0.181422| 0.1801345| 0.1858390| 0.231534|
|4  |lapply+pmin.int | 0.769140| 0.7983750| 1.163887| 0.8156175| 0.8815835| 4.969968|
|3  |lapply+pmin     | 0.840166| 0.8619355| 1.104218| 0.8870595| 0.9318775| 5.382418|
|2  |apply+min       | 2.042667| 2.1318995| 2.533090| 2.1608370| 2.2472040| 7.080550|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |lapply+pmin.int |  4.534997|  4.571979|  6.415357|  4.527825|  4.743802| 21.46539|
|3  |lapply+pmin     |  4.953780|  4.935965|  6.086459|  4.924429|  5.014435| 23.24677|
|2  |apply+min       | 12.043956| 12.208549| 13.962416| 11.995687| 12.092209| 30.58104|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMins         | 0.190786| 0.2028340| 0.2136785| 0.2083915| 0.2197740|   0.379575|
|4  |lapply+pmin.int | 0.874950| 0.9203725| 1.0512067| 0.9297295| 0.9549405|   4.733289|
|3  |lapply+pmin     | 0.939739| 0.9920320| 1.3204516| 1.0093055| 1.0651555|   5.288064|
|2  |apply+min       | 2.099982| 2.1844785| 3.9650417| 2.2442860| 2.3799695| 126.658645|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|4  |lapply+pmin.int |  4.586028|  4.537565|  4.919573|  4.461456|  4.345102|  12.46997|
|3  |lapply+pmin     |  4.925618|  4.890857|  6.179620|  4.843314|  4.846595|  13.93154|
|2  |apply+min       | 11.007003| 10.769785| 18.556113| 10.769566| 10.829168| 333.68542|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMins | 169.601| 174.6235| 181.4221| 180.1345| 185.839| 231.534|
|2  |rowMins | 190.786| 202.8340| 213.6785| 208.3915| 219.774| 379.575|


|   |expr    |      min|      lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.124911| 1.16155| 1.177798| 1.156866| 1.182604| 1.639392|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1603038 85.7    2637877 140.9  2637877 140.9
Vcells 2895600 22.1    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1603032 85.7    2637877 140.9  2637877 140.9
Vcells 2995707 22.9    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|--------:|
|1  |colMins         | 0.120521| 0.123769| 0.1336742| 0.132816| 0.137549| 0.284081|
|2  |apply+min       | 1.044644| 1.079389| 1.5978643| 1.093652| 1.119144| 6.402396|
|4  |lapply+pmin.int | 1.839233| 1.946557| 2.4962518| 2.038274| 2.126959| 6.957173|
|3  |lapply+pmin     | 2.425320| 2.565270| 2.7869816| 2.626438| 2.684048| 8.163900|


|   |expr            |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  8.667734|  8.720992| 11.95342|  8.234339|  8.136326| 22.53722|
|4  |lapply+pmin.int | 15.260685| 15.727339| 18.67414| 15.346600| 15.463282| 24.49010|
|3  |lapply+pmin     | 20.123630| 20.726272| 20.84905| 19.775012| 19.513399| 28.73793|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|        max|
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|----------:|
|1  |rowMins         | 0.168008| 0.174203| 0.1828912| 0.1800705| 0.184414|   0.263142|
|2  |apply+min       | 1.050031| 1.134124| 1.7537559| 1.1820680| 1.269123|   7.732256|
|4  |lapply+pmin.int | 1.889947| 2.045053| 3.6317680| 2.1100925| 2.165583| 125.670239|
|3  |lapply+pmin     | 2.516466| 2.609084| 3.0231519| 2.6884915| 2.745198|   7.834986|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |  6.249887|  6.510362|  9.589065|  6.564473|  6.881923|  29.38435|
|4  |lapply+pmin.int | 11.249149| 11.739479| 19.857530| 11.718146| 11.743054| 477.57575|
|3  |lapply+pmin     | 14.978251| 14.977259| 16.529780| 14.930216| 14.886061|  29.77475|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|      lq|     mean|   median|      uq|     max|
|:--|:-------|-------:|-------:|--------:|--------:|-------:|-------:|
|1  |colMins | 120.521| 123.769| 133.6743| 132.8160| 137.549| 284.081|
|2  |rowMins | 168.008| 174.203| 182.8912| 180.0705| 184.414| 263.142|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.394014| 1.407485| 1.368186| 1.355789| 1.340715| 0.9262921|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
Total processing time was 22.39 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMins')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:12:51 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



