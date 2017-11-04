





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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591300 85.0    2637877 140.9  2637877 140.9
Vcells 3048005 23.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1590933 85.0    2637877 140.9  2637877 140.9
Vcells 3047807 23.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2  | 0.001457| 0.0017865| 0.0030915| 0.0022545| 0.0024475| 0.092995|
|2  |.colMeans  | 0.002061| 0.0023180| 0.0028044| 0.0025550| 0.0030445| 0.011419|
|3  |colMeans   | 0.003922| 0.0043970| 0.0054151| 0.0048195| 0.0054840| 0.050891|
|4  |apply+mean | 0.054327| 0.0567645| 0.0595947| 0.0577970| 0.0601155| 0.120032|


|   |expr       |       min|        lq|       mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|----------:|---------:|---------:|---------:|
|1  |colMeans2  |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000| 1.0000000|
|2  |.colMeans  |  1.414550|  1.297509|  0.9071419|  1.133289|  1.243922| 0.1227915|
|3  |colMeans   |  2.691832|  2.461237|  1.7516117|  2.137725|  2.240654| 0.5472445|
|4  |apply+mean | 37.286891| 31.774139| 19.2770024| 25.636283| 24.562002| 1.2907361|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.001344| 0.0015910| 0.0029296| 0.0019445| 0.0024150| 0.091814|
|2  |.rowMeans  | 0.001948| 0.0021240| 0.0024169| 0.0023470| 0.0025365| 0.006872|
|3  |rowMeans   | 0.003713| 0.0041470| 0.0046408| 0.0046070| 0.0049380| 0.013549|
|4  |apply+mean | 0.054028| 0.0557105| 0.0582032| 0.0569935| 0.0580260| 0.114336|


|   |expr       |       min|        lq|       mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|----------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.0000000|  1.000000|  1.000000| 1.0000000|
|2  |.rowMeans  |  1.449405|  1.335009|  0.8249852|  1.206994|  1.050311| 0.0748470|
|3  |rowMeans   |  2.762649|  2.606537|  1.5841076|  2.369247|  2.044720| 0.1475701|
|4  |apply+mean | 40.199405| 35.016028| 19.8674110| 29.310105| 24.027329| 1.2453003|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,10x10,benchmark.png)
![](figures/rowMeans2,integer,10x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|    mean| median|     uq|    max|
|:--|:---------|-----:|------:|-------:|------:|------:|------:|
|2  |rowMeans2 | 1.344| 1.5910| 2.92958| 1.9445| 2.4150| 91.814|
|1  |colMeans2 | 1.457| 1.7865| 3.09149| 2.2545| 2.4475| 92.995|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|2  |rowMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|1  |colMeans2 | 1.084077| 1.122879| 1.055267| 1.159424| 1.013458| 1.012863|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,10x10,benchmark.png)

#### 100x100 integer matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1589520 84.9    2637877 140.9  2637877 140.9
Vcells 2664682 20.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1589514 84.9    2637877 140.9  2637877 140.9
Vcells 2669725 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.012000| 0.0128225| 0.0136724| 0.0133315| 0.0139320| 0.027103|
|3  |colMeans   | 0.013584| 0.0151990| 0.0161715| 0.0157705| 0.0166885| 0.030468|
|1  |colMeans2  | 0.014348| 0.0155530| 0.0163228| 0.0160940| 0.0167645| 0.025509|
|4  |apply+mean | 0.468764| 0.4981370| 0.5133800| 0.5109105| 0.5217660| 0.646166|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|3  |colMeans   |  1.132000|  1.185338|  1.182790|  1.182950|  1.197854|  1.1241560|
|1  |colMeans2  |  1.195667|  1.212946|  1.193856|  1.207216|  1.203309|  0.9411873|
|4  |apply+mean | 39.063667| 38.848664| 37.548776| 38.323557| 37.450904| 23.8411246|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.012983| 0.0153155| 0.0162073| 0.0159160| 0.0167015| 0.028084|
|2  |.rowMeans  | 0.027271| 0.0308485| 0.0319676| 0.0319205| 0.0330775| 0.043481|
|3  |rowMeans   | 0.029622| 0.0330450| 0.0344423| 0.0343845| 0.0354065| 0.046924|
|4  |apply+mean | 0.420186| 0.4706830| 0.4958800| 0.5003720| 0.5185175| 0.652820|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.100516|  2.014201|  1.972420|  2.005560|  1.980511|  1.548248|
|3  |rowMeans   |  2.281599|  2.157618|  2.125116|  2.160373|  2.119959|  1.670845|
|4  |apply+mean | 32.364323| 30.732461| 30.596147| 31.438301| 31.046163| 23.245264|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,100x100,benchmark.png)
![](figures/rowMeans2,integer,100x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|2  |rowMeans2 | 12.983| 15.3155| 16.20727| 15.916| 16.7015| 28.084|
|1  |colMeans2 | 14.348| 15.5530| 16.32282| 16.094| 16.7645| 25.509|


|   |expr      |      min|       lq|    mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|---------:|
|2  |rowMeans2 | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.0000000|
|1  |colMeans2 | 1.105138| 1.015507| 1.00713| 1.011184| 1.003772| 0.9083108|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,100x100,benchmark.png)

