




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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3185196 170.2    4823098 257.6  4823098 257.6
Vcells 6288506  48.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183111  170    4823098 257.6  4823098 257.6
Vcells 6282660   48   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.001305| 0.001612| 0.0020999| 0.0021335| 0.0023100| 0.010955|
|4  |lapply+pmin.int | 0.012077| 0.013055| 0.0145116| 0.0137665| 0.0146265| 0.051836|
|3  |lapply+pmin     | 0.019724| 0.020863| 0.0221738| 0.0217335| 0.0229445| 0.036474|
|2  |apply+min       | 0.023115| 0.024698| 0.0264533| 0.0256445| 0.0264600| 0.076045|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  9.254406|  8.098635|  6.910634|  6.452543|  6.331818| 4.731721|
|3  |lapply+pmin     | 15.114176| 12.942308| 10.559460| 10.186782|  9.932684| 3.329439|
|2  |apply+min       | 17.712644| 15.321340| 12.597390| 12.019920| 11.454546| 6.941579|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.001404| 0.0017395| 0.0021790| 0.0021410| 0.0024065| 0.011877|
|4  |lapply+pmin.int | 0.012026| 0.0128650| 0.0136741| 0.0132480| 0.0137930| 0.028116|
|3  |lapply+pmin     | 0.019726| 0.0208125| 0.0227069| 0.0216925| 0.0226130| 0.072271|
|2  |apply+min       | 0.022815| 0.0248645| 0.0266275| 0.0257075| 0.0262910| 0.080314|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  8.565527|  7.395803|  6.275354|  6.187763|  5.731560| 2.367265|
|3  |lapply+pmin     | 14.049857| 11.964645| 10.420728| 10.131948|  9.396634| 6.084954|
|2  |apply+min       | 16.250000| 14.294050| 12.220004| 12.007240| 10.924995| 6.762145|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x10,benchmark.png)
![](figures/rowMins,integer,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|1  |colMins | 1.305| 1.6120| 2.09990| 2.1335| 2.3100| 10.955|
|2  |rowMins | 1.404| 1.7395| 2.17901| 2.1410| 2.4065| 11.877|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.075862| 1.079094| 1.037673| 1.003515| 1.041775| 1.084162|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x10,benchmark.png)

#### 100x100 integer matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3181747 170.0    4823098 257.6  4823098 257.6
Vcells 5899446  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3181741 170.0    4823098 257.6  4823098 257.6
Vcells 5904553  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins         | 0.017195| 0.0194595| 0.0203184| 0.020251| 0.0208155| 0.029515|
|4  |lapply+pmin.int | 0.168174| 0.1754435| 0.1810732| 0.181060| 0.1854530| 0.213459|
|2  |apply+min       | 0.175267| 0.1861130| 0.1933119| 0.190257| 0.1960680| 0.278880|
|3  |lapply+pmin     | 0.223632| 0.2332930| 0.2434649| 0.240797| 0.2479635| 0.338113|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  9.780401|  9.015828|  8.911788|  8.940793|  8.909370|  7.232221|
|2  |apply+min       | 10.192905|  9.564120|  9.514133|  9.394944|  9.419327|  9.448755|
|3  |lapply+pmin     | 13.005641| 11.988643| 11.982491| 11.890623| 11.912445| 11.455633|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.018807| 0.0205890| 0.0214818| 0.0213690| 0.0217845| 0.032515|
|4  |lapply+pmin.int | 0.143983| 0.1571315| 0.1626620| 0.1609240| 0.1655770| 0.202731|
|2  |apply+min       | 0.169844| 0.1875375| 0.1932839| 0.1914775| 0.1969150| 0.288371|
|3  |lapply+pmin     | 0.199870| 0.2183220| 0.2233629| 0.2220005| 0.2281520| 0.261275|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  7.655820|  7.631818|  7.572103|  7.530722|  7.600679| 6.234999|
|2  |apply+min       |  9.030893|  9.108626|  8.997588|  8.960527|  9.039225| 8.868861|
|3  |lapply+pmin     | 10.627426| 10.603818| 10.397799| 10.388905| 10.473135| 8.035522|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x100,benchmark.png)
![](figures/rowMins,integer,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins | 17.195| 19.4595| 20.31839| 20.251| 20.8155| 29.515|
|2  |rowMins | 18.807| 20.5890| 21.48175| 21.369| 21.7845| 32.515|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.093748| 1.058044| 1.057257| 1.055207| 1.046552| 1.101643|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x100,benchmark.png)

