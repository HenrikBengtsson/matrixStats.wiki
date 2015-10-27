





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
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 integer matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617705 33.0    1168576 62.5  1168576  62.5
Vcells 828551  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 616867 33.0    1168576 62.5  1168576  62.5
Vcells 826754  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.008293| 0.0091500| 0.0109224| 0.0097010| 0.0100245| 0.136702|
|4  |lapply+pmin.int | 0.050457| 0.0530965| 0.0551476| 0.0542590| 0.0551405| 0.129224|
|3  |lapply+pmin     | 0.082299| 0.0842885| 0.0870378| 0.0856555| 0.0878270| 0.149479|
|2  |apply+min       | 0.094020| 0.0964410| 0.0989712| 0.0981110| 0.0993505| 0.156391|


|   |expr            |       min|        lq|     mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|--------:|---------:|--------:|---------:|
|1  |colMins         |  1.000000|  1.000000| 1.000000|  1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int |  6.084288|  5.802896| 5.049047|  5.593135| 5.500574| 0.9452971|
|3  |lapply+pmin     |  9.923912|  9.211858| 7.968759|  8.829554| 8.761235| 1.0934661|
|2  |apply+min       | 11.337272| 10.540000| 9.061324| 10.113494| 9.910769| 1.1440286|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.008419| 0.0091860| 0.0115267| 0.0098630| 0.0104305| 0.167846|
|4  |lapply+pmin.int | 0.050511| 0.0529215| 0.0547818| 0.0543475| 0.0555615| 0.079618|
|3  |lapply+pmin     | 0.082075| 0.0856625| 0.0872469| 0.0869265| 0.0884245| 0.103643|
|2  |apply+min       | 0.092659| 0.0958230| 0.0982512| 0.0973890| 0.0987715| 0.156756|


|   |expr            |       min|        lq|     mean|   median|       uq|       max|
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|---------:|
|1  |rowMins         |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|4  |lapply+pmin.int |  5.999644|  5.761104| 4.752600| 5.510240| 5.326830| 0.4743515|
|3  |lapply+pmin     |  9.748783|  9.325332| 7.569115| 8.813394| 8.477494| 0.6174887|
|2  |apply+min       | 11.005939| 10.431417| 8.523790| 9.874176| 9.469489| 0.9339275|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|    lq|     mean| median|      uq|     max|
|:-------|-----:|-----:|--------:|------:|-------:|-------:|
|colMins | 8.293| 9.150| 10.92238|  9.701| 10.0245| 136.702|
|rowMins | 8.419| 9.186| 11.52670|  9.863| 10.4305| 167.846|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.015194| 1.003934| 1.055329| 1.016699| 1.040501| 1.227824|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 616975 33.0    1168576 62.5  1168576  62.5
Vcells 828094  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 616969 33.0    1168576 62.5  1168576  62.5
Vcells 833201  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.072836| 0.0742355| 0.0766237| 0.0759495| 0.0777590| 0.101417|
|4  |lapply+pmin.int | 0.744027| 0.7564255| 0.7649739| 0.7610095| 0.7690925| 0.803427|
|3  |lapply+pmin     | 0.949991| 0.9620350| 1.0521040| 0.9694050| 0.9826875| 8.620789|
|2  |apply+min       | 0.978325| 0.9902445| 1.0011698| 0.9955270| 1.0093725| 1.139332|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|4  |lapply+pmin.int | 10.21510| 10.18954|  9.98352| 10.01994|  9.89072|  7.922015|
|3  |lapply+pmin     | 13.04288| 12.95923| 13.73080| 12.76381| 12.63760| 85.003392|
|2  |apply+min       | 13.43189| 13.33923| 13.06607| 13.10775| 12.98078| 11.234132|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.077500| 0.0789190| 0.0810210| 0.0799900| 0.0817050| 0.111615|
|4  |lapply+pmin.int | 0.788739| 0.8072505| 0.8216361| 0.8130765| 0.8288015| 1.112168|
|2  |apply+min       | 0.978490| 0.9960205| 1.0815264| 1.0028085| 1.0169955| 8.396518|
|3  |lapply+pmin     | 0.996194| 1.0139260| 1.0294811| 1.0218925| 1.0389260| 1.146358|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|4  |lapply+pmin.int | 10.17728| 10.22885| 10.14103| 10.16473| 10.14383|  9.964324|
|2  |apply+min       | 12.62568| 12.62079| 13.34872| 12.53667| 12.44716| 75.227505|
|3  |lapply+pmin     | 12.85412| 12.84768| 12.70635| 12.77525| 12.71557| 10.270645|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|     uq|     max|
|:-------|------:|-------:|--------:|-------:|------:|-------:|
|colMins | 72.836| 74.2355| 76.62366| 75.9495| 77.759| 101.417|
|rowMins | 77.500| 78.9190| 81.02100| 79.9900| 81.705| 111.615|