#### 1000x10 integer matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1590912 85.0    2637877 140.9  2637877 140.9
Vcells 2668818 20.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1590906 85.0    2637877 140.9  2637877 140.9
Vcells 2673861 20.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|2  |.colMeans  | 0.012793| 0.0133515| 0.0140154| 0.013753| 0.0141740| 0.026146|
|3  |colMeans   | 0.014766| 0.0154970| 0.0162719| 0.016064| 0.0167875| 0.025406|
|1  |colMeans2  | 0.016426| 0.0173415| 0.0178601| 0.017797| 0.0181940| 0.026699|
|4  |apply+mean | 0.142634| 0.1490220| 0.1548819| 0.153924| 0.1573100| 0.243761|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colMeans   |  1.154225|  1.160694|  1.160996|  1.168036|  1.184387| 0.9716974|
|1  |colMeans2  |  1.283983|  1.298843|  1.274319|  1.294045|  1.283618| 1.0211505|
|4  |apply+mean | 11.149379| 11.161442| 11.050805| 11.192031| 11.098490| 9.3230705|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMeans2  | 0.016441| 0.0174960| 0.0205642| 0.018214| 0.0227095| 0.040937|
|2  |.rowMeans  | 0.031459| 0.0318385| 0.0353440| 0.032805| 0.0363190| 0.054049|
|3  |rowMeans   | 0.033314| 0.0346200| 0.0396843| 0.035876| 0.0436060| 0.074941|
|4  |apply+mean | 0.145909| 0.1521560| 0.1966641| 0.162589| 0.2362850| 0.393226|


|   |expr       |      min|       lq|     mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|---------:|--------:|
|1  |rowMeans2  | 1.000000| 1.000000| 1.000000| 1.000000|  1.000000| 1.000000|
|2  |.rowMeans  | 1.913448| 1.819759| 1.718717| 1.801087|  1.599287| 1.320297|
|3  |rowMeans   | 2.026276| 1.978738| 1.929779| 1.969694|  1.920166| 1.830642|
|4  |apply+mean | 8.874704| 8.696616| 9.563433| 8.926595| 10.404677| 9.605638|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,1000x10,benchmark.png)
![](figures/rowMeans2,integer,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMeans2 | 16.426| 17.3415| 17.86014| 17.797| 18.1940| 26.699|
|2  |rowMeans2 | 16.441| 17.4960| 20.56417| 18.214| 22.7095| 40.937|


|   |expr      |      min|       lq|   mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.0000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.000913| 1.008909| 1.1514| 1.023431| 1.248186| 1.533278|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,1000x10,benchmark.png)

#### 10x1000 integer matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591026 85.0    2637877 140.9  2637877 140.9
Vcells 2669561 20.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591020 85.0    2637877 140.9  2637877 140.9
Vcells 2674604 20.5    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|--------:|--------:|
|2  |.colMeans  | 0.009921| 0.0111495| 0.0125825| 0.011900| 0.013415| 0.029442|
|3  |colMeans   | 0.012078| 0.0132935| 0.0162094| 0.014428| 0.016854| 0.044809|
|1  |colMeans2  | 0.012772| 0.0139045| 0.0159437| 0.014963| 0.017087| 0.027039|
|4  |apply+mean | 3.420666| 3.6765030| 3.9491160| 3.870856| 4.021439| 6.114323|