#### 1000x10 integer matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182506 170.0    4823098 257.6  4823098 257.6
Vcells 5903228  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182500 170.0    4823098 257.6  4823098 257.6
Vcells 5908335  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|   median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |colMins         | 0.014642| 0.0158285| 0.0181232| 0.017454| 0.0189605| 0.036904|
|2  |apply+min       | 0.086391| 0.1007975| 0.1693124| 0.106001| 0.1155700| 6.032381|
|4  |lapply+pmin.int | 0.998797| 1.1177545| 1.1471856| 1.149280| 1.1767265| 1.300061|
|3  |lapply+pmin     | 1.564869| 1.6949975| 1.8518448| 1.734606| 1.7773305| 7.488533|


|   |expr            |        min|         lq|       mean|    median|        uq|       max|
|:--|:---------------|----------:|----------:|----------:|---------:|---------:|---------:|
|1  |colMins         |   1.000000|   1.000000|   1.000000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |   5.900219|   6.368102|   9.342274|  6.073164|  6.095303| 163.46144|
|4  |lapply+pmin.int |  68.214520|  70.616578|  63.299111| 65.846196| 62.061997|  35.22819|
|3  |lapply+pmin     | 106.875359| 107.085163| 102.180616| 99.381603| 93.738588| 202.91928|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.016736| 0.0182200| 0.0199390| 0.0193960| 0.020539| 0.028841|
|2  |apply+min       | 0.087761| 0.0993535| 0.1099688| 0.1058525| 0.115566| 0.211761|
|4  |lapply+pmin.int | 1.005214| 1.0990325| 1.2524708| 1.1257880| 1.175868| 7.139403|
|3  |lapply+pmin     | 1.548227| 1.6604520| 1.7687468| 1.7044860| 1.754034| 7.590639|


