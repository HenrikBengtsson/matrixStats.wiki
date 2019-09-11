




[matrixStats]: Benchmark report

---------------------------------------


# colMeans2() and rowMeans2() benchmarks

This report benchmark the performance of colMeans2() and rowMeans2() against alternative methods.

## Alternative methods

* apply() + mean()
* .colMeans() and .rowMeans()
* colMeans() and rowMeans()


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
Ncells 3168689 169.3    4823098 257.6  4823098 257.6
Vcells 6177949  47.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167213 169.2    4823098 257.6  4823098 257.6
Vcells 6173989  47.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2  | 0.001132| 0.0014645| 0.0018491| 0.0018305| 0.0020065| 0.011805|
|2  |.colMeans  | 0.001706| 0.0019405| 0.0023812| 0.0022220| 0.0025080| 0.015210|
|3  |colMeans   | 0.003029| 0.0034270| 0.0040507| 0.0038810| 0.0044680| 0.013428|
|4  |apply+mean | 0.046667| 0.0477825| 0.0495108| 0.0482920| 0.0488540| 0.150478|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |colMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.colMeans  |  1.507067|  1.325026|  1.287781|  1.213876|  1.249938|  1.288437|
|3  |colMeans   |  2.675795|  2.340048|  2.190668|  2.120186|  2.226763|  1.137484|
|4  |apply+mean | 41.225265| 32.627176| 26.775910| 26.381863| 24.347869| 12.746972|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.001283| 0.0015815| 0.0021298| 0.0021600| 0.0023595| 0.011099|
|2  |.rowMeans  | 0.002736| 0.0030680| 0.0034102| 0.0032635| 0.0034880| 0.010057|
|3  |rowMeans   | 0.004153| 0.0046655| 0.0057604| 0.0053645| 0.0057275| 0.047270|
|4  |apply+mean | 0.051647| 0.0538715| 0.0566787| 0.0547015| 0.0567990| 0.121575|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |.rowMeans  |  2.132502|  1.939930|  1.601213|  1.510880|  1.478279|  0.9061177|
|3  |rowMeans   |  3.236945|  2.950047|  2.704723|  2.483565|  2.427421|  4.2589422|
|4  |apply+mean | 40.254871| 34.063547| 26.612722| 25.324769| 24.072473| 10.9536895|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,10x10,benchmark.png)
![](figures/rowMeans2,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|1  |colMeans2 | 1.132| 1.4645| 1.84908| 1.8305| 2.0065| 11.805|
|2  |rowMeans2 | 1.283| 1.5815| 2.12976| 2.1600| 2.3595| 11.099|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2 | 1.133392| 1.079891| 1.151794| 1.180006| 1.175928| 0.9401948|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3165853 169.1    4823098 257.6  4823098 257.6
Vcells 5790835  44.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3165847 169.1    4823098 257.6  4823098 257.6
Vcells 5795878  44.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.009467| 0.010291| 0.0107718| 0.0106620| 0.0109930| 0.014761|
|1  |colMeans2  | 0.011350| 0.012267| 0.0128208| 0.0125535| 0.0130875| 0.023698|
|3  |colMeans   | 0.010983| 0.011912| 0.0130861| 0.0126585| 0.0134005| 0.057147|
|4  |apply+mean | 0.412881| 0.423174| 0.4374022| 0.4412800| 0.4474910| 0.523712|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |colMeans2  |  1.198901|  1.192012|  1.190216|  1.177406|  1.190530|  1.605447|
|3  |colMeans   |  1.160135|  1.157516|  1.214851|  1.187254|  1.219003|  3.871486|
|4  |apply+mean | 43.612654| 41.120785| 40.606270| 41.388107| 40.706904| 35.479439|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.011449| 0.0131265| 0.0200946| 0.0211345| 0.0248580| 0.036432|
|2  |.rowMeans  | 0.038621| 0.0395840| 0.0562145| 0.0612110| 0.0689580| 0.082480|
|3  |rowMeans   | 0.040367| 0.0422745| 0.0618517| 0.0681710| 0.0749385| 0.099873|
|4  |apply+mean | 0.407949| 0.4296740| 0.7061014| 0.5616515| 0.9668240| 1.104074|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  3.373308|  3.015579|  2.797496|  2.896260|  2.774077|  2.263944|
|3  |rowMeans   |  3.525810|  3.220546|  3.078031|  3.225579|  3.014663|  2.741354|
|4  |apply+mean | 35.631846| 32.733326| 35.138900| 26.575102| 38.893877| 30.305062|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,100x100,benchmark.png)
![](figures/rowMeans2,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 11.350| 12.2670| 12.82076| 12.5535| 13.0875| 23.698|
|2  |rowMeans2 | 11.449| 13.1265| 20.09458| 21.1345| 24.8580| 36.432|


|   |expr      |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMeans2 | 1.008722| 1.070066| 1.567347| 1.683554| 1.89937| 1.537345|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3166618 169.2    4823098 257.6  4823098 257.6
Vcells 5794617  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3166606 169.2    4823098 257.6  4823098 257.6
Vcells 5799650  44.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.009516| 0.0099310| 0.0105465| 0.0101765| 0.010589| 0.035371|
|3  |colMeans   | 0.011034| 0.0115285| 0.0124004| 0.0122785| 0.012712| 0.032041|
|1  |colMeans2  | 0.012461| 0.0128570| 0.0134260| 0.0132260| 0.013514| 0.029265|
|4  |apply+mean | 0.102012| 0.1040710| 0.1065349| 0.1051885| 0.106817| 0.179698|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colMeans   |  1.159521|  1.160860|  1.175780|  1.206554|  1.200491| 0.9058551|
|1  |colMeans2  |  1.309479|  1.294633|  1.273025|  1.299661|  1.276230| 0.8273727|
|4  |apply+mean | 10.720050| 10.479408| 10.101437| 10.336412| 10.087544| 5.0803766|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.012541| 0.0129425| 0.0135326| 0.0133885| 0.0137385| 0.027344|
|4  |apply+mean | 0.100722| 0.1036745| 0.1067870| 0.1052070| 0.1071405| 0.219379|
|2  |.rowMeans  | 0.135627| 0.1359490| 0.1365014| 0.1361765| 0.1364560| 0.154707|
|3  |rowMeans   | 0.137048| 0.1375810| 0.1383222| 0.1381520| 0.1385690| 0.145822|


|   |expr       |       min|        lq|      mean|    median|        uq|      max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.000000|
|4  |apply+mean |  8.031417|  8.010392|  7.891083|  7.858013|  7.798559| 8.022930|
|2  |.rowMeans  | 10.814688| 10.504076| 10.086849| 10.171154|  9.932380| 5.657804|
|3  |rowMeans   | 10.927996| 10.630172| 10.221395| 10.318706| 10.086181| 5.332870|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,1000x10,benchmark.png)
![](figures/rowMeans2,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 12.461| 12.8570| 13.42597| 13.2260| 13.5140| 29.265|
|2  |rowMeans2 | 12.541| 12.9425| 13.53261| 13.3885| 13.7385| 27.344|


|   |expr      |     min|      lq|     mean|   median|       uq|       max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|---------:|
|1  |colMeans2 | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2 | 1.00642| 1.00665| 1.007943| 1.012286| 1.016612| 0.9343584|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3166836 169.2    4823098 257.6  4823098 257.6
Vcells 5795422  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3166830 169.2    4823098 257.6  4823098 257.6
Vcells 5800465  44.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.009761| 0.0109385| 0.0138698| 0.0121205| 0.0162465|  0.031480|
|1  |colMeans2  | 0.011015| 0.0124965| 0.0166360| 0.0138075| 0.0196720|  0.042732|
|3  |colMeans   | 0.010995| 0.0128335| 0.0166150| 0.0146480| 0.0190640|  0.038365|
|4  |apply+mean | 3.418159| 3.8029450| 4.0991943| 3.9087620| 4.1105165| 10.519819|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|1  |colMeans2  |   1.128470|   1.142433|   1.199437|   1.139186|   1.210845|   1.357433|
|3  |colMeans   |   1.126421|   1.173241|   1.197923|   1.208531|   1.173422|   1.218710|
|4  |apply+mean | 350.185329| 347.666042| 295.548191| 322.491811| 253.009356| 334.174682|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.011357| 0.0126835| 0.0147260| 0.0138145| 0.0152745| 0.030255|
|2  |.rowMeans  | 0.031357| 0.0346210| 0.0359929| 0.0350610| 0.0361440| 0.051595|
|3  |rowMeans   | 0.033156| 0.0365640| 0.0391939| 0.0380635| 0.0401125| 0.067804|
|4  |apply+mean | 3.364520| 3.7077005| 3.9566192| 3.8193610| 3.9465265| 9.198093|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowMeans2  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |.rowMeans  |   2.761028|   2.729609|   2.444182|   2.537986|   2.366297|   1.705338|
|3  |rowMeans   |   2.919433|   2.882801|   2.661551|   2.755330|   2.626109|   2.241084|
|4  |apply+mean | 296.250770| 292.324713| 268.683459| 276.474791| 258.373531| 304.018939|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,10x1000,benchmark.png)
![](figures/rowMeans2,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 11.015| 12.4965| 16.63595| 13.8075| 19.6720| 42.732|
|2  |rowMeans2 | 11.357| 12.6835| 14.72595| 13.8145| 15.2745| 30.255|


|   |expr      |      min|       lq|      mean|   median|        uq|       max|
|:--|:---------|--------:|--------:|---------:|--------:|---------:|---------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.0000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMeans2 | 1.031049| 1.014964| 0.8851884| 1.000507| 0.7764589| 0.7080174|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167062 169.2    4823098 257.6  4823098 257.6
Vcells 5796014  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167056 169.2    4823098 257.6  4823098 257.6
Vcells 5846057  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.075292| 0.0829935| 0.0844597| 0.0844620| 0.0864430|  0.097406|
|3  |colMeans   | 0.077385| 0.0863160| 0.0887142| 0.0877255| 0.0902055|  0.130840|
|1  |colMeans2  | 0.099923| 0.1113440| 0.1135785| 0.1122805| 0.1157850|  0.137357|
|4  |apply+mean | 4.015082| 4.3818130| 4.6683009| 4.4490690| 4.5567830| 14.279682|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colMeans   |  1.027798|  1.040033|  1.050373|  1.038639|  1.043526|   1.343244|
|1  |colMeans2  |  1.327140|  1.341599|  1.344765|  1.329361|  1.339438|   1.410149|
|4  |apply+mean | 53.326808| 52.797062| 55.272525| 52.675393| 52.714309| 146.599614|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  | 0.106606| 0.115588| 0.1240814| 0.1188400| 0.1223465|  0.257171|
|2  |.rowMeans  | 0.273230| 0.299472| 0.3077201| 0.3050665| 0.3104740|  0.478810|
|3  |rowMeans   | 0.274923| 0.298383| 0.3038394| 0.3064100| 0.3096715|  0.355916|
|4  |apply+mean | 4.014470| 4.397865| 4.7099669| 4.4945400| 4.5924055| 14.313382|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.562989|  2.590857|  2.479985|  2.567035|  2.537662|  1.861835|
|3  |rowMeans   |  2.578870|  2.581436|  2.448710|  2.578341|  2.531102|  1.383966|
|4  |apply+mean | 37.657074| 38.047764| 37.958683| 37.820094| 37.536060| 55.657061|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,100x1000,benchmark.png)
![](figures/rowMeans2,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|      lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|-------:|
|1  |colMeans2 |  99.923| 111.344| 113.5785| 112.2805| 115.7850| 137.357|
|2  |rowMeans2 | 106.606| 115.588| 124.0814| 118.8400| 122.3465| 257.171|


|   |expr      |      min|       lq|     mean|   median|      uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|-------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.00000| 1.000000|
|2  |rowMeans2 | 1.066882| 1.038116| 1.092473| 1.058421| 1.05667| 1.872282|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167295 169.2    4823098 257.6  4823098 257.6
Vcells 5796802  44.3   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167289 169.2    4823098 257.6  4823098 257.6
Vcells 5846845  44.7   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.081888| 0.0890805| 0.0943813| 0.0916920| 0.0923860|  0.286201|
|3  |colMeans   | 0.081536| 0.0918945| 0.0950212| 0.0941375| 0.0957710|  0.130659|
|1  |colMeans2  | 0.105373| 0.1175895| 0.1207242| 0.1208675| 0.1217555|  0.156942|
|4  |apply+mean | 0.892131| 0.9614690| 1.1160450| 0.9872855| 0.9996455| 11.744835|


|   |expr       |        min|        lq|      mean|    median|       uq|        max|
|:--|:----------|----------:|---------:|---------:|---------:|--------:|----------:|
|2  |.colMeans  |  1.0000000|  1.000000|  1.000000|  1.000000|  1.00000|  1.0000000|
|3  |colMeans   |  0.9957014|  1.031589|  1.006780|  1.026671|  1.03664|  0.4565288|
|1  |colMeans2  |  1.2867942|  1.320036|  1.279111|  1.318190|  1.31790|  0.5483629|
|4  |apply+mean | 10.8945267| 10.793260| 11.824855| 10.767412| 10.82031| 41.0370159|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.110678| 0.1215305| 0.1235537| 0.1241350| 0.1261330| 0.137256|
|2  |.rowMeans  | 0.372382| 0.4039725| 0.4093720| 0.4150450| 0.4157980| 0.456882|
|3  |rowMeans   | 0.373851| 0.4064770| 0.4140633| 0.4177085| 0.4189835| 0.478673|
|4  |apply+mean | 0.916063| 0.9625775| 1.0526701| 0.9761510| 0.9827970| 8.525563|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowMeans  | 3.364553| 3.324042| 3.313311| 3.343497| 3.296505|  3.328685|
|3  |rowMeans   | 3.377826| 3.344650| 3.351281| 3.364953| 3.321760|  3.487447|
|4  |apply+mean | 8.276830| 7.920460| 8.519937| 7.863624| 7.791752| 62.114319|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,1000x100,benchmark.png)
![](figures/rowMeans2,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMeans2 | 105.373| 117.5895| 120.7242| 120.8675| 121.7555| 156.942|
|2  |rowMeans2 | 110.678| 121.5305| 123.5537| 124.1350| 126.1330| 137.256|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|2  |rowMeans2 | 1.050345| 1.033515| 1.023438| 1.027034| 1.035953| 0.8745651|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,1000x100,benchmark.png)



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
Ncells 3167535 169.2    4823098 257.6  4823098 257.6
Vcells 5912732  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167520 169.2    4823098 257.6  4823098 257.6
Vcells 5912860  45.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2  | 0.001153| 0.0014830| 0.0019496| 0.0019520| 0.0021335| 0.012963|
|2  |.colMeans  | 0.001725| 0.0019325| 0.0023984| 0.0022085| 0.0026670| 0.012817|
|3  |colMeans   | 0.003100| 0.0034905| 0.0041868| 0.0041360| 0.0046635| 0.010817|
|4  |apply+mean | 0.047833| 0.0488215| 0.0507930| 0.0493035| 0.0497500| 0.150021|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |.colMeans  |  1.496097|  1.303102|  1.230199|  1.131404|  1.250059|  0.9887372|
|3  |colMeans   |  2.688638|  2.353675|  2.147556|  2.118853|  2.185845|  0.8344519|
|4  |apply+mean | 41.485689| 32.920769| 26.053458| 25.257941| 23.318491| 11.5730155|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.rowMeans  | 0.001309| 0.0015445| 0.0017637| 0.0016525| 0.0019005| 0.006633|
|1  |rowMeans2  | 0.001142| 0.0013490| 0.0018184| 0.0017990| 0.0020365| 0.012050|
|3  |rowMeans   | 0.002478| 0.0028385| 0.0037151| 0.0033840| 0.0037000| 0.042403|
|4  |apply+mean | 0.046594| 0.0479150| 0.0492205| 0.0483195| 0.0489495| 0.118840|