|   |expr       |        min|         lq|       mean|     median|         uq|         max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|-----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.0000000|
|3  |colMeans   |   1.217418|   1.192296|   1.288253|   1.212437|   1.256355|   1.5219414|
|1  |colMeans2  |   1.287370|   1.247096|   1.267136|   1.257395|   1.273723|   0.9183819|
|4  |apply+mean | 344.790444| 329.745998| 313.857822| 325.282059| 299.771785| 207.6734936|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.012801| 0.0144055| 0.0170547| 0.0155880| 0.0185445| 0.028580|
|2  |.rowMeans  | 0.029060| 0.0321570| 0.0337664| 0.0335695| 0.0350185| 0.039866|
|3  |rowMeans   | 0.031050| 0.0346180| 0.0374324| 0.0362470| 0.0390190| 0.057603|
|4  |apply+mean | 3.388870| 3.7233990| 3.9604510| 3.9039600| 4.0471340| 5.991950|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowMeans2  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |.rowMeans  |   2.270135|   2.232272|   1.979888|   2.153548|   1.888350|   1.394891|
|3  |rowMeans   |   2.425592|   2.403110|   2.194844|   2.325314|   2.104074|   2.015500|
|4  |apply+mean | 264.734786| 258.470654| 232.220364| 250.446497| 218.239047| 209.655353|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+10x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,10x1000,benchmark.png)
![](figures/rowMeans2,integer,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean| median|      uq|    max|
|:--|:---------|------:|-------:|--------:|------:|-------:|------:|
|1  |colMeans2 | 12.772| 13.9045| 15.94374| 14.963| 17.0870| 27.039|
|2  |rowMeans2 | 12.801| 14.4055| 17.05471| 15.588| 18.5445| 28.580|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.002271| 1.036031| 1.069681| 1.04177| 1.085299| 1.056992|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,10x1000,benchmark.png)

#### 100x1000 integer matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591132 85.0    2637877 140.9  2637877 140.9
Vcells 2670063 20.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591126 85.0    2637877 140.9  2637877 140.9
Vcells 2720106 20.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|        max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|----------:|
|2  |.colMeans  | 0.085132| 0.091998| 0.0996970| 0.099381| 0.1037015|   0.142186|
|3  |colMeans   | 0.087524| 0.096073| 0.1048511| 0.102791| 0.1096730|   0.170615|
|1  |colMeans2  | 0.114169| 0.121493| 0.1320212| 0.128527| 0.1388610|   0.195417|
|4  |apply+mean | 4.240209| 4.495953| 6.2752777| 4.682155| 4.8972025| 137.570719|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|   1.000000|
|3  |colMeans   |  1.028098|  1.044294|  1.051698|  1.034312|  1.057584|   1.199942|
|1  |colMeans2  |  1.341082|  1.320605|  1.324225|  1.293275|  1.339045|   1.374376|
|4  |apply+mean | 49.807464| 48.870122| 62.943514| 47.113181| 47.224028| 967.540538|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  | 0.120432| 0.1300905| 0.1478330| 0.1449000| 0.1538060|  0.288528|
|2  |.rowMeans  | 0.241333| 0.2510960| 0.2695736| 0.2599635| 0.2915040|  0.324511|
|3  |rowMeans   | 0.243517| 0.2585225| 0.2755056| 0.2672225| 0.2940095|  0.398606|
|4  |apply+mean | 4.195613| 4.4587045| 4.9956600| 4.6708025| 4.9018460| 11.027145|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.003894|  1.930164|  1.823500|  1.794089|  1.895271|  1.124712|
|3  |rowMeans   |  2.022029|  1.987251|  1.863627|  1.844186|  1.911561|  1.381516|
|4  |apply+mean | 34.838025| 34.273867| 33.792583| 32.234662| 31.870317| 38.218630|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+100x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,100x1000,benchmark.png)
![](figures/rowMeans2,integer,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|  median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|-------:|-------:|-------:|
|1  |colMeans2 | 114.169| 121.4930| 132.0212| 128.527| 138.861| 195.417|
|2  |rowMeans2 | 120.432| 130.0905| 147.8330| 144.900| 153.806| 288.528|


|   |expr      |      min|       lq|     mean|  median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|-------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.00000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.054857| 1.070765| 1.119767| 1.12739| 1.107626| 1.476473|
_Figure: Benchmarking of colMeans2() and rowMeans2() on integer+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,integer,100x1000,benchmark.png)

#### 1000x100 integer matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591237 85.0    2637877 140.9  2637877 140.9
Vcells 2670760 20.4    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591231 85.0    2637877 140.9  2637877 140.9
Vcells 2720803 20.8    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|3  |colMeans   | 0.092419| 0.0940175| 0.1037476| 0.0994145| 0.1125800| 0.161921|
|2  |.colMeans  | 0.090578| 0.0933665| 0.1033002| 0.1018365| 0.1107105| 0.143852|
|1  |colMeans2  | 0.119705| 0.1221575| 0.1338342| 0.1304835| 0.1455620| 0.173249|
|4  |apply+mean | 1.082325| 1.1238325| 1.3204661| 1.2040040| 1.3119875| 3.916113|