|   |expr            |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|   1.00000|
|2  |apply+min       |  5.243846|  5.452991|  5.515265|  5.45744|  5.626661|   7.34236|
|4  |lapply+pmin.int | 60.062978| 60.320115| 62.815187| 58.04228| 57.250523| 247.54353|
|3  |lapply+pmin     | 92.508784| 91.133480| 88.707987| 87.87822| 85.400190| 263.18918|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x10,benchmark.png)
![](figures/rowMins,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean| median|      uq|    max|
|:--|:-------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMins | 14.642| 15.8285| 18.12325| 17.454| 18.9605| 36.904|
|2  |rowMins | 16.736| 18.2200| 19.93898| 19.396| 20.5390| 28.841|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.143013| 1.151088| 1.100188| 1.111264| 1.083252| 0.7815142|
_Figure: Benchmarking of colMins() and rowMins() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182730 170.0    4823098 257.6  4823098 257.6
Vcells 5904130  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182724 170.0    4823098 257.6  4823098 257.6
Vcells 5909237  45.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.037494| 0.0389190| 0.0407632| 0.0402060| 0.0416465| 0.074152|
|4  |lapply+pmin.int | 0.093503| 0.0970375| 0.0999412| 0.0986985| 0.1006175| 0.129694|
|3  |lapply+pmin     | 0.103273| 0.1079210| 0.1118691| 0.1102385| 0.1125570| 0.145254|
|2  |apply+min       | 1.000134| 1.0592925| 1.0766875| 1.0683555| 1.0976930| 1.164231|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.493812|  2.493320|  2.451751|  2.454820|  2.415989|  1.749029|
|3  |lapply+pmin     |  2.754387|  2.772964|  2.744363|  2.741842|  2.702676|  1.958868|
|2  |apply+min       | 26.674508| 27.217876| 26.413211| 26.572042| 26.357389| 15.700601|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMins         | 0.037502| 0.0390210| 0.0408236| 0.0403530| 0.041543| 0.057425|
|4  |lapply+pmin.int | 0.076131| 0.0782535| 0.0816511| 0.0793960| 0.082131| 0.132526|
|3  |lapply+pmin     | 0.085288| 0.0888050| 0.0917106| 0.0908355| 0.092883| 0.120617|
|2  |apply+min       | 1.000430| 1.0610560| 1.0965685| 1.0998450| 1.120925| 1.321633|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  2.030052|  2.005420|  2.000097|  1.967537|  1.977012|  2.307810|
|3  |lapply+pmin     |  2.274225|  2.275826|  2.246510|  2.251022|  2.235828|  2.100427|
|2  |apply+min       | 26.676711| 27.191922| 26.861148| 27.255594| 26.982283| 23.014941|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,10x1000,benchmark.png)
![](figures/rowMins,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean| median|      uq|    max|
|:--|:-------|------:|------:|--------:|------:|-------:|------:|
|1  |colMins | 37.494| 38.919| 40.76322| 40.206| 41.6465| 74.152|
|2  |rowMins | 37.502| 39.021| 40.82359| 40.353| 41.5430| 57.425|


|   |expr    |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMins | 1.000213| 1.002621| 1.001481| 1.003656| 0.9975148| 0.7744228|
_Figure: Benchmarking of colMins() and rowMins() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182956 170.0    4823098 257.6  4823098 257.6
Vcells 5904739  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3182950 170.0    4823098 257.6  4823098 257.6
Vcells 5954846  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         | 0.174531| 0.1814445| 0.1912488| 0.1870365| 0.1906910|  0.304587|
|4  |lapply+pmin.int | 0.813380| 0.8627165| 0.9004545| 0.8748865| 0.9101825|  1.334352|
|3  |lapply+pmin     | 0.878753| 0.9124170| 1.2033468| 0.9358580| 0.9607150| 12.158590|
|2  |apply+min       | 1.694683| 1.7555865| 1.8207898| 1.7898520| 1.8343685|  2.559070|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int | 4.660375| 4.754713| 4.708289| 4.677624| 4.773075|  4.380857|
|3  |lapply+pmin     | 5.034939| 5.028629| 6.292050| 5.003612| 5.038072| 39.918283|
|2  |apply+min       | 9.709926| 9.675612| 9.520531| 9.569533| 9.619586|  8.401770|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         | 0.175814| 0.1881980| 0.1935656| 0.1913890| 0.1968265|  0.244012|
|4  |lapply+pmin.int | 0.545499| 0.5698450| 0.5808826| 0.5787615| 0.5903180|  0.647679|
|3  |lapply+pmin     | 0.606048| 0.6320915| 0.7764688| 0.6485610| 0.6621665| 13.009070|
|2  |apply+min       | 1.714150| 1.7463605| 1.8970610| 1.7785450| 1.8086510| 13.184009|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int | 3.102705| 3.027902| 3.000959| 3.024006| 2.999179|  2.654292|
|3  |lapply+pmin     | 3.447097| 3.358652| 4.011398| 3.388706| 3.364214| 53.313239|
|2  |apply+min       | 9.749792| 9.279379| 9.800608| 9.292828| 9.189062| 54.030166|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,100x1000,benchmark.png)
![](figures/rowMins,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 174.531| 181.4445| 191.2488| 187.0365| 190.6910| 304.587|
|2  |rowMins | 175.814| 188.1980| 193.5656| 191.3890| 196.8265| 244.012|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.007351| 1.037221| 1.012115| 1.023271| 1.032175| 0.8011241|
_Figure: Benchmarking of colMins() and rowMins() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183195 170.1    4823098 257.6  4823098 257.6
Vcells 5905551  45.1   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183183 170.1    4823098 257.6  4823098 257.6
Vcells 5955648  45.5   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         | 0.136837| 0.1438325| 0.1519802| 0.1476900| 0.1548345|  0.293491|
|2  |apply+min       | 0.734447| 0.7704620| 0.8058298| 0.7941085| 0.8230520|  1.123273|
|4  |lapply+pmin.int | 1.732448| 1.8696085| 2.2129753| 1.9071890| 1.9841315| 15.922553|
|3  |lapply+pmin     | 2.347069| 2.4479795| 2.7030973| 2.5247930| 2.6160620| 16.142853|


|   |expr            |       min|        lq|      mean|   median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|--------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|
|2  |apply+min       |  5.367313|  5.356661|  5.302203|  5.37686|  5.315689|  3.827283|
|4  |lapply+pmin.int | 12.660669| 12.998512| 14.560945| 12.91346| 12.814531| 54.252270|
|3  |lapply+pmin     | 17.152298| 17.019655| 17.785852| 17.09522| 16.895860| 55.002889|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         | 0.146478| 0.1596690| 0.1757764| 0.1659375| 0.1743635|  0.323970|
|2  |apply+min       | 0.786820| 0.8190285| 0.8994193| 0.8548110| 0.8883035|  1.733307|
|4  |lapply+pmin.int | 1.550536| 1.6595790| 2.0914663| 1.7118390| 1.8084325| 15.494182|
|3  |lapply+pmin     | 2.104884| 2.2490775| 2.5215810| 2.3241395| 2.4421180| 15.220931|


|   |expr            |       min|       lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|--------:|---------:|---------:|--------:|---------:|
|1  |rowMins         |  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|  1.000000|
|2  |apply+min       |  5.371592|  5.12954|  5.116837|  5.151403|  5.09455|  5.350208|
|4  |lapply+pmin.int | 10.585453| 10.39387| 11.898446| 10.316167| 10.37162| 47.825978|
|3  |lapply+pmin     | 14.369967| 14.08587| 14.345387| 14.006114| 14.00590| 46.982532|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on integer+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,integer,1000x100,benchmark.png)
![](figures/rowMins,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 136.837| 143.8325| 151.9802| 147.6900| 154.8345| 293.491|
|2  |rowMins | 146.478| 159.6690| 175.7764| 165.9375| 174.3635| 323.970|


|   |expr    |      min|       lq|     mean|   median|       uq|     max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.00000|
|2  |rowMins | 1.070456| 1.110104| 1.156575| 1.123553| 1.126128| 1.10385|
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
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183429 170.1    4823098 257.6  4823098 257.6
Vcells 6021496  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183414 170.1    4823098 257.6  4823098 257.6
Vcells 6021688  46.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|       uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |colMins         | 0.001501| 0.0018600| 0.0024212| 0.0023455| 0.002580| 0.015870|
|4  |lapply+pmin.int | 0.013948| 0.0145895| 0.0156806| 0.0150160| 0.015718| 0.066985|
|3  |lapply+pmin     | 0.022463| 0.0233135| 0.0241912| 0.0237930| 0.024745| 0.037261|
|2  |apply+min       | 0.025984| 0.0273470| 0.0293687| 0.0282180| 0.029010| 0.089002|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  9.292472|  7.843817|  6.476488|  6.402046|  6.092248| 4.220857|
|3  |lapply+pmin     | 14.965356| 12.534140|  9.991599| 10.144106|  9.591085| 2.347889|
|2  |apply+min       | 17.311126| 14.702688| 12.130075| 12.030697| 11.244186| 5.608192|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.001467| 0.0018065| 0.0022876| 0.0022780| 0.0024705| 0.012715|
|4  |lapply+pmin.int | 0.012698| 0.0136390| 0.0142669| 0.0139795| 0.0146580| 0.022304|
|3  |lapply+pmin     | 0.021126| 0.0220960| 0.0236066| 0.0226980| 0.0238800| 0.085832|
|2  |apply+min       | 0.024720| 0.0256435| 0.0277015| 0.0263815| 0.0273030| 0.082704|


|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |lapply+pmin.int |  8.65576|  7.549958|  6.236601|  6.136743|  5.933212| 1.754149|
|3  |lapply+pmin     | 14.40082| 12.231387| 10.319346|  9.964004|  9.666059| 6.750452|
|2  |apply+min       | 16.85072| 14.195129| 12.109359| 11.580992| 11.051609| 6.504444|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x10,benchmark.png)
![](figures/rowMins,double,10x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |   min|     lq|    mean| median|     uq|    max|
|:--|:-------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMins | 1.467| 1.8065| 2.28761| 2.2780| 2.4705| 12.715|
|1  |colMins | 1.501| 1.8600| 2.42115| 2.3455| 2.5800| 15.870|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMins | 1.023177| 1.029615| 1.058375| 1.029631| 1.044323| 1.248132|
_Figure: Benchmarking of colMins() and rowMins() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x10,benchmark.png)