|   |expr       |        min|         lq|      mean|    median|        uq|       max|
|:--|:----------|----------:|----------:|---------:|---------:|---------:|---------:|
|2  |.rowMeans  |  1.0000000|  1.0000000|  1.000000|  1.000000|  1.000000|  1.000000|
|1  |rowMeans2  |  0.8724217|  0.8734218|  1.031020|  1.088654|  1.071560|  1.816674|
|3  |rowMeans   |  1.8930481|  1.8378116|  2.106389|  2.047806|  1.946856|  6.392733|
|4  |apply+mean | 35.5951108| 31.0229848| 27.907196| 29.240242| 25.756117| 17.916478|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,10x10,benchmark.png)
![](figures/rowMeans2,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|     uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|------:|------:|
|2  |rowMeans2 | 1.142| 1.349| 1.81843|  1.799| 2.0365| 12.050|
|1  |colMeans2 | 1.153| 1.483| 1.94957|  1.952| 2.1335| 12.963|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans2 | 1.009632| 1.099333| 1.072117| 1.085047| 1.047631| 1.075768|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167751 169.2    4823098 257.6  4823098 257.6
Vcells 5913763  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167745 169.2    4823098 257.6  4823098 257.6
Vcells 5923806  45.2   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.008435| 0.009154| 0.0096410| 0.0095590| 0.0099435| 0.014875|
|3  |colMeans   | 0.010076| 0.011161| 0.0123861| 0.0117925| 0.0126140| 0.057521|
|1  |colMeans2  | 0.011382| 0.012269| 0.0129645| 0.0127575| 0.0133645| 0.022689|
|4  |apply+mean | 0.463378| 0.481487| 0.4940548| 0.4952265| 0.5035600| 0.574787|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colMeans   |  1.194546|  1.219248|  1.284728|  1.233654|  1.268567|  3.866958|
|1  |colMeans2  |  1.349378|  1.340288|  1.344719|  1.334606|  1.344044|  1.525311|
|4  |apply+mean | 54.935151| 52.598536| 51.244919| 51.807354| 50.642128| 38.641143|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.011493| 0.0124095| 0.0129944| 0.0127765| 0.0133630| 0.023102|
|2  |.rowMeans  | 0.020045| 0.0206925| 0.0214885| 0.0212040| 0.0216955| 0.034985|
|3  |rowMeans   | 0.021466| 0.0224115| 0.0232407| 0.0232100| 0.0239180| 0.029084|
|4  |apply+mean | 0.424491| 0.4342300| 0.4480532| 0.4478495| 0.4580210| 0.540025|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  1.744105|  1.667472|  1.653679|  1.659609|  1.623550|  1.514371|
|3  |rowMeans   |  1.867746|  1.805995|  1.788522|  1.816616|  1.789867|  1.258939|
|4  |apply+mean | 36.934743| 34.991740| 34.480536| 35.052597| 34.275312| 23.375682|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,100x100,benchmark.png)
![](figures/rowMeans2,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 11.382| 12.2690| 12.96450| 12.7575| 13.3645| 22.689|
|2  |rowMeans2 | 11.493| 12.4095| 12.99438| 12.7765| 13.3630| 23.102|


|   |expr      |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|2  |rowMeans2 | 1.009752| 1.011452| 1.002305| 1.001489| 0.9998878| 1.018203|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167970 169.2    4823098 257.6  4823098 257.6
Vcells 5914881  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3167964 169.2    4823098 257.6  4823098 257.6
Vcells 5924924  45.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.009432| 0.0099360| 0.0104450| 0.0102040| 0.0106085| 0.024004|
|3  |colMeans   | 0.010999| 0.0115915| 0.0123054| 0.0123700| 0.0127100| 0.023933|
|1  |colMeans2  | 0.012453| 0.0130045| 0.0134735| 0.0133060| 0.0136255| 0.024346|
|4  |apply+mean | 0.153896| 0.1569410| 0.1601496| 0.1585065| 0.1599435| 0.240734|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |colMeans   |  1.166137|  1.166616|  1.178112|  1.212270|  1.198096|  0.9970422|
|1  |colMeans2  |  1.320293|  1.308826|  1.289942|  1.303998|  1.284395|  1.0142476|
|4  |apply+mean | 16.316370| 15.795189| 15.332644| 15.533761| 15.076920| 10.0289118|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.014071| 0.0151295| 0.0186224| 0.0163295| 0.0200940| 0.039960|
|2  |.rowMeans  | 0.021520| 0.0235790| 0.0263707| 0.0242115| 0.0256745| 0.052845|
|3  |rowMeans   | 0.024548| 0.0258995| 0.0296834| 0.0267300| 0.0291550| 0.050710|
|4  |apply+mean | 0.124439| 0.1300945| 0.1537258| 0.1352475| 0.1490675| 0.316039|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |.rowMeans  | 1.529387| 1.558479| 1.416076| 1.482685| 1.277720| 1.322447|
|3  |rowMeans   | 1.744581| 1.711854| 1.593964| 1.636915| 1.450931| 1.269019|
|4  |apply+mean | 8.843650| 8.598731| 8.254892| 8.282403| 7.418508| 7.908884|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,1000x10,benchmark.png)
![](figures/rowMeans2,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 12.453| 13.0045| 13.47346| 13.3060| 13.6255| 24.346|
|2  |rowMeans2 | 14.071| 15.1295| 18.62239| 16.3295| 20.0940| 39.960|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.129928| 1.163405| 1.382154| 1.227228| 1.474735| 1.641337|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168194 169.2    4823098 257.6  4823098 257.6
Vcells 5915030  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168188 169.2    4823098 257.6  4823098 257.6
Vcells 5925073  45.3   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|--------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.010204| 0.011868| 0.0155430| 0.0130545| 0.0157330|  0.068628|
|1  |colMeans2  | 0.014147| 0.015552| 0.0197676| 0.0165450| 0.0236735|  0.044632|
|3  |colMeans   | 0.012161| 0.014183| 0.0199602| 0.0165595| 0.0213180|  0.061141|
|4  |apply+mean | 3.731905| 4.188309| 4.6187937| 4.3489215| 4.6911595| 10.793862|


|   |expr       |        min|         lq|       mean|     median|         uq|         max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|-----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|
|1  |colMeans2  |   1.386417|   1.310415|   1.271802|   1.267379|   1.504703|   0.6503468|
|3  |colMeans   |   1.191787|   1.195062|   1.284195|   1.268490|   1.354986|   0.8909046|
|4  |apply+mean | 365.729616| 352.907735| 297.162878| 333.135815| 298.173235| 157.2807309|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  | 0.015159| 0.0160725| 0.0209618| 0.0179285| 0.0232530|  0.069023|
|2  |.rowMeans  | 0.023580| 0.0252925| 0.0272730| 0.0263480| 0.0280815|  0.040913|
|3  |rowMeans   | 0.025428| 0.0271085| 0.0308392| 0.0288800| 0.0321945|  0.047351|
|4  |apply+mean | 3.922120| 4.1998655| 4.6274294| 4.3523585| 4.5996430| 10.075048|


|   |expr       |        min|         lq|       mean|     median|         uq|         max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|-----------:|
|1  |rowMeans2  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|
|2  |.rowMeans  |   1.555512|   1.573651|   1.301079|   1.469615|   1.207651|   0.5927444|
|3  |rowMeans   |   1.677419|   1.686639|   1.471208|   1.610843|   1.384531|   0.6860177|
|4  |apply+mean | 258.732106| 261.307544| 220.755136| 242.761999| 197.808584| 145.9665329|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,10x1000,benchmark.png)
![](figures/rowMeans2,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 14.147| 15.5520| 19.76758| 16.5450| 23.6735| 44.632|
|2  |rowMeans2 | 15.159| 16.0725| 20.96182| 17.9285| 23.2530| 69.023|


|   |expr      |      min|       lq|     mean|  median|        uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|---------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.00000| 1.0000000| 1.000000|
|2  |rowMeans2 | 1.071535| 1.033468| 1.060414| 1.08362| 0.9822375| 1.546491|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168420 169.3    4823098 257.6  4823098 257.6
Vcells 5916350  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168414 169.3    4823098 257.6  4823098 257.6
Vcells 6016393  46.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.064652| 0.0703315| 0.0777354| 0.0724905| 0.0814465|  0.165841|
|3  |colMeans   | 0.066698| 0.0730705| 0.0825580| 0.0786980| 0.0870040|  0.159296|
|1  |colMeans2  | 0.101052| 0.1099820| 0.1165526| 0.1154720| 0.1211960|  0.147177|
|4  |apply+mean | 4.521787| 4.9279135| 5.4378063| 5.0687610| 5.3468420| 16.459136|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |colMeans   |  1.031646|  1.038944|  1.062038|  1.085632|  1.068235|  0.9605345|
|1  |colMeans2  |  1.563014|  1.563766|  1.499350|  1.592926|  1.488044|  0.8874585|
|4  |apply+mean | 69.940404| 70.066947| 69.952749| 69.923107| 65.648518| 99.2464831|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  | 0.106013| 0.1175015| 0.1622407| 0.1356910| 0.1845665|  0.359944|
|2  |.rowMeans  | 0.181672| 0.1968820| 0.2200335| 0.2037780| 0.2321590|  0.344527|
|3  |rowMeans   | 0.183325| 0.1988425| 0.2266429| 0.2078605| 0.2308000|  0.432847|
|4  |apply+mean | 4.142270| 4.5398135| 5.5515548| 4.7676250| 5.5601915| 20.835394|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |.rowMeans  |  1.713677|  1.675570|  1.356216|  1.501780|  1.257861|  0.9571683|
|3  |rowMeans   |  1.729269|  1.692255|  1.396955|  1.531867|  1.250498|  1.2025398|
|4  |apply+mean | 39.073227| 38.636217| 34.218012| 35.135897| 30.125681| 57.8850988|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,100x1000,benchmark.png)
![](figures/rowMeans2,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|--------:|-------:|
|1  |colMeans2 | 101.052| 109.9820| 116.5526| 115.472| 121.1960| 147.177|
|2  |rowMeans2 | 106.013| 117.5015| 162.2407| 135.691| 184.5665| 359.944|


|   |expr      |      min|      lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.049093| 1.06837| 1.391996| 1.175099| 1.522876| 2.445654|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168653 169.3    4823098 257.6  4823098 257.6
Vcells 5916508  45.2   18742341 143.0 61159414 466.7
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used  (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 3168647 169.3    4823098 257.6  4823098 257.6
Vcells 6016551  46.0   18742341 143.0 61159414 466.7
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.077467| 0.0797250| 0.0832020| 0.0819075| 0.0844015| 0.104118|
|3  |colMeans   | 0.079356| 0.0822460| 0.0858866| 0.0845795| 0.0868445| 0.119839|
|1  |colMeans2  | 0.105131| 0.1080885| 0.1115196| 0.1111045| 0.1139470| 0.135807|
|4  |apply+mean | 0.960144| 0.9949900| 1.0966090| 1.0252095| 1.0482455| 7.051390|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colMeans   |  1.024385|  1.031621|  1.032266|  1.032622|  1.028945|  1.150992|
|1  |colMeans2  |  1.357107|  1.355767|  1.340347|  1.356463|  1.350059|  1.304357|
|4  |apply+mean | 12.394232| 12.480276| 13.180076| 12.516674| 12.419750| 67.724985|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.108071| 0.1114265| 0.1188933| 0.1175865| 0.1205275| 0.186967|
|2  |.rowMeans  | 0.169874| 0.1984915| 0.2066246| 0.2040360| 0.2048115| 0.627393|
|3  |rowMeans   | 0.189607| 0.1962760| 0.2073032| 0.2061330| 0.2101500| 0.287222|
|4  |apply+mean | 0.989366| 1.0699400| 1.2110913| 1.0898585| 1.1364545| 7.357222|


|   |expr       |      min|       lq|      mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|---------:|--------:|--------:|---------:|
|1  |rowMeans2  | 1.000000| 1.000000|  1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowMeans  | 1.571874| 1.781367|  1.737899| 1.735199| 1.699293|  3.355635|
|3  |rowMeans   | 1.754467| 1.761484|  1.743607| 1.753033| 1.743586|  1.536218|
|4  |apply+mean | 9.154778| 9.602204| 10.186369| 9.268568| 9.429006| 39.350377|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,1000x100,benchmark.png)
![](figures/rowMeans2,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|       uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|--------:|-------:|
|1  |colMeans2 | 105.131| 108.0885| 111.5196| 111.1045| 113.9470| 135.807|
|2  |rowMeans2 | 108.071| 111.4265| 118.8933| 117.5865| 120.5275| 186.967|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.027965| 1.030882| 1.066121| 1.058342| 1.057751| 1.376711|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,1000x100,benchmark.png)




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
Total processing time was 31.69 secs.


### Reproducibility
To reproduce this report, do:
```r
html <- matrixStats:::benchmark('colMeans2')
```

[RSP]: http://cran.r-project.org/package=R.rsp
[matrixStats]: http://cran.r-project.org/package=matrixStats

[StackOverflow:colMins?]: http://stackoverflow.com/questions/13676878 "Stack Overflow: fastest way to get Min from every column in a matrix?"
[StackOverflow:colSds?]: http://stackoverflow.com/questions/17549762 "Stack Overflow: Is there such 'colsd' in R?"
[StackOverflow:rowProds?]: http://stackoverflow.com/questions/20198801/ "Stack Overflow: Row product of matrix and column sum of matrix"

---------------------------------------
Copyright Henrik Bengtsson. Last updated on 2019-09-10 15:07:21 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>