|expr    |      min|      lq|     mean| median|       uq|      max|
|:-------|--------:|-------:|--------:|------:|--------:|--------:|
|colMins | 1.000000| 1.00000| 1.000000| 1.0000| 1.000000| 1.000000|
|rowMins | 1.064034| 1.06309| 1.057389| 1.0532| 1.050747| 1.100555|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617011 33.0    1168576 62.5  1168576  62.5
Vcells 828585  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617005 33.0    1168576 62.5  1168576  62.5
Vcells 833692  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         | 0.068054| 0.0709955| 0.0788628| 0.0751525| 0.0842605|  0.111925|
|2  |apply+min       | 0.605457| 0.6213710| 0.6532855| 0.6425200| 0.6755755|  0.981540|
|4  |lapply+pmin.int | 3.655417| 3.7452455| 4.1607797| 3.7860055| 3.8688675| 18.473585|
|3  |lapply+pmin     | 5.598785| 5.6690115| 5.8796495| 5.6990175| 5.8216110|  9.418960|


|   |expr            |       min|        lq|     mean|    median|        uq|        max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|----------:|
|1  |colMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.000000|
|2  |apply+min       |  8.896714|  8.752259|  8.28382|  8.549549|  8.017701|   8.769623|
|4  |lapply+pmin.int | 53.713478| 52.753280| 52.75971| 50.377639| 45.915554| 165.053250|
|3  |lapply+pmin     | 82.269742| 79.850293| 74.55540| 75.832707| 69.090630|  84.154210|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.081399| 0.084579| 0.0924758| 0.0902015| 0.097390| 0.113949|
|2  |apply+min       | 0.615432| 0.632582| 0.6580603| 0.6457345| 0.681554| 0.738395|
|4  |lapply+pmin.int | 3.617520| 3.709986| 3.8099177| 3.7346370| 3.778433| 7.212455|
|3  |lapply+pmin     | 5.494200| 5.645409| 6.0106366| 5.7119240| 5.789232| 9.476266|


|   |expr            |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|2  |apply+min       |  7.560683|  7.479185|  7.116027|  7.15880|  6.998193|  6.480048|
|4  |lapply+pmin.int | 44.441824| 43.864151| 41.199079| 41.40327| 38.796930| 63.295465|
|3  |lapply+pmin     | 67.497144| 66.747165| 64.996860| 63.32405| 59.443808| 83.162345|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |    min|      lq|     mean|  median|      uq|     max|
|:-------|------:|-------:|--------:|-------:|-------:|-------:|
|colMins | 68.054| 70.9955| 78.86283| 75.1525| 84.2605| 111.925|
|rowMins | 81.399| 84.5790| 92.47580| 90.2015| 97.3900| 113.949|