#### 100x100 double matrix


```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183645 170.1    4823098 257.6  4823098 257.6
Vcells 6022559  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183639 170.1    4823098 257.6  4823098 257.6
Vcells 6032666  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.015881| 0.0183860| 0.0226427| 0.0200095| 0.0228345| 0.064240|
|4  |lapply+pmin.int | 0.205081| 0.2098850| 0.2317701| 0.2155680| 0.2340490| 0.461590|
|2  |apply+min       | 0.240562| 0.2516865| 0.2922001| 0.2664710| 0.2923965| 0.653433|
|3  |lapply+pmin     | 0.257875| 0.2700645| 0.3203431| 0.2803250| 0.3222845| 0.643579|


|   |expr            |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins         |  1.00000|  1.00000|  1.00000|  1.00000|  1.00000|  1.000000|
|4  |lapply+pmin.int | 12.91361| 11.41548| 10.23599| 10.77328| 10.24980|  7.185398|
|2  |apply+min       | 15.14779| 13.68903| 12.90485| 13.31722| 12.80503| 10.171747|
|3  |lapply+pmin     | 16.23796| 14.68859| 14.14777| 14.00960| 14.11393| 10.018353|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.019896| 0.0211010| 0.0225549| 0.0216255| 0.0224215| 0.039958|
|4  |lapply+pmin.int | 0.151195| 0.1577095| 0.1652309| 0.1596790| 0.1628480| 0.305066|
|2  |apply+min       | 0.183752| 0.1893585| 0.1994859| 0.1920180| 0.1977385| 0.357253|
|3  |lapply+pmin     | 0.210389| 0.2164020| 0.2271277| 0.2191400| 0.2212980| 0.410492|


|   |expr            |       min|        lq|      mean|    median|       uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|--------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|  1.000000|
|4  |lapply+pmin.int |  7.599266|  7.474030|  7.325715|  7.383829| 7.263029|  7.634666|
|2  |apply+min       |  9.235625|  8.973911|  8.844452|  8.879240| 8.819147|  8.940713|
|3  |lapply+pmin     | 10.574437| 10.255533| 10.069983| 10.133407| 9.869902| 10.273087|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x100,benchmark.png)
![](figures/rowMins,double,100x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|      uq|    max|
|:--|:-------|------:|------:|--------:|-------:|-------:|------:|
|1  |colMins | 15.881| 18.386| 22.64266| 20.0095| 22.8345| 64.240|
|2  |rowMins | 19.896| 21.101| 22.55492| 21.6255| 22.4215| 39.958|


|   |expr    |      min|       lq|     mean|   median|        uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|---------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMins | 1.252818| 1.147667| 0.996125| 1.080762| 0.9819133| 0.6220112|
_Figure: Benchmarking of colMins() and rowMins() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x100,benchmark.png)

#### 1000x10 double matrix


```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183870 170.1    4823098 257.6  4823098 257.6
Vcells 6023724  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3183858 170.1    4823098 257.6  4823098 257.6
Vcells 6033821  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.012003| 0.0130765| 0.0170395| 0.0148215| 0.0175315| 0.050429|
|2  |apply+min       | 0.144692| 0.1600540| 0.1884713| 0.1672345| 0.1880425| 0.512728|
|4  |lapply+pmin.int | 1.011989| 1.1290660| 1.2906814| 1.1611005| 1.2093795| 6.701913|
|3  |lapply+pmin     | 1.519678| 1.6668835| 1.9913282| 1.7252105| 1.8286030| 8.169607|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|   1.00000|
|2  |apply+min       |  12.05465|  12.23982|  11.06086|  11.28324|  10.72598|  10.16732|
|4  |lapply+pmin.int |  84.31134|  86.34313|  75.74653|  78.33893|  68.98323| 132.89800|
|3  |lapply+pmin     | 126.60818| 127.47169| 116.86555| 116.39918| 104.30385| 162.00216|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.016685| 0.0184195| 0.0221974| 0.0197915| 0.0213545| 0.064137|
|2  |apply+min       | 0.095710| 0.1043665| 0.1213618| 0.1116220| 0.1217530| 0.307683|
|4  |lapply+pmin.int | 0.977513| 1.0677070| 1.1841219| 1.1019635| 1.1380630| 6.241295|
|3  |lapply+pmin     | 1.486659| 1.6180075| 1.8202931| 1.6648765| 1.7220175| 7.574386|