|   |expr       |        min|         lq|       mean|    median|        uq|        max|
|:--|:----------|----------:|----------:|----------:|---------:|---------:|----------:|
|3  |colMeans   |  1.0000000|  1.0000000|  1.0000000|  1.000000|  1.000000|  1.0000000|
|2  |.colMeans  |  0.9800799|  0.9930758|  0.9956869|  1.024363|  0.983394|  0.8884085|
|1  |colMeans2  |  1.2952423|  1.2993060|  1.2899973|  1.312520|  1.292965|  1.0699600|
|4  |apply+mean | 11.7110659| 11.9534395| 12.7276739| 12.110950| 11.653824| 24.1853311|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on integer+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|--------:|---------:|--------:|
|1  |rowMeans2  | 0.120714| 0.1251290| 0.1378251| 0.133090| 0.1471760| 0.245183|
|2  |.rowMeans  | 0.245659| 0.2463515| 0.2681880| 0.261324| 0.2879285| 0.320371|
|3  |rowMeans   | 0.248294| 0.2633585| 0.2825049| 0.280543| 0.3026635| 0.349617|
|4  |apply+mean | 1.088993| 1.1527960| 1.3515634| 1.237359| 1.3702160| 3.961687|


|   |expr       |      min|       lq|     mean|   median|       uq|       max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|---------:|
|1  |rowMeans2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|  1.000000|
|2  |.rowMeans  | 2.035050| 1.968780| 1.945857| 1.963513| 1.956355|  1.306661|
|3  |rowMeans   | 2.056878| 2.104696| 2.049734| 2.107919| 2.056473|  1.425943|
|4  |apply+mean | 9.021265| 9.212860| 9.806364| 9.297164| 9.310051| 16.158082|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on integer+1000x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,integer,1000x100,benchmark.png)
![](figures/rowMeans2,integer,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on integer+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMeans2 | 119.705| 122.1575| 133.8342| 130.4835| 145.562| 173.249|
|2  |rowMeans2 | 120.714| 125.1290| 137.8251| 133.0900| 147.176| 245.183|


|   |expr      |      min|       lq|    mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|-------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.00000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.008429| 1.024325| 1.02982| 1.019976| 1.011088| 1.415206|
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
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591359 85.0    2637877 140.9  2637877 140.9
Vcells 2786613 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591344 85.0    2637877 140.9  2637877 140.9
Vcells 2786741 21.3    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |colMeans2  | 0.001433| 0.0017270| 0.0021950| 0.0021410| 0.0023800| 0.009653|
|2  |.colMeans  | 0.001989| 0.0022775| 0.0026383| 0.0025205| 0.0029790| 0.005469|
|3  |colMeans   | 0.003989| 0.0043045| 0.0050305| 0.0046740| 0.0052325| 0.023092|
|4  |apply+mean | 0.054549| 0.0562365| 0.0588467| 0.0572655| 0.0585545| 0.117372|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |colMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |.colMeans  |  1.387997|  1.318761|  1.201929|  1.177254|  1.251681|  0.5665596|
|3  |colMeans   |  2.783671|  2.492472|  2.291773|  2.183092|  2.198529|  2.3922097|
|4  |apply+mean | 38.066294| 32.563115| 26.809064| 26.747081| 24.602731| 12.1591215|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+10x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.001366| 0.0015970| 0.0021225| 0.0019855| 0.0024010| 0.011194|
|2  |.rowMeans  | 0.001932| 0.0021450| 0.0024037| 0.0023895| 0.0025695| 0.005237|
|3  |rowMeans   | 0.003538| 0.0040870| 0.0045704| 0.0045525| 0.0048885| 0.011753|
|4  |apply+mean | 0.054683| 0.0562735| 0.0585656| 0.0575095| 0.0587740| 0.117848|


|   |expr       |       min|        lq|      mean|    median|        uq|        max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|----------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.0000000|
|2  |.rowMeans  |  1.414349|  1.343143|  1.132478|  1.203475|  1.070179|  0.4678399|
|3  |rowMeans   |  2.590044|  2.559173|  2.153246|  2.292873|  2.036027|  1.0499375|
|4  |apply+mean | 40.031479| 35.237007| 27.592215| 28.964744| 24.478967| 10.5277827|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,10x10,benchmark.png)
![](figures/rowMeans2,double,10x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+10x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|    lq|    mean| median|    uq|    max|
|:--|:---------|-----:|-----:|-------:|------:|-----:|------:|
|2  |rowMeans2 | 1.366| 1.597| 2.12254| 1.9855| 2.401| 11.194|
|1  |colMeans2 | 1.433| 1.727| 2.19503| 2.1410| 2.380|  9.653|


|   |expr      |      min|       lq|     mean|   median|        uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|---------:|--------:|
|2  |rowMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.000000|
|1  |colMeans2 | 1.049048| 1.081403| 1.034153| 1.078318| 0.9912536| 0.862337|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+10x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,10x10,benchmark.png)