|expr    |      min|       lq|     mean|   median|      uq|      max|
|:-------|--------:|--------:|--------:|--------:|-------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowMins | 1.196094| 1.191329| 1.172616| 1.200246| 1.15582| 1.018083|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617050 33.0    1168576 62.5  1168576  62.5
Vcells 829361  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617044 33.0    1168576 62.5  1168576  62.5
Vcells 834468  6.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.113361| 0.1157570| 0.1197115| 0.1193420| 0.122293| 0.145158|
|4  |lapply+pmin.int | 0.441679| 0.4478945| 0.4519392| 0.4505005| 0.454351| 0.474660|
|3  |lapply+pmin     | 0.473494| 0.4812390| 0.4859882| 0.4845660| 0.489395| 0.508981|
|2  |apply+min       | 4.177690| 4.2843425| 4.4687552| 4.3526695| 4.425282| 8.298095|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  3.896216|  3.869265|  3.775237|  3.774870|  3.715266|  3.269954|
|3  |lapply+pmin     |  4.176869|  4.157321|  4.059662|  4.060314|  4.001824|  3.506393|
|2  |apply+min       | 36.852974| 37.011520| 37.329376| 36.472235| 36.185898| 57.165950|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.104724| 0.1100085| 0.1145826| 0.1122745| 0.1155895| 0.206855|
|4  |lapply+pmin.int | 0.491112| 0.4980040| 0.5031358| 0.5009800| 0.5057280| 0.543059|
|3  |lapply+pmin     | 0.525037| 0.5316300| 0.5410389| 0.5389400| 0.5456030| 0.614671|
|2  |apply+min       | 4.157398| 4.2735310| 4.4569273| 4.3440195| 4.4542795| 8.381434|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  4.689584|  4.526959|  4.391032|  4.462100|  4.375207|  2.625312|
|3  |lapply+pmin     |  5.013531|  4.832627|  4.721825|  4.800199|  4.720178|  2.971507|
|2  |apply+min       | 39.698617| 38.847280| 38.897073| 38.691061| 38.535330| 40.518402|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMins | 104.724| 110.0085| 114.5826| 112.2745| 115.5895| 206.855|
|1  |colMins | 113.361| 115.7570| 119.7115| 119.3420| 122.2930| 145.158|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMins | 1.082474| 1.052255| 1.044762| 1.062948| 1.057994| 0.7017379|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617083 33.0    1168576 62.5  1168576  62.5
Vcells 829837  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617077 33.0    1168576 62.5  1168576  62.5
Vcells 879944  6.8    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|       mean|    median|        uq|       max|
|:--|:---------------|--------:|--------:|----------:|---------:|---------:|---------:|
|1  |colMins         | 0.671675| 0.677518|  0.7447835| 0.6892625| 0.7039575|  5.925697|
|4  |lapply+pmin.int | 4.010558| 4.046428|  4.2899707| 4.0658805| 4.0842060| 10.136085|
|3  |lapply+pmin     | 4.232613| 4.260542|  4.5132753| 4.2742860| 4.2959905| 10.595230|
|2  |apply+min       | 9.297034| 9.430620| 10.1340774| 9.5011180| 9.5778035| 15.380838|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  5.970980|  5.972429|  5.760024|  5.898885|  5.801779| 1.710530|
|3  |lapply+pmin     |  6.301579|  6.288456|  6.059849|  6.201245|  6.102628| 1.788014|
|2  |apply+min       | 13.841566| 13.919365| 13.606743| 13.784470| 13.605656| 2.595617|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|        max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|----------:|
|1  |rowMins         | 0.695580| 0.7108905| 0.7780843| 0.720644| 0.7346925|   6.150554|
|4  |lapply+pmin.int | 4.675524| 4.7042855| 6.2092927| 4.718171| 4.7384080| 113.277494|
|3  |lapply+pmin     | 4.879682| 4.9113850| 5.3594316| 4.931987| 4.9511680|  10.528582|
|2  |apply+min       | 9.419568| 9.5027085| 9.8542717| 9.570680| 9.6380700|  15.074301|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  6.721763|  6.617454|  7.980231|  6.547159|  6.449512| 18.417446|
|3  |lapply+pmin     |  7.015271|  6.908779|  6.887983|  6.843860|  6.739102|  1.711810|
|2  |apply+min       | 13.542034| 13.367331| 12.664786| 13.280731| 13.118509|  2.450885|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|      max|
|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 671.675| 677.5180| 744.7835| 689.2625| 703.9575| 5925.697|
|rowMins | 695.580| 710.8905| 778.0843| 720.6440| 734.6925| 6150.554|