|   |expr            |      min|        lq|      mean|    median|        uq|        max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMins         |  1.00000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|2  |apply+min       |  5.73629|  5.666088|  5.467389|  5.639896|  5.701515|   4.797278|
|4  |lapply+pmin.int | 58.58633| 57.966123| 53.345070| 55.678625| 53.293826|  97.311926|
|3  |lapply+pmin     | 89.10153| 87.842097| 82.004789| 84.120784| 80.639561| 118.096980|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x10 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x10,benchmark.png)
![](figures/rowMins,double,1000x10,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|      lq|     mean|  median|      uq|    max|
|:--|:-------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMins | 12.003| 13.0765| 17.03948| 14.8215| 17.5315| 50.429|
|2  |rowMins | 16.685| 18.4195| 22.19740| 19.7915| 21.3545| 64.137|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.390069| 1.408596| 1.302704| 1.335324| 1.218065| 1.271828|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x10,benchmark.png)

#### 10x1000 double matrix


```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184088 170.1    4823098 257.6  4823098 257.6
Vcells 6023863  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184082 170.1    4823098 257.6  4823098 257.6
Vcells 6033970  46.1   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMins         | 0.030775| 0.0348870| 0.0392630| 0.0373165| 0.0402970| 0.080295|
|4  |lapply+pmin.int | 0.096182| 0.1020230| 0.1104950| 0.1049865| 0.1124595| 0.207749|
|3  |lapply+pmin     | 0.106990| 0.1111155| 0.1231209| 0.1155350| 0.1237435| 0.225609|
|2  |apply+min       | 0.951733| 1.0117975| 1.1513936| 1.0563040| 1.1523435| 2.283214|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  3.125329|  2.924384|  2.814231|  2.813407|  2.790766|  2.587322|
|3  |lapply+pmin     |  3.476523|  3.185012|  3.135801|  3.096084|  3.070787|  2.809751|
|2  |apply+min       | 30.925524| 29.002136| 29.325179| 28.306620| 28.596260| 28.435320|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|    median|        uq|      max|
|:--|:---------------|--------:|--------:|---------:|---------:|---------:|--------:|
|1  |rowMins         | 0.040731| 0.043071| 0.0444542| 0.0439005| 0.0450640| 0.059084|
|4  |lapply+pmin.int | 0.078898| 0.081634| 0.0851536| 0.0838180| 0.0858255| 0.151393|
|3  |lapply+pmin     | 0.088331| 0.092648| 0.0963399| 0.0950700| 0.0976620| 0.121526|
|2  |apply+min       | 1.036218| 1.086670| 1.1179738| 1.1169765| 1.1397405| 1.253761|


|   |expr            |       min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|4  |lapply+pmin.int |  1.937050|  1.895336|  1.915537|  1.909272|  1.904525|  2.562335|
|3  |lapply+pmin     |  2.168643|  2.151053|  2.167173|  2.165579|  2.167184|  2.056834|
|2  |apply+min       | 25.440524| 25.229737| 25.148901| 25.443366| 25.291596| 21.219975|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+10x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,10x1000,benchmark.png)
![](figures/rowMins,double,10x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |    min|     lq|     mean|  median|     uq|    max|
|:--|:-------|------:|------:|--------:|-------:|------:|------:|
|1  |colMins | 30.775| 34.887| 39.26297| 37.3165| 40.297| 80.295|
|2  |rowMins | 40.731| 43.071| 44.45418| 43.9005| 45.064| 59.084|


|   |expr    |      min|       lq|     mean|   median|       uq|       max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMins | 1.323509| 1.234586| 1.132216| 1.176437| 1.118297| 0.7358366|
_Figure: Benchmarking of colMins() and rowMins() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,10x1000,benchmark.png)

#### 100x1000 double matrix


```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184314 170.1    4823098 257.6  4823098 257.6
Vcells 6025221  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184308 170.1    4823098 257.6  4823098 257.6
Vcells 6125328  46.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|     mean|    median|       uq|       max|
|:--|:---------------|--------:|---------:|--------:|---------:|--------:|---------:|
|1  |colMins         | 0.164946| 0.1794455| 0.185758| 0.1851885| 0.189758|  0.223631|
|4  |lapply+pmin.int | 1.129344| 1.1711830| 1.541059| 1.2148530| 1.260805| 12.093126|
|3  |lapply+pmin     | 1.197720| 1.2526920| 1.404932| 1.2843380| 1.332132| 11.698827|
|2  |apply+min       | 2.359684| 2.4718600| 2.550604| 2.5449875| 2.605586|  2.881200|