#### 100x100 double matrix

```r
> X <- data[["100x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591455 85.0    2637877 140.9  2637877 140.9
Vcells 2787561 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591449 85.0    2637877 140.9  2637877 140.9
Vcells 2797604 21.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|2  |.colMeans  | 0.009169| 0.0101030| 0.0108403| 0.0105645| 0.011146| 0.024821|
|3  |colMeans   | 0.010607| 0.0123085| 0.0133950| 0.0131280| 0.014087| 0.028974|
|1  |colMeans2  | 0.013553| 0.0152765| 0.0163439| 0.0161135| 0.016840| 0.026802|
|4  |apply+mean | 0.462445| 0.5076145| 0.5237450| 0.5225105| 0.544034| 0.668849|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colMeans   |  1.156833|  1.218301|  1.235672|  1.242652|  1.263861|  1.167318|
|1  |colMeans2  |  1.478133|  1.512076|  1.507697|  1.525250|  1.510856|  1.079811|
|4  |apply+mean | 50.435707| 50.243937| 48.314624| 49.459085| 48.809797| 26.946900|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+100x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.014316| 0.0155830| 0.0169959| 0.0162740| 0.0174745| 0.034152|
|2  |.rowMeans  | 0.028686| 0.0306605| 0.0323922| 0.0318690| 0.0331460| 0.052143|
|3  |rowMeans   | 0.030273| 0.0329175| 0.0345677| 0.0343530| 0.0354070| 0.046279|
|4  |apply+mean | 0.467902| 0.4979380| 0.5255976| 0.5238825| 0.5453955| 0.669846|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.003772|  1.967561|  1.905877|  1.958277|  1.896821|  1.526792|
|3  |rowMeans   |  2.114627|  2.112398|  2.033880|  2.110913|  2.026210|  1.355089|
|4  |apply+mean | 32.683850| 31.953924| 30.924907| 32.191379| 31.210936| 19.613668|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,100x100,benchmark.png)
![](figures/rowMeans2,double,100x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+100x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 13.553| 15.2765| 16.34389| 16.1135| 16.8400| 26.802|
|2  |rowMeans2 | 14.316| 15.5830| 16.99593| 16.2740| 17.4745| 34.152|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.056297| 1.020064| 1.039895| 1.009961| 1.037678| 1.274233|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+100x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,100x100,benchmark.png)

#### 1000x10 double matrix

```r
> X <- data[["1000x10"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591560 85.0    2637877 140.9  2637877 140.9
Vcells 2788602 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591554 85.0    2637877 140.9  2637877 140.9
Vcells 2798645 21.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x10 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.012692| 0.0131380| 0.0137332| 0.0135140| 0.0139910| 0.025868|
|3  |colMeans   | 0.014707| 0.0154895| 0.0163928| 0.0161045| 0.0167625| 0.024925|
|1  |colMeans2  | 0.016400| 0.0173290| 0.0178622| 0.0177185| 0.0182250| 0.026544|
|4  |apply+mean | 0.159729| 0.1651900| 0.1701970| 0.1687060| 0.1730640| 0.241459|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000| 1.0000000|
|3  |colMeans   |  1.158761|  1.178985|  1.193660|  1.191690|  1.198092| 0.9635457|
|1  |colMeans2  |  1.292153|  1.318998|  1.300656|  1.311122|  1.302623| 1.0261327|
|4  |apply+mean | 12.585014| 12.573451| 12.393091| 12.483795| 12.369666| 9.3342740|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+1000x10 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.016440| 0.0173320| 0.0179864| 0.0177910| 0.0183600| 0.029210|
|2  |.rowMeans  | 0.031051| 0.0314120| 0.0323530| 0.0324520| 0.0327955| 0.037659|
|3  |rowMeans   | 0.033220| 0.0342735| 0.0351371| 0.0346385| 0.0354990| 0.047453|
|4  |apply+mean | 0.160326| 0.1643625| 0.1700505| 0.1685835| 0.1715845| 0.253673|


|   |expr       |      min|       lq|     mean|   median|       uq|      max|
|:--|:----------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |rowMeans2  | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |.rowMeans  | 1.888747| 1.812370| 1.798742| 1.824068| 1.786247| 1.289250|
|3  |rowMeans   | 2.020681| 1.977469| 1.953532| 1.946968| 1.933497| 1.624546|
|4  |apply+mean | 9.752190| 9.483181| 9.454375| 9.475774| 9.345561| 8.684457|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x10 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,1000x10,benchmark.png)
![](figures/rowMeans2,double,1000x10,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+1000x10 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |   min|     lq|     mean|  median|     uq|    max|
|:--|:---------|-----:|------:|--------:|-------:|------:|------:|
|1  |colMeans2 | 16.40| 17.329| 17.86220| 17.7185| 18.225| 26.544|
|2  |rowMeans2 | 16.44| 17.332| 17.98643| 17.7910| 18.360| 29.210|


|   |expr      |      min|       lq|     mean|   median|       uq|      max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.002439| 1.000173| 1.006955| 1.004092| 1.007407| 1.100437|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+1000x10 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,1000x10,benchmark.png)

#### 10x1000 double matrix

```r
> X <- data[["10x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591674 85.1    2637877 140.9  2637877 140.9
Vcells 2788680 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591668 85.1    2637877 140.9  2637877 140.9
Vcells 2798723 21.4    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|       lq|      mean|   median|        uq|      max|
|:--|:----------|--------:|--------:|---------:|--------:|---------:|--------:|
|2  |.colMeans  | 0.007571| 0.008303| 0.0102400| 0.008893| 0.0112940| 0.026873|
|3  |colMeans   | 0.009055| 0.010437| 0.0148908| 0.012262| 0.0163790| 0.053204|
|1  |colMeans2  | 0.015205| 0.016107| 0.0188004| 0.017403| 0.0204765| 0.036334|
|4  |apply+mean | 3.484371| 3.645328| 3.9593928| 3.882728| 4.0338250| 5.967390|


|   |expr       |        min|         lq|       mean|     median|         uq|        max|
|:--|:----------|----------:|----------:|----------:|----------:|----------:|----------:|
|2  |.colMeans  |   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|3  |colMeans   |   1.196011|   1.257016|   1.454176|   1.378837|   1.450239|   1.979831|
|1  |colMeans2  |   2.008321|   1.939901|   1.835974|   1.956932|   1.813042|   1.352063|
|4  |apply+mean | 460.225994| 439.037396| 386.658693| 436.604914| 357.165309| 222.058944|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+10x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|1  |rowMeans2  | 0.014848| 0.0167245| 0.0190961| 0.0175765| 0.0203045| 0.035983|
|2  |.rowMeans  | 0.028289| 0.0314285| 0.0335868| 0.0330735| 0.0350205| 0.052720|
|3  |rowMeans   | 0.030175| 0.0336400| 0.0367616| 0.0354035| 0.0396875| 0.048666|
|4  |apply+mean | 3.429829| 3.7024450| 4.0005673| 3.9466600| 4.1261645| 6.228407|


|   |expr       |       min|         lq|       mean|     median|         uq|        max|
|:--|:----------|---------:|----------:|----------:|----------:|----------:|----------:|
|1  |rowMeans2  |   1.00000|   1.000000|   1.000000|   1.000000|   1.000000|   1.000000|
|2  |.rowMeans  |   1.90524|   1.879189|   1.758833|   1.881689|   1.724765|   1.465136|
|3  |rowMeans   |   2.03226|   2.011420|   1.925085|   2.014252|   1.954616|   1.352472|
|4  |apply+mean | 230.99603| 221.378516| 209.496892| 224.541860| 203.214288| 173.093044|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+10x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,10x1000,benchmark.png)
![](figures/rowMeans2,double,10x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+10x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|      lq|     mean|  median|      uq|    max|
|:--|:---------|------:|-------:|--------:|-------:|-------:|------:|
|1  |colMeans2 | 15.205| 16.1070| 18.80041| 17.4030| 20.4765| 36.334|
|2  |rowMeans2 | 14.848| 16.7245| 19.09607| 17.5765| 20.3045| 35.983|


|   |expr      |       min|       lq|     mean|   median|        uq|       max|
|:--|:---------|---------:|--------:|--------:|--------:|---------:|---------:|
|1  |colMeans2 | 1.0000000| 1.000000| 1.000000| 1.000000| 1.0000000| 1.0000000|
|2  |rowMeans2 | 0.9765209| 1.038337| 1.015726| 1.009969| 0.9916001| 0.9903396|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+10x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,10x1000,benchmark.png)

#### 100x1000 double matrix

```r
> X <- data[["100x1000"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591780 85.1    2637877 140.9  2637877 140.9
Vcells 2789914 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591774 85.1    2637877 140.9  2637877 140.9
Vcells 2889957 22.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x1000 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  | 0.065946| 0.0728595| 0.0789902| 0.0777790| 0.0849535|  0.111975|
|3  |colMeans   | 0.066590| 0.0762500| 0.0843242| 0.0808435| 0.0932120|  0.115361|
|1  |colMeans2  | 0.119961| 0.1293710| 0.1386392| 0.1369565| 0.1465510|  0.184059|
|4  |apply+mean | 4.341132| 4.5362075| 5.2102414| 4.8223075| 5.0844980| 10.054320|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colMeans   |  1.009766|  1.046535|  1.067528|  1.039400|  1.097212|  1.030239|
|1  |colMeans2  |  1.819079|  1.775623|  1.755145|  1.760842|  1.725073|  1.643751|
|4  |apply+mean | 65.828587| 62.259657| 65.960613| 62.000122| 59.850365| 89.790757|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+100x1000 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|       max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  | 0.124252| 0.1357115| 0.1584630| 0.1474955| 0.1736070|  0.253951|
|2  |.rowMeans  | 0.248545| 0.2584510| 0.2750815| 0.2736560| 0.2919190|  0.426112|
|3  |rowMeans   | 0.247453| 0.2592405| 0.2767810| 0.2741360| 0.2955405|  0.315508|
|4  |apply+mean | 4.306278| 4.5811965| 5.2320366| 4.7957870| 5.1050885| 10.759267|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.000330|  1.904415|  1.735935|  1.855352|  1.681493|  1.677930|
|3  |rowMeans   |  1.991541|  1.910232|  1.746660|  1.858606|  1.702354|  1.242397|
|4  |apply+mean | 34.657615| 33.756878| 33.017393| 32.514802| 29.406006| 42.367492|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+100x1000 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,100x1000,benchmark.png)
![](figures/rowMeans2,double,100x1000,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+100x1000 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |     min|       lq|     mean|   median|      uq|     max|
|:--|:---------|-------:|--------:|--------:|--------:|-------:|-------:|
|1  |colMeans2 | 119.961| 129.3710| 138.6392| 136.9565| 146.551| 184.059|
|2  |rowMeans2 | 124.252| 135.7115| 158.4630| 147.4955| 173.607| 253.951|


|   |expr      |     min|      lq|     mean|   median|       uq|      max|
|:--|:---------|-------:|-------:|--------:|--------:|--------:|--------:|
|1  |colMeans2 | 1.00000| 1.00000| 1.000000| 1.000000| 1.000000| 1.000000|
|2  |rowMeans2 | 1.03577| 1.04901| 1.142988| 1.076951| 1.184618| 1.379726|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+100x1000 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,100x1000,benchmark.png)

#### 1000x100 double matrix

```r
> X <- data[["1000x100"]]
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591885 85.1    2637877 140.9  2637877 140.9
Vcells 2789983 21.3    5986528  45.7 55745682 425.4
> colStats <- microbenchmark(colMeans2 = colMeans2(X, na.rm = FALSE), .colMeans = .colMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), colMeans = colMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 2L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
> X <- t(X)
> gc()
          used (Mb) gc trigger  (Mb) max used  (Mb)
Ncells 1591879 85.1    2637877 140.9  2637877 140.9
Vcells 2890026 22.1    5986528  45.7 55745682 425.4
> rowStats <- microbenchmark(rowMeans2 = rowMeans2(X, na.rm = FALSE), .rowMeans = .rowMeans(X, m = nrow(X), 
+     n = ncol(X), na.rm = FALSE), rowMeans = rowMeans(X, na.rm = FALSE), `apply+mean` = apply(X, MARGIN = 1L, 
+     FUN = mean, na.rm = FALSE), unit = "ms")
```

_Table: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x100 data. The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|        uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|---------:|--------:|
|2  |.colMeans  | 0.092732| 0.1026950| 0.1070586| 0.1070950| 0.1102880| 0.138437|
|3  |colMeans   | 0.093281| 0.1026995| 0.1100977| 0.1091960| 0.1143185| 0.147056|
|1  |colMeans2  | 0.126710| 0.1366525| 0.1458899| 0.1460075| 0.1533515| 0.183958|
|4  |apply+mean | 1.272041| 1.3897650| 1.6538352| 1.4713035| 1.5227310| 3.917026|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|2  |.colMeans  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|3  |colMeans   |  1.005920|  1.000044|  1.028387|  1.019618|  1.036545|  1.062259|
|1  |colMeans2  |  1.366411|  1.330664|  1.362710|  1.363346|  1.390464|  1.328821|
|4  |apply+mean | 13.717390| 13.532937| 15.447936| 13.738302| 13.806860| 28.294647|
_Table: Benchmarking of rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on double+1000x100 data (transposed). The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr       |      min|        lq|      mean|    median|       uq|      max|
|:--|:----------|--------:|---------:|---------:|---------:|--------:|--------:|
|1  |rowMeans2  | 0.124710| 0.1335415| 0.1435111| 0.1410500| 0.148897| 0.202707|
|2  |.rowMeans  | 0.252851| 0.2617005| 0.2792163| 0.2789015| 0.292598| 0.326583|
|3  |rowMeans   | 0.255033| 0.2729160| 0.2860726| 0.2836045| 0.300685| 0.352929|
|4  |apply+mean | 1.291478| 1.3647260| 1.6442120| 1.4344040| 1.534234| 3.961039|


|   |expr       |       min|        lq|      mean|    median|        uq|       max|
|:--|:----------|---------:|---------:|---------:|---------:|---------:|---------:|
|1  |rowMeans2  |  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|  1.000000|
|2  |.rowMeans  |  2.027512|  1.959694|  1.945608|  1.977324|  1.965103|  1.611109|
|3  |rowMeans   |  2.045008|  2.043679|  1.993383|  2.010666|  2.019416|  1.741079|
|4  |apply+mean | 10.355850| 10.219490| 11.457037| 10.169472| 10.303992| 19.540712|
_Figure: Benchmarking of colMeans2(), .colMeans(), colMeans() and apply+mean() on double+1000x100 data  as well as rowMeans2(), .rowMeans(), rowMeans() and apply+mean() on the same data transposed.  Outliers are displayed as crosses.  Times are in milliseconds._

![](figures/colMeans2,double,1000x100,benchmark.png)
![](figures/rowMeans2,double,1000x100,benchmark.png)
_Table: Benchmarking of colMeans2() and rowMeans2() on double+1000x100 data (original and transposed).  The top panel shows times in milliseconds and the bottom panel shows relative times._



|   |expr      |    min|       lq|     mean|   median|       uq|     max|
|:--|:---------|------:|--------:|--------:|--------:|--------:|-------:|
|2  |rowMeans2 | 124.71| 133.5415| 143.5111| 141.0500| 148.8970| 202.707|
|1  |colMeans2 | 126.71| 136.6525| 145.8899| 146.0075| 153.3515| 183.958|


|   |expr      |      min|       lq|     mean|   median|       uq|       max|
|:--|:---------|--------:|--------:|--------:|--------:|--------:|---------:|
|2  |rowMeans2 | 1.000000| 1.000000| 1.000000| 1.000000| 1.000000| 1.0000000|
|1  |colMeans2 | 1.016037| 1.023296| 1.016576| 1.035147| 1.029917| 0.9075069|
_Figure: Benchmarking of colMeans2() and rowMeans2() on double+1000x100 data (original and transposed).  Outliers are displayed as crosses. Times are in milliseconds._

![](figures/colMeans2_vs_rowMeans2,double,1000x100,benchmark.png)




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
Total processing time was 20.15 secs.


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
Copyright Henrik Bengtsson. Last updated on 2017-11-04 15:11:13 (-0700 UTC). Powered by [RSP].

<script>
 var link = document.createElement('link');
 link.rel = 'icon';
 link.href = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAA21BMVEUAAAAAAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8AAP8BAf4CAv0DA/wdHeIeHuEfH+AgIN8hId4lJdomJtknJ9g+PsE/P8BAQL9yco10dIt1dYp3d4h4eIeVlWqWlmmXl2iYmGeZmWabm2Tn5xjo6Bfp6Rb39wj4+Af//wA2M9hbAAAASXRSTlMAAQIJCgsMJSYnKD4/QGRlZmhpamtsbautrrCxuru8y8zN5ebn6Pn6+///////////////////////////////////////////LsUNcQAAAS9JREFUOI29k21XgkAQhVcFytdSMqMETU26UVqGmpaiFbL//xc1cAhhwVNf6n5i5z67M2dmYOyfJZUqlVLhkKucG7cgmUZTybDz6g0iDeq51PUr37Ds2cy2/C9NeES5puDjxuUk1xnToZsg8pfA3avHQ3lLIi7iWRrkv/OYtkScxBIMgDee0ALoyxHQBJ68JLCjOtQIMIANF7QG9G9fNnHvisCHBVMKgSJgiz7nE+AoBKrAPA3MgepvgR9TSCasrCKH0eB1wBGBFdCO+nAGjMVGPcQb5bd6mQRegN6+1axOs9nGfYcCtfi4NQosdtH7dB+txFIpXQqN1p9B/asRHToyS0jRgpV7nk4nwcq1BJ+x3Gl/v7S9Wmpp/aGquum7w3ZDyrADFYrl8vHBH+ev9AUASW1dmU4h4wAAAABJRU5ErkJggg=="
 document.getElementsByTagName('head')[0].appendChild(link);
</script>