|expr    |     min|       lq|     mean|   median|      uq|      max|
|:-------|-------:|--------:|--------:|--------:|-------:|--------:|
|colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|rowMins | 1.03559| 1.049257| 1.044712| 1.045529| 1.04366| 1.037946|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617120 33.0    1168576 62.5  1168576  62.5
Vcells 830514  6.4    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617114 33.0    1168576 62.5  1168576  62.5
Vcells 880621  6.8    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|       mean|    median|        uq|       max|
|:--|:---------------|--------:|--------:|----------:|---------:|---------:|---------:|
|1  |colMins         | 0.615973| 0.625358|  0.6391735| 0.6372475| 0.6516755|  0.689209|
|2  |apply+min       | 5.596525| 5.653669|  5.9808257| 5.7152070| 5.8097150| 12.734653|
|4  |lapply+pmin.int | 7.310447| 7.455236|  7.9620890| 7.5013535| 7.5548195| 14.921107|
|3  |lapply+pmin     | 9.268297| 9.383634| 10.2257632| 9.4261510| 9.4917135| 17.709892|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  9.085666|  9.040692|  9.357124|  8.968583|  8.915043| 18.47720|
|4  |lapply+pmin.int | 11.868129| 11.921549| 12.456851| 11.771491| 11.592916| 21.64961|
|3  |lapply+pmin     | 15.046596| 15.005220| 15.998416| 14.791978| 14.565092| 25.69597|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|       mean|   median|       uq|      max|
|:--|:---------------|--------:|---------:|----------:|--------:|--------:|--------:|
|1  |rowMins         | 0.652393| 0.6612875|  0.6750683| 0.677038| 0.687510|  0.70854|
|2  |apply+min       | 5.667130| 5.7390530|  6.3838888| 5.794804| 5.893206| 13.38524|
|4  |lapply+pmin.int | 7.826625| 7.9114085|  8.3821918| 7.939673| 8.000248| 14.83018|
|3  |lapply+pmin     | 9.721058| 9.8580450| 10.5391994| 9.906667| 9.974276| 21.38528|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  8.686681|  8.678605|  9.456656|  8.559052|  8.571811| 18.89129|
|4  |lapply+pmin.int | 11.996795| 11.963644| 12.416806| 11.727071| 11.636556| 20.93061|
|3  |lapply+pmin     | 14.900617| 14.907351| 15.612049| 14.632365| 14.507827| 30.18218|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colMins | 615.973| 625.3580| 639.1735| 637.2475| 651.6755| 689.209|
|rowMins | 652.393| 661.2875| 675.0683| 677.0380| 687.5100| 708.540|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.059126| 1.057454| 1.056158| 1.062441| 1.054988| 1.028048|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x100,benchmark.png)



## Data type "double"

### Data
```r
> rmatrix <- function(nrow, ncol, mode = c("logical", 
+     "double", "integer", "index"), range = c(-100, +100), naProb = 0) {
+     mode <- match.arg(mode)
+     n <- nrow * ncol
+     if (mode == "logical") {
+         X <- sample(c(FALSE, TRUE), size = n, replace = TRUE)
+     }
+     else if (mode == "index") {
+         X <- seq_len(n)
+         mode <- "integer"
+     }
+     else {
+         X <- runif(n, min = range[1], max = range[2])
+     }
+     storage.mode(X) <- mode
+     if (naProb > 0) 
+         X[sample(n, size = naProb * n)] <- NA
+     dim(X) <- c(nrow, ncol)
+     X
+ }
> rmatrices <- function(scale = 10, seed = 1, ...) {
+     set.seed(seed)
+     data <- list()
+     data[[1]] <- rmatrix(nrow = scale * 1, ncol = scale * 1, 
+         ...)
+     data[[2]] <- rmatrix(nrow = scale * 10, ncol = scale * 10, 
+         ...)
+     data[[3]] <- rmatrix(nrow = scale * 100, ncol = scale * 1, 
+         ...)
+     data[[4]] <- t(data[[3]])
+     data[[5]] <- rmatrix(nrow = scale * 10, ncol = scale * 100, 
+         ...)
+     data[[6]] <- t(data[[5]])
+     names(data) <- sapply(data, FUN = function(x) paste(dim(x), 
+         collapse = "x"))
+     data
+ }
> data <- rmatrices(mode = mode)
```

### Results

#### 10x10 double matrix