|   |expr            |       min|        lq|     mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|--------:|
|1  |colMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|  1.00000|
|4  |lapply+pmin.int |  6.846750|  6.526678|  8.29606|  6.560089|  6.644279| 54.07625|
|3  |lapply+pmin     |  7.261285|  6.980905|  7.56324|  6.935301|  7.020165| 52.31308|
|2  |apply+min       | 14.305797| 13.774990| 13.73079| 13.742686| 13.731097| 12.88372|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMins         | 0.195008| 0.1978480| 0.2028947| 0.1999255| 0.2048955|  0.250862|
|4  |lapply+pmin.int | 0.591302| 0.6065895| 0.8297323| 0.6125555| 0.6307555| 10.994359|
|3  |lapply+pmin     | 0.644018| 0.6703165| 0.7868436| 0.6834500| 0.7066925| 10.034470|
|2  |apply+min       | 1.769911| 1.8125350| 1.9733812| 1.8417410| 1.8966085| 12.113728|


|   |expr            |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMins         | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.00000|
|4  |lapply+pmin.int | 3.032194| 3.065937| 4.089473| 3.063919| 3.078425| 43.82632|
|3  |lapply+pmin     | 3.302521| 3.388038| 3.878089| 3.418523| 3.449039| 39.99996|
|2  |apply+min       | 9.076094| 9.161250| 9.726135| 9.212136| 9.256467| 48.28841|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+100x1000 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,100x1000,benchmark.png)
![](figures/rowMins,double,100x1000,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 164.946| 179.4455| 185.7580| 185.1885| 189.7580| 223.631|
|2  |rowMins | 195.008| 197.8480| 202.8947| 199.9255| 204.8955| 250.862|


|   |expr    |      min|       lq|     mean|   median|       uq|      max|
|:--|:-------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.182254| 1.102552| 1.092253| 1.079578| 1.079773| 1.121768|
_Figure: Benchmarking of colMins() and rowMins() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,100x1000,benchmark.png)