```r
> X <- data[["10x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617162 33.0    1168576 62.5  1168576  62.5
Vcells 946345  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617147 33.0    1168576 62.5  1168576  62.5
Vcells 946537  7.3    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.008726| 0.0095805| 0.0103383| 0.0102780| 0.0105835| 0.036828|
|4  |lapply+pmin.int | 0.051799| 0.0540785| 0.0556940| 0.0553285| 0.0562930| 0.086536|
|3  |lapply+pmin     | 0.082146| 0.0855735| 0.0881779| 0.0872370| 0.0894890| 0.132188|
|2  |apply+min       | 0.094909| 0.0975160| 0.1004025| 0.0993990| 0.1009255| 0.167961|


|   |expr            |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |colMins         |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int |  5.936168|  5.644643| 5.387146| 5.383197| 5.318940| 2.349734|
|3  |lapply+pmin     |  9.413935|  8.932049| 8.529226| 8.487741| 8.455520| 3.589334|
|2  |apply+min       | 10.876576| 10.178592| 9.711680| 9.671045| 9.536117| 4.560688|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.008712| 0.0095190| 0.0105357| 0.0103375| 0.0107765| 0.044534|
|4  |lapply+pmin.int | 0.051283| 0.0535505| 0.0551277| 0.0549405| 0.0558735| 0.081272|
|3  |lapply+pmin     | 0.082488| 0.0856485| 0.0876292| 0.0872210| 0.0888540| 0.104578|
|2  |apply+min       | 0.095112| 0.0976310| 0.1002727| 0.0990435| 0.1008450| 0.159091|


|   |expr            |       min|        lq|     mean|   median|       uq|      max|
|:--|:---------------|---------:|---------:|--------:|--------:|--------:|--------:|
|1  |rowMins         |  1.000000|  1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|4  |lapply+pmin.int |  5.886478|  5.625643| 5.232453| 5.314680| 5.184754| 1.824943|
|3  |lapply+pmin     |  9.468320|  8.997636| 8.317338| 8.437340| 8.245163| 2.348273|
|2  |apply+min       | 10.917355| 10.256434| 9.517398| 9.580991| 9.357862| 3.572349|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |   min|     lq|     mean|  median|      uq|    max|
|:-------|-----:|------:|--------:|-------:|-------:|------:|
|colMins | 8.726| 9.5805| 10.33832| 10.2780| 10.5835| 36.828|
|rowMins | 8.712| 9.5190| 10.53573| 10.3375| 10.7765| 44.534|


|expr    |       min|        lq|     mean|   median|       uq|      max|
|:-------|---------:|---------:|--------:|--------:|--------:|--------:|
|colMins | 1.0000000| 1.0000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 0.9983956| 0.9935807| 1.019095| 1.005789| 1.018236| 1.209243|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617191 33.0    1168576 62.5  1168576  62.5
Vcells 947290  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617185 33.0    1168576 62.5  1168576  62.5
Vcells 957397  7.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.101349| 0.1026125| 0.1053230| 0.1037610| 0.105977| 0.129521|
|4  |lapply+pmin.int | 0.815906| 0.8260765| 0.8309644| 0.8292495| 0.834621| 0.870917|
|2  |apply+min       | 0.996584| 1.0084540| 1.2278144| 1.0164050| 1.026784| 8.108887|
|3  |lapply+pmin     | 1.018011| 1.0340995| 1.0441048| 1.0377900| 1.048269| 1.215323|


|   |expr            |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int |  8.050459|  8.050447|  7.889673|  7.991919| 7.875492|  6.724137|
|2  |apply+min       |  9.833190|  9.827789| 11.657604|  9.795636| 9.688744| 62.606736|
|3  |lapply+pmin     | 10.044608| 10.077715|  9.913355| 10.001735| 9.891472|  9.383212|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.111740| 0.1134505| 0.1166955| 0.1148355| 0.1178015| 0.149373|
|4  |lapply+pmin.int | 0.848393| 0.8617970| 0.8683644| 0.8662995| 0.8732285| 0.931971|
|2  |apply+min       | 1.000674| 1.0167950| 1.1652043| 1.0208315| 1.0316995| 8.002387|
|3  |lapply+pmin     | 1.048258| 1.0685400| 1.1467863| 1.0751215| 1.0813415| 8.197534|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|4  |lapply+pmin.int | 7.592563| 7.596238| 7.441287| 7.543830| 7.412711|  6.23922|
|2  |apply+min       | 8.955379| 8.962455| 9.985001| 8.889511| 8.757949| 53.57318|
|3  |lapply+pmin     | 9.381224| 9.418557| 9.827172| 9.362275| 9.179353| 54.87962|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colMins | 101.349| 102.6125| 105.3230| 103.7610| 105.9770| 129.521|
|rowMins | 111.740| 113.4505| 116.6955| 114.8355| 117.8015| 149.373|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.102527| 1.105621| 1.107976| 1.106731| 1.111576| 1.153272|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617227 33.0    1168576 62.5  1168576  62.5
Vcells 948326  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617221 33.0    1168576 62.5  1168576  62.5
Vcells 958433  7.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.093179| 0.0949125| 0.1036920| 0.0997405| 0.1090135| 0.128357|
|2  |apply+min       | 0.605019| 0.6197800| 0.6433141| 0.6336560| 0.6679835| 0.704026|
|4  |lapply+pmin.int | 3.711666| 3.7706655| 4.0571263| 3.7928140| 3.8484660| 7.501936|
|3  |lapply+pmin     | 5.593438| 5.6852695| 5.8650706| 5.7281045| 5.7865310| 9.521501|


|   |expr            |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |apply+min       |  6.493083|  6.530015|  6.204087|  6.353046|  6.12753|  5.484905|
|4  |lapply+pmin.int | 39.833718| 39.727807| 39.126713| 38.026820| 35.30266| 58.445866|
|3  |lapply+pmin     | 60.028955| 59.900113| 56.562432| 57.430076| 53.08087| 74.179834|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.117593| 0.1215735| 0.1298844| 0.1268680| 0.136674| 0.152245|
|2  |apply+min       | 0.612044| 0.6240855| 0.6470352| 0.6351395| 0.669192| 0.726906|
|4  |lapply+pmin.int | 3.716981| 3.7853255| 3.8900816| 3.8135165| 3.860696| 7.225895|
|3  |lapply+pmin     | 5.622137| 5.7187145| 6.0746038| 5.7562965| 5.860290| 9.528496|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  5.204766|  5.133401|  4.981623|  5.006302|  4.896264|  4.77458|
|4  |lapply+pmin.int | 31.608863| 31.136107| 29.950331| 30.058931| 28.247483| 47.46228|
|3  |lapply+pmin     | 47.810133| 47.039153| 46.769300| 45.372328| 42.877870| 62.58659|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|       lq|     mean|   median|       uq|     max|
|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|colMins |  93.179|  94.9125| 103.6920|  99.7405| 109.0135| 128.357|
|rowMins | 117.593| 121.5735| 129.8844| 126.8680| 136.6740| 152.245|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.262012| 1.280901| 1.252599| 1.271981| 1.253735| 1.186106|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617266 33.0    1168576 62.5  1168576  62.5
Vcells 948353  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617260 33.0    1168576 62.5  1168576  62.5
Vcells 958460  7.4    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.143670| 0.1530820| 0.1956373| 0.1575695| 0.1670440| 3.701830|
|4  |lapply+pmin.int | 0.480240| 0.4887545| 0.5419757| 0.4961810| 0.5072170| 4.022677|
|3  |lapply+pmin     | 0.515121| 0.5247105| 0.5872503| 0.5314325| 0.5571515| 4.142042|
|2  |apply+min       | 4.336546| 4.4816655| 4.7272176| 4.5598445| 4.8224580| 7.990948|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  3.342660|  3.192763|  2.770308|  3.148966|  3.036427| 1.086672|
|3  |lapply+pmin     |  3.585446|  3.427643|  3.001729|  3.372686|  3.335358| 1.118917|
|2  |apply+min       | 30.184075| 29.276241| 24.163168| 28.938624| 28.869388| 2.158648|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.141284| 0.1448655| 0.1555772| 0.1505695| 0.1638675| 0.201126|
|4  |lapply+pmin.int | 0.538651| 0.5448135| 0.6387497| 0.5531455| 0.5777130| 4.303977|
|3  |lapply+pmin     | 0.568755| 0.5801130| 0.6354423| 0.5873090| 0.6120220| 4.211954|
|2  |apply+min       | 4.382973| 4.5152995| 4.6542640| 4.5635825| 4.6907985| 8.182417|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|4  |lapply+pmin.int |  3.812541|  3.760823|  4.105676|  3.673689|  3.525489| 21.39941|
|3  |lapply+pmin     |  4.025615|  4.004494|  4.084418|  3.900584|  3.734859| 20.94187|
|2  |apply+min       | 31.022430| 31.168908| 29.916104| 30.308811| 28.625557| 40.68304|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins | 141.284| 144.8655| 155.5772| 150.5695| 163.8675|  201.126|
|1  |colMins | 143.670| 153.0820| 195.6373| 157.5695| 167.0440| 3701.830|


|   |expr    |      min|       lq|     mean|  median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|-------:|--------:|--------:|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|  1.00000|
|1  |colMins | 1.016888| 1.056718| 1.257494| 1.04649| 1.019385| 18.40553|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617299 33.0    1168576 62.5  1168576  62.5
Vcells 949593  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617293 33.0    1168576 62.5  1168576  62.5
Vcells 1049700  8.1    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|       mean|   median|         uq|       max|
|:--|:---------------|--------:|--------:|----------:|--------:|----------:|---------:|
|1  |colMins         | 0.942137| 0.962273|  0.9800542| 0.978591|  0.9929305|   1.02267|
|4  |lapply+pmin.int | 4.785707| 4.842539|  5.2117009| 4.881787|  4.9650025|  10.10716|
|3  |lapply+pmin     | 5.001337| 5.058298|  6.0068618| 5.099365|  5.2334130|  10.58542|
|2  |apply+min       | 9.669938| 9.762286| 11.6918304| 9.888322| 10.0280380| 118.16727|


|   |expr            |       min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|4  |lapply+pmin.int |  5.079630|  5.032397|  5.317768|  4.988588|  5.000352|   9.883108|
|3  |lapply+pmin     |  5.308503|  5.256614|  6.129112|  5.210926|  5.270674|  10.350768|
|2  |apply+min       | 10.263834| 10.145027| 11.929780| 10.104653| 10.099436| 115.547798|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|        max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|----------:|
|1  |rowMins         | 1.043213| 1.055043|  1.116013|  1.076439|  1.086880|   5.350985|
|4  |lapply+pmin.int | 5.175118| 5.207458|  5.858700|  5.226618|  5.258381|  10.086860|
|3  |lapply+pmin     | 5.378341| 5.429816|  6.142065|  5.452196|  5.478459|  10.468804|
|2  |apply+min       | 9.775079| 9.970685| 11.843557| 10.080104| 10.232743| 120.230519|


|   |expr            |      min|       lq|      mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int | 4.960749| 4.935778|  5.249672| 4.855473| 4.838051|  1.885047|
|3  |lapply+pmin     | 5.155554| 5.146535|  5.503580| 5.065032| 5.040537|  1.956426|
|2  |apply+min       | 9.370166| 9.450501| 10.612387| 9.364310| 9.414786| 22.468857|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |      min|       lq|      mean|   median|        uq|      max|
|:-------|--------:|--------:|---------:|--------:|---------:|--------:|
|colMins |  942.137|  962.273|  980.0542|  978.591|  992.9305| 1022.670|
|rowMins | 1043.213| 1055.043| 1116.0125| 1076.438| 1086.8800| 5350.985|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.107284| 1.096407| 1.138725| 1.099988| 1.094618| 5.232367|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
         used (Mb) gc trigger (Mb) max used  (Mb)
Ncells 617336 33.0    1168576 62.5  1168576  62.5
Vcells 949618  7.3    2720218 20.8 46816319 357.2
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 2, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+         ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), 
+         function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger (Mb) max used  (Mb)
Ncells  617330 33.0    1168576 62.5  1168576  62.5
Vcells 1049725  8.1    2720218 20.8 46816319 357.2
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), 
+     `apply+min` = apply(X, MARGIN = 1, FUN = min, na.rm = FALSE), 
+     `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+         i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), 
+         function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|         lq|       mean|     median|         uq|        max|
|:--|:---------------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |colMins         |  0.866068|  0.8776495|  0.8943825|  0.8965545|  0.9064175|   0.944672|
|2  |apply+min       |  5.676211|  5.7379990|  7.8664771|  5.7679140|  5.8212310| 113.881533|
|4  |lapply+pmin.int |  8.110361|  8.2820220|  8.7998569|  8.3595385|  8.4397215|  15.590861|
|3  |lapply+pmin     | 10.114855| 10.2647945| 11.2708631| 10.3463555| 10.5603895|  17.366584|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |  6.554002|  6.537916|  8.795429|  6.433423|  6.422240| 120.55140|
|4  |lapply+pmin.int |  9.364578|  9.436594|  9.839031|  9.324072|  9.311075|  16.50399|
|3  |lapply+pmin     | 11.679054| 11.695779| 12.601838| 11.540130| 11.650690|  18.38372|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  0.999569|  1.015627|  1.030076|  1.036128|  1.042022|  1.066852|
|2  |apply+min       |  6.018149|  6.109814|  7.359108|  6.174543|  6.363256| 12.653410|
|4  |lapply+pmin.int |  8.352648|  8.489109|  9.341636|  8.541375|  8.624033| 14.940158|
|3  |lapply+pmin     | 10.273801| 10.447658| 11.048932| 10.510784| 10.592670| 16.621307|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  6.020744|  6.015803|  7.144241|  5.959247|  6.106642| 11.86051|
|4  |lapply+pmin.int |  8.356250|  8.358487|  9.068884|  8.243552|  8.276248| 14.00396|
|3  |lapply+pmin     | 10.278231| 10.286899| 10.726331| 10.144291| 10.165496| 15.57977|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|expr    |     min|        lq|      mean|    median|        uq|      max|
|:-------|-------:|---------:|---------:|---------:|---------:|--------:|
|colMins | 866.068|  877.6495|  894.3825|  896.5545|  906.4175|  944.672|
|rowMins | 999.569| 1015.6275| 1030.0756| 1036.1280| 1042.0220| 1066.852|