#### 1000x100 double matrix


```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184547 170.1    4823098 257.6  4823098 257.6
Vcells 6025379  46.0   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMins = colMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 2L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(nrow(X)), function(i) X[i, 
+     ])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(nrow(X)), function(i) X[i, ])), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3184541 170.1    4823098 257.6  4823098 257.6
Vcells 6125486  46.8   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMins = rowMins(X, na.rm = FALSE), `apply+min` = apply(X, MARGIN = 1L, 
+     FUN = min, na.rm = FALSE), `lapply+pmin` = do.call(pmin, lapply(seq_len(ncol(X)), function(i) X[, 
+     i])), `lapply+pmin.int` = do.call(pmin.int, lapply(seq_len(ncol(X)), function(i) X[, i])), unit = "ms")
```

_Table: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|        lq|      mean|    median|        uq|       max|
|:--|:---------------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMins         | 0.114459| 0.1205785| 0.1255819| 0.1236025| 0.1290320|  0.155507|
|2  |apply+min       | 0.820185| 0.8457985| 0.9922878| 0.8716160| 0.8976095| 12.641845|
|4  |lapply+pmin.int | 1.901013| 1.9678245| 2.1542951| 2.0143075| 2.0532205| 14.787146|
|3  |lapply+pmin     | 2.477118| 2.5526415| 2.8801728| 2.6133180| 2.6672105| 15.823908|


|   |expr            |       min|        lq|     mean|    median|        uq|       max|
|:--|:---------------|---------:|---------:|--------:|---------:|---------:|---------:|
|1  |colMins         |  1.000000|  1.000000|  1.00000|  1.000000|  1.000000|   1.00000|
|2  |apply+min       |  7.165754|  7.014505|  7.90152|  7.051767|  6.956487|  81.29438|
|4  |lapply+pmin.int | 16.608681| 16.319862| 17.15451| 16.296657| 15.912491|  95.08991|
|3  |lapply+pmin     | 21.641968| 21.169956| 22.93462| 21.142922| 20.670923| 101.75689|
_Table: Benchmarking of rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr            |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |rowMins         | 0.152789| 0.164477| 0.1804926| 0.169949| 0.1761075|  0.335285|
|2  |apply+min       | 0.838612| 0.894164| 1.2667018| 0.927465| 0.9860220| 14.433844|
|4  |lapply+pmin.int | 1.589248| 1.687118| 1.9114922| 1.724960| 1.7905870| 15.760067|
|3  |lapply+pmin     | 2.128719| 2.270347| 2.5370078| 2.324531| 2.3721665| 14.740856|