|expr    |      min|       lq|     mean|   median|       uq|      max|
|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|rowMins | 1.154146| 1.157213| 1.151717| 1.155678| 1.149605| 1.129336|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
 [1] Rcpp_0.12.1      magrittr_1.5     MASS_7.3-44      munsell_0.4.2   
 [5] colorspace_1.2-6 R.cache_0.11.0   stringr_1.0.0    highr_0.5.1     
 [9] plyr_1.8.3       tools_3.2.2      grid_3.2.2       gtable_0.1.2    
[13] digest_0.6.8     R.rsp_0.20.0     reshape2_1.4.1   base64enc_0.1-3 
[17] mime_0.4         labeling_0.3     stringi_1.0-1    scales_0.3.0    
[21] proto_0.3-10    
```
Total processing time was 48.52 secs.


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
Copyright Henrik Bengtsson. Last updated on 2015-10-27 11:41:56 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABI1BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0GBvkHB/gfH+AgIN8hId4iIt0kJNslJdomJtk+PsE/P8BAQL9yco10dIt1dYp2dol9fYJ/f4CAgH+Dg3yVlWqWlmmYmGeZmWacnGOdnWKenmGfn2CgoF+hoV6iol3l5Rrm5hno6Bfy8g3z8wz39wj4+Af5+Qb//wAmJPJOAAAAYXRSTlMAAQMGBwgJCgsMDiUmKD4/QFlaXF1eY2RmaGprbJ+goaWqrK2vsbu8vsTGx8jh5OXm5/Lz+vv/////////////////////////////////////////////////////////hU9TewAAATpJREFUOI29k9daAjEQhYNuUxewgBV7w4KiyFlQFBbsvRdEdt//KZzwLWy2oFf6XyU5J9/MZCaM/TNqNB6Pyt1UJZXOg8inU0qYnsyiw1YyIMtzXCiYtZpZ4KtZX6D+TTos39dton5Xps2GJuo9y3T72rIdrCsDWIoIhgm68mYLPNPBmKtrO8C57eEUyKodQwI4tLyG5gEw3DEs+AJwnoD5ti7lsN/wGxpF5Hodgw6Yft22S4DuGAaB46BBqONXQ3gIKmPgpyQ/i9htJ8nLfPUbHoUy2QhQanr1L89DaTQKZ17DCbDtPjUbp5RfRP2BDkaFbkao3cal2+4Lavei2G7Wt84H5vaDy+83R7RZU5kHaaY1cpVqtWLw1bTE/CQy7tBmhgIyoUyttsZ+b2UydOw5sh6L6V0/zl/xDYw9kI6Afx8rAAAAAElFTkSuQmCC"
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