|   |expr            |       min|        lq|      mean|    median|        uq|      max|
|:--|:---------------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMins         |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.00000|
|2  |apply+min       |  5.488694|  5.436407|  7.018025|  5.457314|  5.598978| 43.04948|
|4  |lapply+pmin.int | 10.401587| 10.257468| 10.590416| 10.149871| 10.167580| 47.00499|
|3  |lapply+pmin     | 13.932410| 13.803432| 14.056017| 13.677815| 13.469991| 43.96515|
_Figure: Benchmarking of colMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on double+1000x100 data  as well as rowMins(), apply+min(), lapply+pmin() and lapply+pmin.int() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMins,double,1000x100,benchmark.png)
![](figures/rowMins,double,1000x100,benchmark.png)
_Table: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr    |     min|       lq|     mean|   median|       uq|     max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMins | 114.459| 120.5785| 125.5819| 123.6025| 129.0320| 155.507|
|2  |rowMins | 152.789| 164.4770| 180.4926| 169.9490| 176.1075| 335.285|


|   |expr    |     min|       lq|     mean|   median|       uq|      max|
|:--|:-------|-------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMins | 1.00000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMins | 1.33488| 1.364066| 1.437251| 1.374964| 1.364836| 2.156077|
_Figure: Benchmarking of colMins() and rowMins() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMins_vs_rowMins,double,1000x100,benchmark.png)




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
[1] grid      stats     graphics  grDevices utils     datasets  methods  
[8] base     

other attached packages:
 [1] genefilter_1.66.0       laeken_0.5.0            ergm_3.10.4            
 [4] network_1.15            cwhmisc_6.6             lattice_0.20-38        
 [7] microbenchmark_1.4-6    matrixStats_0.55.0-9000 ggplot2_3.2.1          
[10] knitr_1.24              R.devices_2.16.0        R.utils_2.9.0          
[13] R.oo_1.22.0             R.methodsS3_1.7.1       history_0.0.0-9002     

loaded via a namespace (and not attached):
 [1] Biobase_2.45.0       bit64_0.9-7          splines_3.6.1       
 [4] assertthat_0.2.1     highr_0.8            stats4_3.6.1        
 [7] blob_1.2.0           robustbase_0.93-5    pillar_1.4.2        
[10] RSQLite_2.1.2        backports_1.1.4      glue_1.3.1          
[13] digest_0.6.20        colorspace_1.4-1     sandwich_2.5-1      
[16] Matrix_1.2-17        XML_3.98-1.20        lpSolve_5.6.13.3    
[19] pkgconfig_2.0.2      purrr_0.3.2          xtable_1.8-4        
[22] mvtnorm_1.0-11       scales_1.0.0         tibble_2.1.3        
[25] annotate_1.62.0      IRanges_2.18.2       TH.data_1.0-10      
[28] withr_2.1.2          BiocGenerics_0.30.0  lazyeval_0.2.2      
[31] mime_0.7             survival_2.44-1.1    magrittr_1.5        
[34] crayon_1.3.4         statnet.common_4.3.0 memoise_1.1.0       
[37] R.cache_0.13.0       MASS_7.3-51.4        R.rsp_0.43.1        
[40] tools_3.6.1          multcomp_1.4-10      S4Vectors_0.22.1    
[43] trust_0.1-7          munsell_0.5.0        AnnotationDbi_1.46.1
[46] compiler_3.6.1       rlang_0.4.0          RCurl_1.95-4.12     
[49] rappdirs_0.3.1       labeling_0.3         bitops_1.0-6        
[52] base64enc_0.1-3      boot_1.3-23          gtable_0.3.0        
[55] codetools_0.2-16     DBI_1.0.0            markdown_1.1        
[58] R6_2.4.0             zoo_1.8-6            dplyr_0.8.3         
[61] bit_1.1-14           zeallot_0.1.0        parallel_3.6.1      
[64] Rcpp_1.0.2           vctrs_0.2.0          DEoptimR_1.0-8      
[67] tidyselect_0.2.5     xfun_0.9             coda_0.19-3         
```
Total processing time was 33.23 secs.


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
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:09:45 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>



